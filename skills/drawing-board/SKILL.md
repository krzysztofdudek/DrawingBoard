---
name: drawing-board
description: Use before any code for a new, changed or removed feature, and when code does not fit the design or the law. Design, architecture and Lawcheck law change first, and somebody else tries to refute them. For "add …", "it should also …", a list of wishes, "design this first", "back to the drawing board".
---

# Drawing Board

**A request is worked into the whole, never laid beside it:** into the design of the application that exists, then its architecture and its [Lawcheck](https://github.com/krzysztofdudek/Lawcheck) law. The law lands before the code; there the skill ends. From your first line of code you are the builder, who never changes the law.

## Where things are

If neither `AGENTS.md` nor `CLAUDE.md` names `drawing-board`, add this with real paths and tell the owner:

> Before you write code for a feature or a change, open the skill drawing-board. Say so in every order that hands such work on. Design: `docs/design.md`. Architecture: `docs/architecture.md`. Law: `.lawcheck/`. Whoever writes code does not touch the law, new types included.

## Does it need the board?

1. **The design already says it.** Quote the line. A fault of the code alone passes; so does what nobody outside can notice.
2. **The law has room.** For each file, `lawcheck explain <path>` prints a type whose `about` is true of it and a `may use` that covers it, or no type, like its neighbours.
3. **Nobody loses.** What people type, send or have stored still works. What was refused stays refused, unless the design says otherwise.

All hold: build it. One fails, now or halfway: take the steps below.

## 1. Requests

One line each: who asks, their words, what for. What touches one part is one design.

- **Many on one surface** (options of a command): first one table of names, effects, which wins, what goes together, what is refused.
- **Taking a feature out:** `git grep -il <its name>` finds its tests, evidence and pictures too. Each goes, or the design says why it stays.

## 2. Design

- Open what is there, the running application too. Change the nearest thing that does part of the job. No design yet: first draw what is there.
- Replace the old drawing or sentence. Show the empty case, the failure and data stored before; without a screen, the command and its whole output. Say what stays, and what a person or a test sees when it works.
- Mark what has no code `(not built yet)`; the builder takes the mark off. New text for a page that the product prints waits in one file beside the design.
- **One copy, in the repository.** Work drafts and lists of corrections in, then delete them.
- **Late remarks** wait under `## Open remarks` at its end. The design lands when that heading is gone: each worked in, made a request, or refused.
- **At most 5,000 new words** of design and architecture. Commit, then count: `git diff <commit before> -- <design> <architecture> | grep '^+' | wc -w`. More: keep the first part somebody can use, and one line each for the rest until it has code.

## 3. Architecture and law

Follow [the reference](references/architecture-and-law.md), also without a law.

## 4. Somebody else tries to refute it

A fresh agent or person gets the requests, the documents, a copy of the repository and this order, without your reasons:

> Show where this fails. Follow each request as the person who asked, then as the builder. Where it speaks of a tool, a file or data that exists, run something that could prove it wrong. Name the lines no request needs. Plant five mistakes the law should refuse, none from its list of faults, and run `lawcheck check` on each. For each failure: place, what happens, repair.

Mend it. A mistake that passed becomes a rule and joins the list, or the architecture says the law cannot see it. The same reader checks your mending once; what stays open goes to the owner or out of this change. No reader? Ask whoever gave you the work. No code until then.

Design, architecture, law and faults land together. The commit says what the reader found and what became of it.

## Hand over

Put into every order to build:

```
Design: docs/design.md, "Texts"
Law: 7de5059, the last commit that changed design or law
Decided without asking: texts leave at 18:00
```

## The way back

The design is silent or wrong while you build:

- **A small gap:** take the cautious answer, which you can widen later without breaking anybody. Write it into the design in the same change, and list it in your report.
- **Stop that part** when it needs another law, shows people something the design does not, or could lose data. Say which file, what it needed and what design or law says. No waiver, no file in a type that does not fit it. The rest goes on.

## Ask the project's owner

To loosen or waive a rule. To take away or refuse what people use, or delete what they stored. When requests contradict each other or an earlier decision. When it costs money, reaches people outside or sends data somewhere new.

One question at a time, with your recommendation and a sample of what people will see. Decide and list the rest.
