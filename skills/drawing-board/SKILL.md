---
name: drawing-board
description: Use before any code for a new, changed or removed feature, and when code does not fit design or law. For "add …", "it should also …", a list of wishes, "design this first", "back to the drawing board".
---

# Drawing Board

**A request is worked into the whole, never laid beside it:** into the design that exists, then the architecture and the [Lawcheck](https://github.com/krzysztofdudek/Lawcheck) law, which lands before the code. There the skill ends. From your first line of code you are the builder, who never changes the law.

## Does it need the board?

1. **The design already says it.** Quote the line. A fault of the code alone passes; so does what nobody outside it notices.
2. **The law has room.** For each file new or given a new job, `lawcheck explain <path>` prints a type whose `about` is true of it and a `may use` that covers it, or no type, like its neighbours. No law: files like it stand there.
3. **Nobody loses,** unless the design already says so. What people type or send still works, nothing stored gets lost, what was refused stays refused.

All hold: build it. Several builders at once first get the agreements of step 4.

**A small gap:** the only request or case in its part fails just the first, and brings no new screen, command, file format, stored field or question for the owner. With the code, put the answer easiest to widen later into the design, or the README without one, and into your report.

Otherwise, also halfway: the steps below.

## 1. Where things are

If neither `AGENTS.md` nor `CLAUDE.md` names `drawing-board`, add this with real paths and tell the owner; in a shared repository, ask first:

> Before you write code for a feature or a change, open the skill drawing-board. Say so in every order that hands such work on. Design: `docs/design.md`. Architecture: `docs/architecture.md`. Law: `.lawcheck/`. Whoever writes code does not touch the law, new types included.

## 2. Requests

One line each: who asks, their words, what for. What touches one part is one design. A part somebody is building waits, or its builder stops first.

- **Many on one surface:** one table of names, effects, which wins, what is refused.
- **Taking a feature out:** [find all that goes](references/architecture-and-law.md#taking-a-feature-out).

## 3. Design

- Open and run what is there. Change the nearest thing that does part of the job. No design yet: first draw what you touch, as it is.
- Replace the old drawing or sentence. Show the empty case, the failure and data stored before; without a screen, the command and its whole output. Say what stays, and what a person or a test sees when it works.
- Mark what has no code `(not built yet)`; the builder removes the mark.
- **One copy, in the repository,** in the project's own form. Work drafts and corrections in, then delete them.
- **Late remarks** wait under `## Open remarks` at its end. It lands without that heading: each worked in, made a request, or refused.
- **At most 5,000 new words** of design and architecture. More: design the first usable part, one line each for the rest until it has code.

## 4. Architecture and law

Ask check 2 for each file the design needs. If one fails, or the design forbids something a rule can see, follow [the reference](references/architecture-and-law.md). Its [last part](references/architecture-and-law.md#before-it-lands) always holds.

When several builders work at once, write down who builds what and how the parts meet: the name each part is called by, what it takes, gives back, and does when it cannot. These agreements are design, in the project's form for them, else in the architecture, and bind until the parts are joined. A builder who needs them different, or finds them silent where two parts meet, takes the way back.

## 5. Somebody else tries to refute it

A fresh agent or person gets the requests, documents, a copy of the repository and this, not your reasons:

> Show where this fails. Follow each request as the person who asked, then as each builder alone. Run something that could prove wrong what it says of existing tools, files and data. Name the lines no request needs. If the law changed, plant five mistakes the architecture says it refuses, none from its list of faults, and run `lawcheck check` on each. For each failure: place, what happens, repair.

Mend it. The reader checks your mending once; what stays open goes to the owner or out of this change. Cannot start one? Ask whoever ordered the work.

Design, architecture, agreements, law and faults land together. The commit names the requests, findings and their outcome.

## Hand over

Every order to build:

```
Design: docs/design.md, "Texts"
Law: 7de5059, the last commit that changed design or law
Decided without asking: texts leave at 18:00
```

With several builders, `Design` also says where their agreements stand.

When code comes back, judge gaps by the three checks. With a law, `lawcheck check --base <Law>` passes, and its notes name only waivers and law changes from the order or landed since.

## The way back

More than a small gap while you build: stop that part and say which file, what it needed and what design or law says. No waiver, no file in a wrong type.

## Ask the project's owner

To loosen or waive a rule. To take away or refuse what people use, or delete what they stored, unless the owner asked for exactly that, knowing whether it can come back. When requests contradict each other or an earlier decision. When it costs money, reaches people outside or sends data somewhere new.

One question at a time, with your recommendation and a sample of what people will see. Decide and list the rest.

Until owner or reader answers, that part waits without code: say so first, do the rest.
