---
name: drawing-board
description: Use when somebody asks for a feature or a change of a product and it has no code yet, or when code being written does not fit the design or the law. Turns requests into input for implementation - designed into the whole that exists, worked into the architecture and the Lawcheck law, with the law in the repository before the code. Triggers - "add …", "it should also …", a list of wishes or remarks, "design this first", a change that needs a new kind of file, a project whose design or architecture has no known place. Also "zaprojektuj to", "najpierw projekt", "przemyśl to, zanim zaczniesz", "wróć na deskę". What design and law already have room for passes a short check and skips the rest.
---

# Drawing Board

Any request becomes thought-through input before anyone writes code: designed into the application that exists, then worked into the architecture and its [Lawcheck](https://github.com/krzysztofdudek/Lawcheck) law, which lands before the code. The skill ends there. How the project cuts the input into work, builds it and tests it is its own affair.

**The rule above the others: a change is worked into the whole, never laid beside it.** Afterwards the design, the documents and the law read as if the application had always been meant this way.

One agent may be designer, architect and builder in turn. From the first line of code of a change you are its builder, and a builder never changes the law.

## Does it need the board?

The board is the four steps below. Two checks decide for each request, and not your feeling that it is small.

1. **The design already says it.** Quote the line or name the drawing that shows this very result. A fault passes: the design, or what the product says of itself, is right and the code is not. So does a change that nobody outside the code can notice.
2. **The law has room.** For each file you will add or change, `lawcheck explain <path>` prints a type, an `about` that is true of what you will put there, and a `may use` that covers what the file needs. It may print no type where files of that kind already stand without one, such as a stylesheet. Without a law, the architecture document answers this.

Both hold, and nothing under "Ask the owner" applies: build it, and write no input. It is finished when `lawcheck check` passes with the law untouched and no waiver added. One fails, now or halfway: go to the board. A repair that cannot wait may go out with a waiver the owner agrees to; the board removes it next.

## The place

The design and the architecture have one place, in whatever form the project works in: drawings, a prototype to click, text, for a small tool two headings in its README. The project's instructions to agents name it once:

> Design: `docs/design/`. Architecture: `docs/architecture.md`. Law: `.lawcheck/`. Changes start there, with the skill drawing-board. Whoever writes code does not touch the law, new types included.

The last sentence matters: Lawcheck itself tells every agent that it may add a type unasked.

- **One current truth.** Replace the old sentence, drawing or rule; git keeps it. A paragraph that says what it replaces is a change laid beside. So is a second document of the same thing, named "v2", "corrections", "proposal" or after a date: bring over what still holds and delete it. Decision records, changelogs and published versions stay.
- **Designed, with no code yet:** mark it `(not built yet)`, and say what the code does today if that differs. The change that builds it removes the mark. A dropped request takes its marks, types and rules with it.
- **A trial answers a question.** Write the answer into the document with the number that decided it, and delete the trial.

## The steps

### 1. Take the requests together

Write each request as one line: who asks, in their words, and what they need it for. Add what stands in the same part of the product as `(not built yet)` and has no builder. What touches one part becomes one design and one input; the rest go on separately. A part that somebody is building waits until it is done, or its builder stops first. What you find on the way is a new request, not a part of this one.

### 2. Design

- Open what is there now, the running application too. Change the nearest thing that already does part of the job. A new screen, command, setting or message needs a reason why no present one can carry it.
- Change the project's own drawings or prototype, so that the new thing stands among its neighbours. Draw also the empty case, the failure, and data stored before the change.
- **Without a design so far,** draw what the request touches as it is today, then change it. With no code either, begin with one line for each thing a person can do.
- **Without a screen,** design what the other side meets, as if it worked already: the command and its whole output, the call and its answer, the file, the message, the lines a caller writes.

Done when each request points at its answer in the design, and no builder has to invent what a person will see.

### 3. Architecture and law

Follow [references/architecture-and-law.md](references/architecture-and-law.md), also when the project has no law yet. The architect sends a design back when it needs a looser law or a way around it, or when changing it a little saves much code.

Done when design, architecture, law and planted faults (mistakes that prove a rule bites) have landed together, without code of the change. Landed means on the branch where the code will start; the law is merged before the code.

### 4. The input

One page, for whatever the project plans with. A file beside the design will do; the change that builds it deletes it.

```
<What people get, in one line>
Asked:   each request, who and in their words
Changes: what will be different, and why
Works:   where the design shows it; link and version if it lives in another tool
Place:   the folders and types that take it, new rules, old code that now breaks them
Stays:   what is near and must be the same afterwards
Done:    what a person or a test sees when it works
Law:     the last commit where design or law landed, also another change's that you took in
Decided: by the owner; by you, without asking
```

Point at the documents and copy nothing. What stands only here belongs in them. [references/example.md](references/example.md) takes a request from its first sentence to this page.

## The way back

Code that does not fit returns to the board, and so does a case on which the design is silent.

- **The builder** stops that part and says which file, what it needed, and what the law or the design said. No wider list, no waiver, no file in a folder whose `about` is not true of it. Other parts go on.
- **The board** answers in the documents, and `Law` names the new commit.

The committed code kept the law, and only the board changed it, when the first command prints nothing and the second exits 0 and names no added waiver:

```
git diff --name-only <Law> -- .lawcheck ':!.lawcheck/verdicts' ':!.lawcheck/.gitattributes'
lawcheck check --base <the commit this change started from>
```

## Ask the owner of the project

- to loosen a rule, waive it, take it away, or change its status or its `why`;
- to add a rule that old code breaks, when this change will not mend that code;
- to take away something people use, or data they stored;
- when requests contradict each other or an earlier decision;
- when it costs money, reaches people outside, or sends data somewhere new;
- when the same point of a design comes back a second time.

One question at a time, with your recommendation. What hangs on the answer stays out of the input until it comes; the rest goes on. Show what people will see, as a drawing or a sample, without waiting. Decide everything else yourself and list it under `Decided`.

Where the project has [Proving Ground](https://github.com/krzysztofdudek/ProvingGround), a new port in your input means a simulated side and a contract there.
