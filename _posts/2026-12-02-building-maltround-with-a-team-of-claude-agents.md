---
layout: post
title: "Building Maltround with a Team of Claude Agents: What Worked and What Hurt"
date: 2026-12-02 10:00 +0100
tags:
- Maltround
- AI
- Claude
- agents
- workflow
categories:
- Projects
author: strambb
---
# Building Maltround with a team of Claude agents

In the [first post](/posts/maltround-why-i-built-a-beer-tasting-app/) I described what Maltround is. This post is
about how it was built. The short version: developer agents build the tickets, review agents review them, and a
designer agent draws the screens, all inside Claude Code. My job moved to product owner, decision maker, and operator
of the machine.

This is not an advertisement. Some parts worked very well, and some parts cost me a lot of time and usage. I try to
give both.

## The basic loop

Every change follows one workflow, for humans and agents alike:

```text
GitHub issue
  -> branch issue-<id>-<slug>
  -> draft pull request
  -> review by a separate agent with fresh context
  -> fixes, each one verified
  -> green "CI result" check
  -> owner approval -> merge
```

Two details turned out to be important:

- **The reviewer never sees the developer's conversation.** It gets the PR number and forms its own view from the
  code. A reviewer that shares the context of the author tends to share its blind spots too.
- **Every bug the reviewer finds becomes its own GitHub issue.** Not a comment that gets lost, not a list in a chat.
  That gives each bug a number, a reproduction and a clear "fixed or not".

PRs start as drafts, and CI does not run on drafts. The review happens on the draft, and only the final version goes
through CI. I made that decision early to cut the number of CI runs.

Later I added a **standing merge approval**: clean PRs with a green CI merge without my explicit "yes". I can revoke
it at any time, and then the agents stop merging.

## The team

The agents are defined as files in the repository, one file per role:

- **Developer.** Implements one issue on its branch, in its own git worktree. It runs only the tests that cover the
  change, on SQLite and, for database work, on a throwaway PostgreSQL container. It writes a report with a context
  section for the reviewer.
- **Reviewer.** Reviews one PR with fresh context, in its own detached worktree. It never changes code. The depth of
  the review depends on a tier (Light, Standard or Deep), which follows from the changed paths. A riskier diff gets a
  higher tier, never a lower one.
- **Designer.** Draws mockup frames and reviews design PRs against the design system, WCAG 2.1 AA and Nielsen's ten
  heuristics. Each finding gets a severity from 0 to 4. On a design-only PR, the designer's approval replaces my merge
  "yes". A change to the design system itself still needs me.

Above them sits a **manager**: the `/ticket` skill. The manager writes no code. It picks the ticket, starts the
developer, starts the reviewer, runs the fix rounds and hands the clean PR on. A PR gets at most four review rounds.
If it still has bugs after that, it is parked as blocked, and the manager takes the next ticket.

## Running without me: the unattended run

The interesting part started when I let the loop run overnight. A launcher script runs from cron every two minutes.
It starts one interactive Claude Code session per ticket in a detached `tmux` session, and it does nothing while a
ticket is in progress. A heartbeat inside the session resumes the work after a usage limit or a network error.

Some lessons from that:

**One ticket per fresh context.** In the first long run, one manager session carried every ticket's reports and tool
output. Its average context was about 397k tokens, and the manager alone was 55% of the cost. The manager does not
need history: the state is one line in a state file and the roadmap project on GitHub. So now every ticket starts in a
new session with an empty context.

**Permissions are a design decision.** The sessions run in auto mode, where a classifier approves or denies each
command. A denial is not something to work around: the manager sets the ticket to blocked, with the exact command I
have to run. Tickets that need production access, secrets or a change to the permission settings get a `human` label
and wait for me.

**A budget guard.** The run must leave usage for my own work. A small script reads the usage of the 5-hour and the
weekly window and answers `OK`, `SLOW` or `STOP`. On `SLOW` or `STOP` the launcher starts nothing new.

**Parallel lanes did not help.** I tried two ticket lanes in parallel. I removed them again: the usage windows limit
the output, not the wall time. A second lane added no output in a full window, but it added a lot of coordination
rules.

## The real bottleneck was CI, not code

I expected the agents to be the slow part. They were not. CI was.

The `main` branch requires a green `CI result` on a branch that is up to date with `main`. So every merge makes the CI
runs of all other ready PRs worthless. A full CI run took about 13 minutes on my self-hosted runners. One morning a
docs-only merge voided three queued full runs.

The answer was a **merge train**: PRs go through CI one at a time. A line lock makes sure that two sessions cannot
board at the same minute. Later the train became a plain script: a clean, green PR now merges with no model turn at
all, and an agent handles only the exceptions.

Two more rules came from the same problem:

- **Only CI runs full test suites.** A full run on the host took minutes of CPU and gigabytes of memory, and several
  sessions on one host made it slow for everyone. Agents run only the test files that cover their change. A guard in
  the test setup stops a full run outside CI.
- **Self-hosted runners need a checklist.** When I added new runners, their first jobs failed for missing steps: a
  missing Docker group in the shell that started the runner, missing system libraries for the browser tests. Each
  failure became a step in a written checklist.

## From manager to Delivery Manager and PM

After the first week I wanted the roadmap to move for days without me at the keyboard. So I added a role above the
ticket loop. It started as a "backup product manager", became the **Delivery Manager**, and worked next to a separate
**PM** session. Since 2 December one agent does both jobs.

Its goal is written in one sentence: deliver value to the users of Maltround in the most efficient way and in good
time. It decides and acts without asking, and it reports what it did. It orders the roadmap by value, handles the
exceptions of the merge train, releases to production under written release rules, and starts helper agents.

Equally important are its limits. It does not merge code itself. Production changes go only through the release
scripts. And I keep some things for myself: items with the `human` label, secrets, the permission files, root on the
host, and the log of my decisions.

## The idea pipeline

New features after the launch do not go straight to the roadmap. They go through an idea pipeline with a GitHub
Project board and fixed stages:

```text
Inbox -> Refining -> Awaiting approval -> Approved -> In development -> Done
                                        (or Parked / Dropped)
```

A few rules make it work:

- At most **three ideas** are in Refining at once, so ideas get finished rather than started.
- Refinement asks me **one question at a time**, starting with the hardest open point, and writes each answer into
  the idea issue before it asks the next one.
- Every idea gets a **context check**: which earlier decisions it touches, related issues, the code area, and the
  impact on privacy, security, operations, migrations and both languages.
- Size S, M or L. An L idea needs a written product brief before approval. An idea that changes a screen needs
  approved mockup frames first.
- Only I approve, except for ideas that I asked for myself: there the PM may approve and cut the tickets.

## Writing for agents: decisions and ASD-STE100

Two rules about text had more effect than I expected.

**Agents do not read the decision log.** I keep a long log of my decisions. It is full of history, and many entries
replace older ones. So the agents do not read it. Now each live decision that changes what an agent does is one line in
the role file it affects, and a product decision goes into the ticket that needs it. Each role file holds at most
6 KB of rules in force, with no issue numbers and no history.

**ASD-STE100 Simplified Technical English.** Since mid-November all communication in the project follows ASD-STE100:
docs, issues, PRs, review comments, commit messages, and every message between sessions and to me. Short sentences,
one instruction per sentence, active voice, one word for one meaning. User-facing copy, legal texts and design copy
keep their own wording. Old text does not have to be converted; the rule applies to new and changed text.

## Honest lessons

- **The process grows faster than the product.** In the changelog of the production releases, the entries under
  "Tests, process and docs" outnumber the entries under "App". The document that describes the unattended run is now
  over 400 lines. A lot of that was necessary, but a lot of it is machinery that exists only because the machine
  exists.
- **Context is cost.** Fresh contexts, small role files and decisions in the ticket saved more than any clever
  prompt.
- **The slow parts are the shared resources.** CI, the runners and the usage windows decided the speed, not the
  typing speed of an agent.
- **Put a rule into a script where you can.** The rules I trust most are the ones a script or a test enforces: the
  merge train, the test guard, the budget gate.
- **Keep the irreversible things.** Secrets, permissions, production and my decisions stay with me. That boundary
  made it possible to let the rest run without fear.
- **It still needs an owner.** The agents can order a roadmap by value, but somebody has to say what value is.

I measure some of this now: review rounds per PR, bugs that escape the review, and the share of product work versus
process work per week. I ran a two-week trial with two review policies side by side to see which one costs less
without letting more bugs through. Whether this way of building is worth it in the long run, I cannot say yet.

In the last post of the series I look at the other side: how the server that runs Maltround is hardened.
