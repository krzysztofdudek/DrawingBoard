# Architecture and law

For the architect's part.

## When something is missing

- **No law:** ask the owner once whether to have one. The skill `lawcheck:setup` writes it from the code. A new project gets its first law from its first design, and the example of [Proving Ground](https://github.com/krzysztofdudek/ProvingGround) is a good start; add a type for `offers.ts` (below) and put it on the list of `use-case`. Without a law the document alone says what goes where.
- **A law without a document:** write one line for each type and rule: what it is for, or that nobody knows.
- **No word on who changes the law:** Lawcheck then lets any agent add a type. The last sentence of the lines for `AGENTS.md` keeps the law from whoever writes code.

## Find what changed

Read the diff of the design since the last change that landed, not the request. For each line, write down the paths of the files that will carry it, and ask `lawcheck explain <path>`:

| It prints | Then |
|---|---|
| a type whose `about` is true of the file, and a `may use` that covers it | Nothing to change in the law. |
| a type whose `about` is not true of the file | A new kind of file has landed in a folder by accident. Give it a type and a path of its own. |
| no type, and only the area is new | The pattern is too narrow. Widen it to `*` once, so that the next area needs nothing. |
| no type, and the kind is new | A new type. |
| a `may use` that lacks something | Look for another arrangement first: a port, a value handed in by the composition, the code moved to the side that may. |

Then change the document and the law together. A design goes back to the designer when it needs a looser law, or when changing it a little saves much code.

## The shape

This is the shape of a new application. An old one keeps its own, and a new area in it looks like its best neighbour. A new shape for old code is a request like any other, and the owner agrees to it first.

- **A hexagon.** What the product knows and decides stands inside. Everything outside it, the clock included, sits behind a port that the inside owns. With Proving Ground in the project, a new port also needs a simulated side and a contract.
- **Areas are parts of their own.** `src/<area>/` holds all the layers of one part of the product. Other areas see one file of it, `offers.ts`, and of two areas only one uses the other.
- **One responsibility.** The `about` of a type is one sentence that is true of all its files. A file that needs an "and" in that sentence is two files.
- **The path says what a file is.** No `utils`, `helpers` or `common`: such a folder takes anything, so `lawcheck explain` always finds room in it.
- **Patterns, never lists of names.** With `src/*/ports/*.ts` a new area is a new folder and no change of the law. A single file named in the law is an exception and says why.

## A rule comes from a requirement

- One rule holds one requirement, and its message says what to do instead.
- Its `why` says what breaks, and for whom, and names the document that holds the requirement. Taste is no requirement.
- The document names each type and rule by its id, with the reason in full.
- What a law cannot see, such as "nobody gets the message twice", goes into the design as something a test sees. Where `lawcheck check` prints `uses-not-read`, it cannot read the uses of some files, and no `may_use` holds there. Say so in the document.

## Two rules worth copying

`may_use` compares types. With `*` in the place of the area it cannot tell two areas apart. This rule can. List it on each type of an area, the type of `offers.ts` included:

```js
// .lawcheck/rules/areas-apart.mjs
const area = (path) => /^src\/([^/]+)\//.exec(path)?.[1];
const shown = (path) => path === `src/${area(path)}/offers.ts` || path.startsWith('src/shared/ports/');

export async function check({ files: [file] }) {
  const { uses } = await file.uses();
  return (uses ?? [])
    .filter((use) => use.kind === 'file' && area(use.file) && area(use.file) !== area(file.path) && !shown(use.file))
    .map((use) => ({ line: use.line, message: `reaches into another area, ${use.file}; its offers.ts is the way in` }));
}
```

This one fails when the law has a type or a rule that the document does not name. It does not see one that is gone from the law, or a changed path. List it on a type whose paths are the document and `.lawcheck/law.yaml`:

```js
// .lawcheck/rules/document-names-the-law.mjs
import { readFileSync } from 'node:fs';

const keys = ['rules', 'types', 'why', 'status', 'context', 'companion', 'about', 'paths', 'content', 'may_use', 'waivers'];

export function check() {
  const document = readFileSync('docs/architecture.md', 'utf8');
  const ids = readFileSync('.lawcheck/law.yaml', 'utf8').matchAll(/^ +["']?([a-z0-9_-]+)["']?:(?=\s*(?:$|[#{&]))/gm);
  return [...ids]
    .map(([, id]) => id)
    .filter((id) => !keys.includes(id) && !document.includes(`\`${id}\``))
    .map((id) => ({ message: `docs/architecture.md does not name \`${id}\`` }));
}
```

## Show that it bites

For each new rule and each new or changed `may_use`, plant the mistake that a builder in a hurry would make, in a copy of the repository. `lawcheck check <file>` must exit 1 and name the rule you meant, or `forbidden-use` for a list. Put a correct file beside it that must pass; it shows a rule that is too strict.

Keep the faults in the repository, in a list that one command plants again: the one of Proving Ground when the project has it, else `.lawcheck/faults.mjs`, a script that copies the repository, writes one fault, runs the check and compares. Every fault from before must still be caught. Your own faults show only that the law catches what you thought of, so those of the reader who tried to refute the design join the list.

## Taking a kind of file out

The law cannot go first here, because the files need their type until the last one is gone. The architecture names the types and rules that leave. Only those may the builder take out, in the change that removes the last file, together with their names in the document and in the lists of other types.

## What costs more than it looks

- **A rule that a model judges:** one new word in its text or its `why`, and the model is asked about every file of the rule again. Change them once, at the end.
- **A long law:** above 1 MiB, 1,000 types or 10,000 rules every check stops with `file-too-large`. Lawcheck 0.1.0 also cuts what it tells an agent of the law at the start of a session to 8,000 characters. Past that, `lawcheck prime | tail -1` begins with "shortened to fit", and `about`, `why` and the lists are cut or missing. Merge types that keep the same rules, or take 0.2.0, which has no such limit.

## When the law gets looser

It does when code that it refused now passes: a wider `may_use`, a rule taken off a type, files moved to a type with fewer rules, an exception, a waiver, a pattern under `ignored`. That waits for the owner's yes, and so does a rule that old code breaks when this change will not mend it.

`lawcheck check --base <the commit before>` prints a note that names each change of the law, up to five; with `--json` all of them stand in `scope.law_changes`. Say of each whether it loosens.

**A new type can loosen the law without a word in that note.** So it starts with the rules and the `may_use` of its nearest neighbour, the type that would have taken the file otherwise. Each rule it lacks and each type it may use beyond that is looser. Its id in the lists of those who use it is not, as long as they reach nothing through it that their own list refuses.

## Before it lands

- `lawcheck check --base <the commit before>` passes, and the document explains each item of its note.
- `lawcheck check --full --base <the commit before>` names the old files that break a new rule. The design says which of them this change mends.
- Another change of the law landed first? Take it in, and plant all the faults again.

## When the code comes in

Whoever takes it in runs `git diff --name-only <Law> -- .lawcheck/law.yaml .lawcheck/rules`, with the commit from the order to build. It prints nothing, unless the architecture let a type go or another change of the law came in.
