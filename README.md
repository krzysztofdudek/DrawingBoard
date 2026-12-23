# Drawing Board

A skill for coding agents. It turns a request into a design that somebody else has tried to refute, before anyone writes code. The change is worked into the application you have, then into its architecture and its law.

## Why

I build with coding agents. They start writing at once, and I kept paying for the same three things:

- **The law gave way to the code.** An agent could not fit its code into a rule, so it widened the rule. Another agent happened to notice. The code then went in with the rule as it was.
- **Corrections lay beside the thing they corrected.** After two days one project had an architecture document and more than twenty files with corrections and trials around it.
- **The law came last.** One project got its rules after its code. More than 5,000 places in it still broke them when I last counted.

Now a request goes through design and architecture first. The rules are in the repository before the code.

## Set this up first

An agent does not open this skill by itself. In my first two days with it, agents opened it 20 times, and each time an order had told them to. So put this into the file your agents read, `AGENTS.md` or `CLAUDE.md`, with your own paths:

> Before you write code for a feature or a change, open the skill drawing-board. Say so in every order that hands such work on. Design: `docs/design.md`. Architecture: `docs/architecture.md`. Law: `.lawcheck/`. Whoever writes code does not touch the law, new types included.

If the lines are missing, the skill tells the agent to add them and to let you know. I have not measured yet how often the lines alone are enough. When you order a change, name the skill too.

## What the agent does

1. **It checks whether the change is small.** The design already says it, the law has room for it, and nobody loses anything they use. Then the agent builds it and skips the rest.
2. **It takes the requests together.** Two people who want something from the same screen get one design.
3. **It designs.** The project's own drawings, prototype or text change, and the old version goes. A command-line tool or a library has a design too: what you type and what comes back. A design may grow by 5,000 words at most. A bigger one is cut, and the first part gets its code before the next is designed.
4. **It changes the architecture and the law.** The rules are for [Lawcheck](https://github.com/krzysztofdudek/Lawcheck). Each new one has a reason, and the agent plants a fault to see the rule catch it.
5. **It hands the design to somebody who did not write it.** A fresh agent tries to show where the design fails, and plants mistakes that the law should refuse. I looked at five designs of mine that had such a reader. All five needed mending. In another project the law caught all 81 mistakes its author had thought of, and none of the 10 a stranger planted.

The skill ends there, and your project plans, builds and tests in its own way.

The builder never changes the law. When the design is silent on something small, the builder takes the cautious answer and writes it into the design in the same change. The builder stops when the law would have to change, when you would see something the design does not show, or when data could be lost.

## What it looks like

A bakery takes orders with a command-line tool. Its owner writes: "People forget to collect. Can it text them the evening before? I want to read the words first." The design then shows what the owner types and what comes back:

```
$ orders text friday --show        (not built yet)
Lena   5550103   Your order is ready on friday from 9:15. Pia's bakery

$ orders text friday               (not built yet)
Texted Lena. Bruno has no number.
```

Whoever builds it gets three lines:

```
Design: docs/design.md, "Texts"
Law: 7de5059, the last commit that changed design or law
Decided without asking: texts leave at 18:00
```

## Install

**Claude Code**

```
claude plugin marketplace add krzysztofdudek/DrawingBoard
claude plugin install drawing-board@drawing-board-marketplace
```

**GitHub Copilot CLI**

```
copilot plugin marketplace add krzysztofdudek/DrawingBoard
copilot plugin install drawing-board@drawing-board-marketplace
```

**OpenAI Codex**

```
codex plugin marketplace add krzysztofdudek/DrawingBoard
codex plugin add drawing-board@drawing-board-marketplace
```

**Cursor**

```
git clone https://github.com/krzysztofdudek/DrawingBoard ~/.cursor/plugins/local/drawing-board
```

Then run **Developer: Reload Window**.

**Google Antigravity**

```
agy plugin install https://github.com/krzysztofdudek/DrawingBoard
```

I installed it in Claude Code, Copilot and Codex on Linux. A session in Claude Code found the skill. I ran no session in Copilot or Codex, and I have not tried Cursor or Antigravity at all.

The law needs Lawcheck: `npm i -g lawcheck`. If your project has no law yet, the agent asks you once whether you want one.

Then add the lines from [Set this up first](#set-this-up-first).

## Use

Ask for what you want, the way you would anyway:

- "Customers should get a text the evening before."
- "Here are eight remarks from the people who use it. Design this first."
- "Take the old export out."
- "This does not fit the law. Back to the drawing board."

## Beside Proving Ground

[Proving Ground](https://github.com/krzysztofdudek/ProvingGround) is the sister skill. Drawing Board ends before the code. Proving Ground makes the tests of that code fast and worth trusting. Each works without the other.

## Limits

- Nobody has worked with this version yet. I changed the text after reading what agents did with 0.1.0 in my own projects over two days. I have not compared the two versions on the same request.
- I cannot say that a design made this way saves work later. In one project, reviewers corrected most parts that were built from a design, and most repairs that had none.
- The limit of 5,000 words is my guess. It lies above four designs of mine, of 3,800 to 4,600 words, that had their code within a day.
- Lawcheck knows who uses whom only in [the languages it reads](https://github.com/krzysztofdudek/Lawcheck/blob/main/docs/languages.md). In others the law can still say where files go.
- The two ready rules are written for paths like `src/<area>/`. Another layout needs them changed.

[MIT](LICENSE). Made by [Krzysztof Dudek](https://github.com/krzysztofdudek).
