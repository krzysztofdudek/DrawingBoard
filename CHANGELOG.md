# Changelog

## Unreleased

### Before you upgrade

- Put the new lines into the file your agents read, `AGENTS.md` or `CLAUDE.md`, in the place of the old ones that name your design, architecture and law. They now begin with "Before you write code for a feature or a change, open the skill drawing-board". The README has them in full. Without them agents opened the skill only when an order told them to.
- The page of input is gone. If you have one that nobody has built yet, move what it says under `Stays` and `Done` into the design, and delete the page.
- Every change that is not small now needs a reader who did not write the design. Let your agent start a second agent, or be ready to name somebody. Without a reader the agent does not start the code.

### Added

- Before any code, somebody who did not write the design tries to refute it and plants five mistakes of their own that the law should refuse. The skill has the order to give them, word for word.
- A limit for the size of a design: 5,000 new words, with the command that counts them. The agent cuts a bigger one and waits with the rest until the first part has code.
- A place for remarks that come while the design is being written: `## Open remarks` at its end. The design does not land while that heading is there.
- The check for small changes asks a third question: does anybody lose something they use? A change that makes your product stricter or looser no longer passes as small because the law has room for it.
- Steps for taking a feature out, with its tests, evidence and pictures, and for the types of the law that leave with it.
- One table for many requests on one surface, such as the options of a command.
- A place for the new text of a page that your product prints, such as its help, until the code is there.
- Two warnings about the law: how long it may get, and what a new word costs in a rule that a model judges.

### Changed

- On a small gap in the design the builder no longer stops. The builder takes the cautious answer, writes it into the design in the same change and lists it for you. The builder still stops when the law would have to change, when people would see something the design does not show, or when data could be lost.
- Whoever builds gets three lines: where in the design, which commit of the law, and what was decided without asking you. What else a builder needs stands in the design.
- The skill is about 900 words, down from 1,400.

### Fixed

- The skill said that `lawcheck:setup` writes a target architecture, and that an old file breaking a new rule fails the next change that touches it. Neither is true from Lawcheck 0.2.0. The text now holds for 0.1.0 and 0.2.0.

### Removed

- The worked example. The README has a short one.
- The Polish phrases in the description. If you write to your agent in another language and it does not open the skill, name the skill in your request.

## 0.1.0 (2026-12-22)

First version: the skill with one worked example, and plugins for Claude Code, GitHub Copilot CLI, OpenAI Codex, Cursor and Google Antigravity.
