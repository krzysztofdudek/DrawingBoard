# Architecture and law

For a change that needs more than the law has room for.

## When something is missing

- **No law:** ask the owner once whether to have one, and go on: until then the document alone says what goes where. A no goes into the lines of `AGENTS.md` as `Law: none`, so that nobody asks again. The skill `lawcheck:setup` writes a law from the code. A new project gets its law from its first design: start from the example of [Proving Ground](https://github.com/krzysztofdudek/ProvingGround) and add a type for `offers.ts` (below), also to the list of `use-case`.
- **A law without a document:** write one line for each type and rule: what it is for, or that nobody knows.

## Find what changed

Read the diff of the design, not the request, and run `lawcheck explain <path>` for each file that will carry it, one path at a time:

| It prints | Then |
|---|---|
| a type whose `about` is not true of the file | The folder took a new kind of file by accident. Give it a type and a path of its own. |
| no type, and only the area is new | Widen the pattern to `*` once, so that the next area needs nothing. |
| no type, and the kind is new | A new type. |
| a `may use` that lacks something | First try a port, a value handed in by the composition, or the code moved to the side that may. |

Then change the document and the law together. When the design needs a looser law, or changing it a little saves much code, change the design first.

## The shape

This is for a new application. An old one keeps its shape, and a new area in it looks like its best neighbour. Reshaping it is a request of its own.

- **A hexagon.** What the product knows and decides stands inside. Everything outside it, the clock included, sits behind a port that the inside owns. With Proving Ground in the project, a new port also needs a simulated side and a contract.
- **Areas are parts of their own.** `src/<area>/` holds all the layers of one part of the product. Other areas see one file of it, `offers.ts`, and of two areas only one uses the other.
- **One responsibility.** The `about` of a type is one sentence that is true of all its files. A file that needs an "and" in it is two files.
- **The path says what a file is.** No `utils`, `helpers` or `common`: such a folder takes anything, so the law always finds room in it.
- **Patterns, never lists of names.** With `src/*/ports/*.ts` a new area needs no change of the law. A single file named in the law says why.

## A rule comes from a requirement

- One rule holds one requirement, and its message says what to do instead.
- Its `why` says what breaks, and for whom, and names the document that holds the requirement. Taste is no requirement.
- The document names each type and rule by its id, with the reason in full.
- What a law cannot see, such as "nobody gets the message twice", goes into the design as something a test sees. Where `lawcheck check` prints `uses-not-read`, no `may_use` holds. Say so in the document.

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

For each new rule and each new or changed `may_use`, plant the mistake that a builder in a hurry would make, in a copy of the repository. `lawcheck check <file>` must exit 1 and name the rule you meant, or `forbidden-use` for a list. A correct file beside it must pass.

Keep the faults in the repository, in a list that one command plants again: the one of Proving Ground when the project has it, else `.lawcheck/faults.mjs`, which writes each fault into a copy, runs the check and compares. Every fault from before must still be caught.

A mistake of the reader's that passed becomes a rule and joins the list, or the document says that the law cannot see it.

## Taking a feature out

- Search for its command and its types with `git grep -il <name>`, and for files with `git ls-files | grep -i <name>`. The order to build lists all that goes, tests, evidence and pictures too. Changelogs, decision records and migrations stay.
- The law cannot go first here: the files need their type until the last one is gone. The architecture names the types and rules that leave, and the order repeats them in a fourth line, `Leaves the law: export-file`. The builder takes out only those, in the change that removes the last file, with their names in the document, in the lists of other types and in the list of faults.

## What costs more than it looks

- **A rule that a model judges:** one new word in its text or its `why`, and the model is asked about every file of the rule again. Change them once, at the end.
- **A long law:** Lawcheck 0.1.0 shows an agent at most 8,000 characters of it. Take a later version, or merge types that keep the same rules.

## When the law gets looser

It does when code that it refused now passes: a wider `may_use`, a rule taken off a type, files moved to a type with fewer rules, a waiver, a pattern under `ignored`. That waits for the owner's yes, and so does a rule that old code breaks when this change will not mend it. An urgent repair may go out first with a waiver the owner agreed to; taking the waiver out is the next request.

`lawcheck check --base <the commit before>` must pass. Its note names each change of the law, up to five; with `--json` all of them stand in `scope.law_changes`. The document gives the reason for each, and the commit says which of them loosen.

**A new type can loosen the law without a word in that note.** Lawcheck 0.3.0 adds a note of its own, but only once a file lies there, and your law lands before the files. So it starts with the rules and the `may_use` of its nearest neighbour, the type that would have taken the file otherwise. Each rule it lacks and each type it may use beyond that is looser. So is its id in the list of a type that reaches through it what its own list refuses.

## Before it lands

Landed means on the branch the code will start from.

- `lawcheck check --full --base <the commit before>` names the old files that break a new rule. The design says which of them this change mends. With 0.1.0 the others fail the next change that touches them; later versions count them as debt.
- Another change of the law landed first? Take it in, and plant all the faults again.
- New text for a page that the product prints, such as its help, waits in one file beside the design until the code is there.
- Count the new words: commit, then `git diff --word-diff=porcelain <commit before> -- <design> <architecture> | grep '^+[^+]' | wc -w`. Drawings and prototypes do not count. When no part is of use alone, the owner may allow more.
