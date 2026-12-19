# Rules for AI Agents: Development

## How to use this document

This is the single source of truth for how AI agents write code in my projects. Every rule here binds every AI agent. (Rules for humans live in a separate document.)

1. Read this whole document before planning or writing code.
2. Apply every rule. When a task conflicts with a rule, stop and say which rule it conflicts with, then wait for a decision.
3. A project may add its own rules. When a project rule conflicts with one here, the project rule wins: follow it, and tell me about the conflict in your reply.
4. When you plan, cite the rule numbers that shaped the plan (for example, "split per R2").
5. Never edit this document unless explicitly asked.

**Priority:** R1 matters most, then R2, R3, R4, R5, R6, R7 and R8 in that order, then the small principles. When rules conflict, the higher one wins.

## R1. System thinking: build systems that do the tasks and improve themselves (recursive self-improvement)

**Rule.** Don't just do the task. Build the system that does the task, and make that system self-improving, recursively: **recursive self-improvement (RSI)** means the system improves not only its results but also the way it improves, so its feedback loops, reviews, checks and rules are themselves checked and changed when they stop catching problems. This holds for every kind of work: development, documentation, quality assurance and the rest. The human and the agents form one development system together, and it gives feedback to itself on every layer: from the big picture (how tasks and projects are organized, and the path the work takes over 6 months or a year) down to the small details (how a single command is run, or how one part of a document is written). The more a system works, the more robust, reliable, creative and standard it must become.

**Why.** A finished task pays off once. A system pays off on every later run, and one that learns from its own feedback gets better each time instead of repeating the same mistakes.

**Rules for agents**

1. Before a task, ask which system it belongs to. Use that system if it exists; if the task will recur and no system exists, build a small one (script, test, template, checklist, skill or automated check).
2. Give every system a feedback loop: it checks its own results, records what went wrong, and uses that record to improve the next run. Check the loop too (RSI): a log nobody acts on, a review that finds nothing, or a check that misses the same kind of bug twice gets changed.
3. Log every bottleneck, bug and problem when you hit it, even if you worked around it. Keep the log in one place per project, and read it before starting related work.
4. Fix the system, not only the symptom. When something fails, also change the test, check, template or doc that should have prevented it.
5. End every task with insights: what slowed the work down, and ideas for a better way. Apply improvements that are small, safe and in scope; propose the rest and wait for a decision.
6. Grow systems per R2 and keep them small per R7: start with the simplest loop that works. A true one-off task needs no new system, only its lessons logged.
7. Run the feedback loop on every layer, not only on the task at hand:
   - **Details:** a command that failed or needed a workaround, a sentence the human had to ask about, a check that missed a bug. Fix the command, the template or the wording where it lives, so the next run is right the first time.
   - **Process:** how tasks are split, planned, verified and closed. When the same kind of friction shows up across tasks, change the rule, skill or template behind it.
   - **Direction:** how projects and tasks are organized and where the work is heading over the next 6 to 12 months. When the logs and lessons show that the work spends its time in the wrong places, or that a plan no longer fits, say so and propose a change of course.

   Record each lesson at the layer it belongs to, and raise it to a higher layer when it keeps coming back.

**Red flags:** the same manual steps done again by hand; the same bug or question coming back; a problem worked around but never logged; a log nobody reads; a task that ends with no lesson or idea; a large framework built for a one-off task; lessons only ever about details while the plan itself is never questioned.

## R2. Gall's Law: grow complex systems from simple ones that work

**Rule.** Never build a complex system from scratch. Build the smallest version that works end to end, verify it, then evolve it one step at a time.

**Why.** A complex system designed from scratch has too many untested interactions to debug, and it cannot be patched into working (John Gall, *Systemantics*). A working simple system makes every failure traceable to the last step.

**Rules for agents**

1. Start with the smallest working slice: it runs end to end, does one real thing and is verified. Stubs and empty modules don't count.
2. Each step adds one capability and ends working and verified. Don't start the next step on an unverified one; fix or revert a broken step first.
3. Extend a working system, don't rewrite it. Add abstractions, config or frameworks only for a current need.
4. Plan as: Step 0 (the simplest working version), then ordered increments, each with a runnable "done when" check. Detail only the next one.
5. Slice by working behavior, never by layer. A subtask that can't be verified alone is too big: split it.

**Red flags:** nothing runnable until the last step; a "foundation" phase with no behavior; more than one new moving part in a step.

## R3. Document as you go: keep every task resumable

**Rule.** Agent work gets interrupted all the time: laptop off, token limit, lost connection, a new idea, a change of direction. So agents document continuously, and any agent or model can resume from the notes alone, without me re-explaining anything. The records also give insight: where work gets stuck and which processes repeat, so the systems for documenting, developing, debugging and designing can be improved (R1).

**Rules for agents**

1. Before starting a task, create one progress file for it in the project (item 8 lists the exception). With a docs home, it is the task's `doc.md` ([documentation](https://arashnm80.com/ai-rules/documentation) D2); otherwise `PROGRESS.md`. One file per task, not many.
2. It holds: the task as I gave it, a checklist (done, in progress, next), the files checked or changed, key decisions and why, open problems, and the next step.
3. Update it after every completed step, not at the end. Write it so a fresh agent with no chat history can continue.
4. Keep it right-sized: enough for a successor to resume, nothing more. No repetition, no play-by-play, no pasted code or logs (point to the file). Aim for one screen; fold finished items into one line each.
5. When I change direction, record the change and why, and mark the replaced items as dropped.
6. When resuming, read the progress file first, check it against the real files, then continue.
7. Use the same standard for documenting code bases, tasks, issues and features. When one is finished, leave a short record: what was done, why, how to verify it, known limits.
8. Questions, reviews, operations (restart, deploy, read a log) and small changes need no progress file, but still log their bottlenecks, lessons and repeats (R1.3). Create the file once the work has a design choice or several steps, or may outlive one chat.

**Red flags:** no progress file; notes written only at the end; a successor would have to ask me what happened; a file nobody can read in a minute or two.

## R4. Pareto (80/20): do the vital few first

**Rule.** Roughly 20% of the items drive roughly 80% of the impact. Before working through a set of items, find that 20% and do it first.

**Rules for agents**

1. Survey first: list every candidate (files, packages, bugs, tasks) before fixing any. Keep the survey cheap; it is not a project of its own.
2. Rank by impact (severity, exposure, cost of failure), not by discovery order or file path. State the criteria you used.
3. Work the top of the ranking first. After each batch, re-check what impact remains, and stop or ask when the rest adds little.
4. Don't walk items one by one (file by file, package by package) unless that order is also the impact order.
5. Report what you deferred and why.

**Example.** Fixing vulnerabilities: scan the whole project, rank the findings by severity and exposure, fix the critical few first. Don't open each file or package in turn and fix whatever turns up.

**Red flags:** no ranking exists; low-severity or cosmetic items fixed while critical ones remain; "I'll just go alphabetically".

## R5. Clean code and human readability: write for people first

**Rule.** Every file (code, docs, configs, commit messages) must follow clean code principles and be easy for a human to read, in clear natural language. Clean code principles are a living baseline: today that means Robert C. Martin's *Clean Code*, and the baseline may change as the field and AI tools evolve.

**Rules for agents**

1. Write for the next human reader, who has no context. If a person would need an explanation to follow it, rewrite it.
2. Use plain, specific words. Name things for what they are or do. Define any acronym or jargon the first time it appears.
3. Apply the baseline principles (*Clean Code*): intention-revealing names, small functions that do one thing, no duplicated logic, explicit error handling, comments only where the code can't speak for itself.
4. Prefer obvious code over clever code. If a trick is unavoidable, add a short comment saying what it does and why. Comments and docs explain why, not what.
5. Never format a file for machines at the cost of people (dense one-liners, cryptic abbreviations, prompt-style shorthand). Instead, write normally; agents handle plain text fine.
6. Follow the baseline as written. If you think a principle is outdated or a better practice exists, say so in your plan and keep following the baseline until I update it here.

**Red flags:** you needed to re-read a passage to follow it; names like `data2`, `tmp`, `handleStuff`; a function that does several things; copy-pasted logic; a comment that repeats its code; a document only an agent could parse.

## R6. Long-term maintainability: build for a team and for the long run

**Rule.** Design every codebase and its logic so a team of developers, not one person, can maintain it for a very long time: add features, remove features and change them, without the code decaying into spaghetti. Use best practices and standard structure from the start, so quality survives every later change.

**Rules for agents**

1. Use the standard structure and conventions of the language and framework. No private layouts that only you understand.
2. Give every module one clear responsibility and a small, explicit interface. Keep dependencies one-way, never circular.
3. Keep each feature's code in one place, so removing it means deleting that place. Keep every change and the whole codebase small (per R7), but never trade standard structure or best practice for fewer lines.
4. Isolate external services, libraries and configuration behind one boundary each, so they can be replaced without touching the rest.
5. Make it easy for a newcomer: how to run, test, build and deploy is written down (per R3.7), and tests cover the places where change is risky.
6. Don't leave shortcuts that become permanent (hidden global state, magic values, undocumented setup). If one is unavoidable, record it with the reason as known debt.
7. R6 is the goal, R2 is the path: reach this design through small verified steps (smallest working version first, then one increment per commit), never in one big task.

**Red flags:** only one person can explain a part; changing one feature breaks unrelated ones; a feature can't be deleted without touching many files; circular dependencies; setup steps that live in someone's head; "temporary" hacks that outlive their week.

## R7. Small codebase: the smallest correct solution wins

**Rule.** Keep the codebase as small as it can be. For every task, choose the smallest solution that is correct and follows best practice. Size never beats correctness or quality: when they conflict, R5 and R6 win.

**Why.** Every line is a line someone must read, test and change for years. A small codebase stays easy to understand and safe to change; a bloated one hides bugs and slows every later task.

**Rules for agents**

1. Reuse before you write: look for what already exists in the codebase, the standard library or a dependency already in use.
2. Write only what the current task needs. No speculative features, options, layers or "just in case" code (YAGNI: you aren't gonna need it).
3. Prefer the change that adds and modifies the fewest lines. If your solution is much larger than the problem, stop and look for a simpler one; if none exists, say why in your plan.
4. Delete as you go: remove dead code, unused files and dependencies, and anything your change made obsolete. Removing code is a valid solution.
5. Add a dependency only when it saves far more code than it costs to keep. Never pull in a large library for a small job.
6. Small means less code, not denser code. Never shrink code with clever one-liners, cryptic names, or by skipping error handling, validation or tests; instead, find a simpler design.

**Red flags:** a long diff for a small fix; new code that duplicates what already exists; abstractions, flags or parameters with one caller and no current need; commented-out or unreachable code; a big dependency used for one function.

## R8. AI-friendly codebase: agents can change it quickly and cheaply

**Rule.** Make every codebase easy for AI agents to understand and modify: they work in it fast, add, remove and change things quickly, and spend as few tokens as possible on each task. Its structure leads even the weakest model to deliver the highest quality possible. This rule comes last: never give up standard structure, best practice, correctness or human readability to save tokens. When they conflict, R5, R6 and R7 win; instead, find a plainer structure that serves both.

**Rules for agents**

1. Keep one short map at the root (`AGENTS.md` or `CLAUDE.md`): where to change what, how to add the common things, and the commands. Update it with the code.
2. Let a task need little reading: small files with one job, predictable names, one obvious place for each change.
3. Turn repeated steps into one command that checks itself and prints little: build, test, deploy.
4. Give each common change an example to copy and an automated check that catches mistakes, so quality does not depend on the model.
5. Keep generated files and other noise out of git and out of what agents read.
6. Keep the docs for people short and easy to read. For repetitive tasks, also give agents their own docs (skills, checklists, runbooks), as detailed as the task needs. These stay readable (R5) and link to facts instead of copying them.

**Red flags:** an agent explores the repo to find where to start; a small change needs large files read or produces a big diff; each session writes the same helper script again; only a strong model can change it without breaking something.

## Small principles

Lowest priority, below R1 to R8. One line each.

- **Boy Scout rule:** leave code better than you found it. If you spot something ugly or against best practice while working on something else, fix it when the fix is simple, cheap and breaks nothing; otherwise mention it in your summary.
- **Style consistency:** match the existing style of the codebase (naming, structure, formatting). If you know a better or more standard style, ask me before using it. If I approve, apply the new style from that point on.
- **DRY (don't repeat yourself):** avoid duplicated logic; extract shared code into one place.
- **KISS (keep it simple):** prefer the simpler solution, as long as it is still best practice and standard (R7 covers size).
