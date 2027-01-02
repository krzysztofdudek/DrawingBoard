# Changelog

## 0.3.0 (2027-01-02)

### Added

- If your product has a map, the agent reads it before it designs. The design says which wish of a person it serves, what does something like it already, and where the new thing stands. When the code comes back, the agent compares the map before and after. Without a map it works as before, and for a large product it may propose one. [Proving Ground](https://github.com/krzysztofdudek/ProvingGround) says how to build it.
- The agent draws a new look with the real screens of your application, on a branch.
- How an agent reports a fault of this skill. It shows you the exact text before it opens an issue.

### Fixed

- The page on architecture and law did not know the note that Lawcheck 0.3.0 prints about a looser type. It now says when that note stays silent.

## 0.2.0 (2026-12-27)

### Before you upgrade

- **Swap the old lines in `AGENTS.md` or `CLAUDE.md` for the new ones.** The old ones say "Changes start there, with the skill drawing-board". The new ones begin with "Before you write code for a feature or a change, open the skill drawing-board", and [the README has them in full](https://github.com/krzysztofdudek/DrawingBoard#set-this-up-first). With the old lines agents opened the skill only when a request named it. The agent does not swap them for you, because the old ones name the skill too.
- The page of input is gone. If you have one that nobody has built yet, move what it says under `Stays` and `Done` into the design, and delete the page.
- Every change that is not small now needs a reader who did not write the design. Let your agent start a second agent, or be ready to name somebody. Without a reader that part waits without code, and the agent goes on with the rest.

### Added

- Before the code of a change that is not small, somebody who did not write the design tries to refute it. When the law changed, they also plant five mistakes of their own that it should refuse. The skill has the order to give them, word for word.
- A limit for the size of a design: 5,000 new words, with the command that counts them. The agent cuts a bigger one and waits with the rest until the first part has code.
- A place for remarks that come while the design is being written: `## Open remarks` at its end. The design does not land while that heading is there.
- The check for small changes asks a third question: does anybody lose something they use? A change that makes your product stricter or looser no longer passes as small because the law has room for it. The agent holds that part back and asks you, so you may get a question where you expected finished code.
- Steps for taking a feature out, with its tests, evidence and pictures, and for the types of the law that leave with it.
- One table for many requests on one surface, such as the options of a command.
- When several agents will build at the same time, the design also says who builds what and how the parts meet: the name each part is called by, what it takes, what it gives back and what it does when it cannot. It is in the repository before the code, like the law, and binds until the parts are joined.
- A place for the new text of a page that your product prints, such as its help, until the code is there.
- Two warnings about the law: how long it may get, and what a new word costs in a rule that a model judges.

### Changed

- On a small gap in the design, such as one more way to sort a list, the builder no longer stops. The builder takes the cautious answer, writes it into the design in the same change and lists it for you. The builder still stops when the law or an agreement with another builder would have to change, when it takes a new screen, command, file format or stored field, when it costs money or reaches people outside, or when somebody would lose something.
- Whoever builds gets three lines: where in the design, which commit of the law, and what was decided without asking you. What else a builder needs stands in the design.
- A change that the law has room for needs only the last part of the page on architecture and law.
- When you ask for a feature to go, or for stored data to be deleted, and your words name exactly that and show you know whether it can come back, the agent no longer asks you again.
- One command, down from two, shows whether a builder changed the law or waived a rule.
- In a project without a law the agent asks whether you want one only when a change needs it. When you say no, it writes that down and does not ask again.
- In a repository you share with others the agent asks before it adds its lines to `AGENTS.md` or `CLAUDE.md`.
- The skill is about 1,000 words, down from 1,400. The page on architecture and law is longer, so a change that needs both reads about 2,400 words, down from 2,600.

### Fixed

- The skill said that `lawcheck:setup` writes a target architecture, and that an old file breaking a new rule fails the next change that touches it. Neither is true from Lawcheck 0.2.0. The text now holds for 0.1.0 and 0.2.0.

### Removed

- The worked example. The README has a short one.
- The Polish phrases in the description. Four requests in Polish still opened the skill with the new lines. If you write to your agent in another language and it does not open the skill, name the skill in your request.

## 0.1.0 (2026-12-22)

First version: the skill with one worked example, and plugins for Claude Code, GitHub Copilot CLI, OpenAI Codex, Cursor and Google Antigravity.
