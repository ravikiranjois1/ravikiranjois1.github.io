---
title: 'Every flaky test tool stops at the diagnosis'
description: 'Every product in this market tells you which tests are flaky and then stops. The reason is specific, and it points at what to build instead.'
pubDate: '2026-08-26'
tags: ['testing', 'ci', 'developer-tools']
---

There's a peculiar thing about the flaky test tooling market. Every product in it does the same
thing, stops at the same place, and hands you the same shrug.

[Datadog Test Optimization](https://docs.datadoghq.com/tests/flaky_test_management/) will tell
you which of your tests are flaky. So will [Trunk](https://trunk.io/flaky-tests), so will
[BuildPulse](https://buildpulse.io/), and CircleCI's test insights, and a half-dozen dashboards. They ingest your test
results, apply some statistics, and produce a ranked list of tests that fail non-deterministically.
Some of them will even let you quarantine a test with one click.

Then they stop.

You are left holding a list. The list is accurate. It is also, in the way that matters, useless - because you already knew. Ask any engineer on the team which tests are flaky and they'll name
them from memory, with feeling. The list isn't news. The list is a receipt.

What nobody hands you is a fix.

## Why the tools stop where they stop

It's tempting to read this as laziness, and it isn't. Repair is genuinely hard, and it's hard for
a reason that's specific to flakiness.

Take a normal failing test. It fails every time. You change something, you run it, and the test
tells you whether you were right. The feedback loop is tight and honest.

Now take a flaky test. It fails 6% of the time. You change something, you run it, it passes.
Did you fix it? You have no idea. You just observed the 94% case. You could "fix" a flaky test by
changing absolutely nothing and re-running it, and you'd get exactly the same evidence you get
from a real fix.

**You cannot fix what you cannot reproduce, and you cannot verify a fix for something you can't
make fail on command.** That's the whole problem in one sentence, and it's why the industry
stopped at detection. Detection is statistics over data you already have. Repair requires
infrastructure nobody built: the ability to take a test that fails 6% of the time and make it
fail 94% of the time, on purpose, on demand.

## What happens instead

In the absence of that infrastructure, teams do one of three things, in escalating order of
damage.

**They re-run.** The most popular flaky test tools in open source -
[`pytest-rerunfailures`](https://github.com/pytest-dev/pytest-rerunfailures),
[`flaky`](https://github.com/box/flaky), Gradle's
[test-retry plugin](https://github.com/gradle/test-retry-gradle-plugin) - are retry decorators. They catch the failure and run the
test again. This works, in the sense that a painkiller works. The bug is still there. It's just
quieter now, and you've agreed to stop hearing about it.

**They quarantine.** Better instinct - pull the test out of the blocking path so it stops holding
up merges. But quarantine has a well-documented failure mode: nothing ever leaves it. The test is
disabled "temporarily," the ticket goes to the backlog, the backlog goes to the void, and your
coverage quietly decays by one test. Multiply by three years.

**They stop reading CI.** This is the expensive one. Once a team internalizes that red doesn't
necessarily mean broken, red stops meaning anything at all. And then one day a real regression
goes out behind the noise, because the signal had already been trained out of everyone.

That third failure is the actual cost of flaky tests. Not the CI minutes. Not even the wasted
afternoons. The cost is that you spent years building a test suite specifically to tell you when
something is wrong, and then you taught your whole team to ignore it.

## The new failure mode: your agent gets confused too

There's a 2026 wrinkle worth naming.

Coding agents now open pull requests. When an agent's PR goes red, the agent has no way to know
whether it caused the failure or walked into a test that's been unreliable since March. It has no
memory of your suite's history. All it sees is red.

So it does what you'd expect something eager and context-free to do: it assumes it broke
something, and it starts changing code until the test goes green.

Sometimes that means it burns a long, expensive session debugging a phantom. Sometimes - and this
is much worse - it succeeds. It modifies correct application code until a nondeterministic test
happens to pass, and now the flakiness has laundered itself into a real bug, wearing a green
checkmark.

Every team adopting coding agents on top of a flaky suite is quietly running this experiment right
now.

## The bad neighbour

Here's the part that convinced me this problem is more tractable than it looks.

A large share of serious flaky tests aren't random at all. They're perfectly deterministic - you
just can't see the input. The test fails because some *other* test ran first and left something
behind: a populated cache, a mutated global, an open connection, a row in a database, a patched
module that never got unpatched.

Run the test alone and it passes, every time, forever. Run the full suite and it fails 6% of the
time - because 6% of the time, the test runner's ordering happens to put the polluting test in
front of it.

That's not nondeterminism. That's a **dependency you can't see.**

And it's findable. We already have the algorithm - it's the same idea as `git bisect`, just
pointed at a different axis. `git bisect` searches a sequence of commits for the one that broke
things. Here you search a sequence of *tests* for the one that poisons the well. [Delta debugging](https://www.st.cs.uni-saarland.de/papers/tse2002/), ddmin, published by
Andreas Zeller in 1999. You take the 1,800 tests that ran before the failure, cut them in half,
re-run, and keep halving until you're left with the minimal set that still triggers it.

It's usually one test.

```
Reproduced: 47/50 runs fail with the recorded suite order.
Delta-debugging 1,847-test prefix ......... 11 iterations

Minimal failing sequence (2 tests):
  1. test_admin_login
  2. test_user_permissions        ← fails here

Alone: 0/200 failures.
After test_admin_login: 47/50 failures.
```

The obvious objection is cost: doesn't this mean running the suite hundreds of times? No, and
that is the useful part. Delta debugging is logarithmic, not linear. I implemented it and
stress-tested it over 300 randomised suites of 20 to 2,000 tests, with the polluter and victim
placed at random positions:

```
trials: 300, incorrect: 0
worst-case runs: 19
avg runs: 11.7  vs  naive avg 520.8
total speedup: 44.6x
```

It isolated the right test every time, and never needed more than 19 suite runs even against a
2,000-test prefix. A suite that takes 30 seconds can be order-bisected in about ten minutes,
unattended, while you do something else. The
[implementation is here](https://github.com/ravikiranjois1/Anneal/blob/main/docs/order_bisect_poc.py)
if you want to check my arithmetic.

That output took no AI whatsoever. It's search. And it turns "this test is flaky, good luck" into
"`test_admin_login` leaves a session in the auth cache and never clears it" - which is a bug
report an engineer can act on in about four minutes.

I find it genuinely strange that no open-source tool does this today.

## Where AI actually belongs

I want to be careful here, because "AI fixes your flaky tests" is exactly the kind of claim that
deserves suspicion.

If you hand a language model a stack trace and ask it to fix a flaky test, you will reliably get
one of five things back: a `sleep()`, a retry decorator, a weakened assertion, a `skip` marker,
or a `try/except` that swallows the failure. All five make the symptom quieter. None of them fix
anything. The model isn't being dumb - it genuinely cannot tell *why* the test is
nondeterministic, because you didn't tell it, because you didn't know either.

The model's output is only as good as the question. So the interesting engineering isn't the
model. It's everything you do *before* you call it.

Compare:

> **The naive question:** "This test failed with `AssertionError: expected 3, got 2`. Fix it."

> **The good question:** "`test_user_permissions` is nondeterministic. It fails 47/50 times when
> run immediately after `test_admin_login`, and 0/200 times when run alone. Delta debugging
> isolated `test_admin_login` as the sole polluting predecessor. Bisection identifies commit
> `a1b2c3d`, which added a module-level `_session_cache` that is never reset between tests. Here
> are both test bodies and the fixture chain. Propose a fix that passes in both orders."

The second one isn't really a hard problem anymore. Any competent model - and most competent
junior engineers - can answer it. All the difficulty moved upstream, into reproduction and
bisection, where it can be attacked with deterministic tools that don't hallucinate.

That's the design principle: **use the cheapest deterministic method that works, and save the
model for the one step that genuinely needs judgment.** The moat isn't the model. Everyone has
the same models. The moat is the evidence pipeline that makes the model's job trivial.

## And then you have to prove it

One more thing, and it's the part I think most about.

Even with a good fix, you still can't *prove* a test is no longer flaky. You can't prove a
negative. What you can do is bound it: establish that the test failed 47 out of 50 times under a
specific reproduction recipe, apply the fix, then run it 300 more times under identical
conditions and report what happened.

If the answer is zero failures in 300 runs, that's not proof. It's evidence, with a confidence
interval, and it should be stated that way - in the pull request, in plain language, where a
reviewer can see it and disagree.

A tool that opens confident, unverified "fixes" for nondeterministic bugs would be worse than no
tool at all. One bad PR that weakens an assertion and calls it a day would destroy more trust
than fifty missed flakes. So the gate has to be strict, the anti-patterns have to be explicitly
rejected, and the honest answer - "I could not reproduce this, but here's what I know anyway" - has
to be a first-class outcome rather than a failure.

## What I'm building

I'm calling it **Anneal**, after the metallurgy process: you heat metal and cool it slowly to
relieve internal stresses, so it stops being brittle and starts behaving predictably under load.
It seemed apt.

The shape:

- **Detect** - ingest the JUnit XML your CI already produces. No library, no code changes, no
  imports. Rank flakes by what they actually cost you in CI-hours and blocked PRs, not by failure
  rate. *This part works today.*
- **Reproduce** - seed sweeps, concurrency sweeps, clock manipulation, and delta debugging over
  test ordering to find the bad neighbour. *Next.*
- **Diagnose** - classify the failure mode, bisect to the commit that introduced it, assemble the
  evidence. *After that.*
- **Repair** - hand that evidence to an agent, reject the five anti-patterns above, verify
  statistically, and open a PR that shows its work. *The end goal, and the only stage that
  involves a model at all.*

Worth being explicit about that last point, because "AI fixes your tests" invites a fair amount
of suspicion: there is currently no AI anywhere in the thing. Detection is arithmetic over a
SQLite table. Reproduction and bisection are search. Verification is counting. The model gets
called once, at the end, on a question the deterministic stages have already made answerable.

Open source, self-hostable, Apache-2.0, and it lives at
[github.com/ravikiranjois1/Anneal](https://github.com/ravikiranjois1/Anneal). Self-hosting
matters more than it sounds: test results leak an enormous amount about a codebase, and plenty of
organizations simply cannot ship them to a third-party SaaS. Every incumbent in this space is
SaaS-only.

The detection layer will be free and always free, because detection is a commodity and pretending
otherwise would be silly. The interesting part was never the list.

## Try it in ten seconds

Detection is built. You do not need a CI pipeline, a repository, or an account to see what it
does, because it ships with a simulated one:

```bash
uv tool install anneal-ci     # or: pipx install anneal-ci
anneal demo
```

That fabricates a CI history containing known flaky tests, one genuine regression, and some
stable tests, then shows you what it injected next to what it detected:

```text
What was actually injected:
  tests.test_auth::test_user_permissions   flaky: failed 13 of 67 runs (19%)
  tests.test_api::test_rate_limit          flaky: failed 6 of 67 runs (9%)
  tests.test_billing::test_invoice_total   real regression: failed 40 of 67 runs
  tests.test_search::test_ranking          flaky: failed 3 of 67 runs (4%)

─────────────────────────── what Anneal reports ───────────────────────────

┏━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━┳━━━━━━━┳━━━━━━━━━━━┓
┃           ┃ Test                                  ┃ Fail rate ┃   P/F ┃ Wasted CI ┃
┡━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━╇━━━━━━━╇━━━━━━━━━━━┩
│ CONFIRMED │ tests.test_auth::test_user_permissions │       19% │ 54/13 │      2.2h │
│ CONFIRMED │ tests.test_api::test_rate_limit        │        9% │  61/6 │      1.0h │
│ CONFIRMED │ tests.test_search::test_ranking        │        4% │  64/3 │       30m │
└───────────┴───────────────────────────────────────┴───────────┴───────┴───────────┘

Estimated CI time lost to re-runs: 3.4h across 3 flaky test(s).
1 test(s) look genuinely broken (consistently failing), not flaky.
```

Two things worth noticing there. The regression that failed 40 times out of 67 is **not** in the
flaky table, because a test that fails consistently is not flaky, it is broken, and conflating
those two is how you end up chasing the wrong thing. And the demo prints its own ground truth, so
you can check the tool rather than take its word for anything.

On a real repository it is one step in CI, after your tests, with `if: always()` so it still runs
when they fail:

```yaml
- name: Run tests
  run: pytest --junitxml=report.xml
  continue-on-error: true

- name: Anneal
  if: always()
  uses: ravikiranjois1/Anneal@v0.1
  with:
    report: report.xml
```

No library, no imports, no changes to your test code. It reads the JUnit XML your runner already
writes, which means it works with pytest, Jest, Vitest, Go, Maven, RSpec, PHPUnit, and anything
else that can emit that format.

Reproduction is what I am building next. The interesting part is what happens after the list.

---

*If you have a test suite with a flake you have been ignoring for eight months - particularly one
that only fails in CI and never locally - I would like to hear about it. Issues and stars both
welcome: [github.com/ravikiranjois1/Anneal](https://github.com/ravikiranjois1/Anneal)*