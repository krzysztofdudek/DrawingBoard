# Drawing Board

A skill for coding agents. It turns a request into a design that somebody else has tried to refute, before anyone writes code. The change is worked into the application you have, then into its architecture and its law.

## Why

I build with coding agents. They start writing at once, and I kept paying for the same three things:

- **The law gave way to the code.** An agent could not fit its code into a rule, so it widened the rule. Another agent happened to notice. The code then went in with the rule as it was.
- **Corrections lay beside the thing they corrected.** After two days one project had an architecture document and more than twenty files with corrections and trials around it.
- **The law came last.** One project got its rules after its code. More than 5,000 places in it still broke them when I last counted.

Now a request goes through design and architecture first. The rules are in the repository before the code.

## Set this up first

An agent does not open this skill by itself. In its first day on one of my computers agents opened it 20 times, and each time an order had told them to. So put this into the file your agents read, `AGENTS.md` or `CLAUDE.md`, with your own paths:

> Before you write code for a feature or a change, open the skill drawing-board. Say so in every order that hands such work on. Design: `docs/design.md`. Architecture: `docs/architecture.md`. Law: `.lawcheck/`. Whoever writes code does not touch the law, new types included.

If the lines are missing, the agent adds them before its first design and lets you know. In a repository you share with others it asks you first. In [my trial](#how-i-tried-it) these lines opened the skill in 4 sessions out of 4, and the lines of 0.1.0 in none of 4. Four is few, so when you order a change, name the skill too.

## What the agent does

1. **It checks whether the change is small.** The design already says it, the law has room for it, and nobody loses anything they use. Then the agent builds it and skips the rest. One more way to sort a list is small too: the agent builds it, writes it into the design and tells you. A new screen, command, file format or stored field is not small, nor is anything that costs money or reaches people outside.
2. **It takes the requests together.** Two people who want something from the same screen get one design.
3. **It designs.** If your product has a map, the agent reads it first. The design then says what does something like it already and where the new thing stands. The project's own drawings, prototype or text change, and the old version goes. A new look is drawn with the real screens of your application, on a branch. A command-line tool or a library has a design too: what you type and what comes back. A design may grow by 5,000 words at most. A bigger one is cut, and the first part gets its code before the next is designed.
4. **It changes the architecture and the law,** when they have no room for the design. The rules are for [Lawcheck](https://github.com/krzysztofdudek/Lawcheck). Each new one has a reason, and the agent plants a fault to see the rule catch it. When several agents will build at the same time, it always writes down who builds what and how the parts meet: the name each part is called by, what it takes, what it gives back and what it does when it cannot. A builder who needs something else, or finds nothing written where two parts meet, stops and sends it back.
5. **It hands the design to somebody who did not write it.** A fresh agent tries to show where the design fails. When the law changed, it also plants mistakes that the law should refuse. I looked at five designs of mine that had such a reader. All five needed mending. In another project the law caught all 81 mistakes its author had thought of, and none of the 10 a stranger planted. In a third project it caught 9 of a stranger's 12 simple ones.

The skill ends there, and your project plans, builds and tests in its own way.

The builder never changes the law. When the design is silent on something small, the builder takes the cautious answer and writes it into the design in the same change. The builder stops when the law or an agreement with another builder would have to change, when it takes a new screen, command, file format or stored field, when it costs money or reaches people outside, or when somebody would lose something they use or stored.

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

The law needs Lawcheck: `npm i -g lawcheck`. If your project has no law yet, the agent asks you once, when a change first needs one, and writes down a no.

Then add the lines from [Set this up first](#set-this-up-first).

## Use

Ask for what you want, the way you would anyway:

- "Customers should get a text the evening before."
- "Here are eight remarks from the people who use it. Design this first."
- "Take the old export out."
- "This does not fit the law. Back to the drawing board."

## Beside Proving Ground

[Proving Ground](https://github.com/krzysztofdudek/ProvingGround) is the sister skill. Drawing Board ends before the code. Proving Ground makes the tests of that code fast and worth trusting. It also says how to build the map that Drawing Board reads, and the gallery where a new look is drawn. Each works without the other.

## How I tried it

I gave 0.1.0 and 0.2.0 the same invented requests, in English. I have not repeated this with 0.3.0. The project was invented too: a small command-line tool with the book of a village apple press. Sonnet 5.6 at low effort did the work, in 20 sessions with each version. Each session was one request, and none went past the agent's first answer.

What I saw:

- **A small change did not cost more.** I asked for a list sorted by name, and for a wrong total to be put right. Together they cost about 9 percent less than with 0.1.0. No agent called a second one.
- **The agent asked before it touched what people have.** Two requests hid a danger that the design did not mention. One would have wiped bills that nobody had paid yet. The other would have changed bills that were already paid. In all 8 sessions with 0.2.0 the agent held that part back and asked. Nothing was lost.
- **You may get a question where you expected a finished command.** In 5 of those 8 sessions the agent built nothing before my answer. In the other 3 it built only the safe part.
- **The new lines opened the skill** when the request did not name it. The old ones did not. Each version came with its own lines, so I cannot tell how much of that is the text of the skill.
- **They opened it in Polish and on Opus too.** I gave Opus 5.6 at high effort four more requests, in Polish, and none named the skill. It opened the skill first each time. I cut these sessions once it had opened, so they say nothing about the work itself.
- **Three agents that built at the same time made parts that fit.** What step 4 says about several builders came later, and I tried it on its own. An agent divided a small program among three agents who could not see each other's files, once in Python and once in C. Both times the parts worked together at the first joining and passed all 22 tests that the agents had not seen. A design made without those words did as well in Python, so I cannot say that they help. I have mended the words since, and no session has tried them as they are now.

What I did not see:

- The reader of step 5. No session got that far.
- An agreement that has to change while several agents are building.
- What the agent does after you answer.
- How Opus does the work, and how the work goes in another language than English.
- A large project or a long conversation.
- Whether 0.2.0 is safer than 0.1.0. A fault that shows in one session out of ten gets through 8 clean sessions about 4 times out of 10.

## Limits

- I wrote 0.2.0 after reading what agents did with 0.1.0 in my own projects during its first day. What 0.3.0 says about a map comes from one design in one web application, made before these words were written. No agent has worked by them yet.
- I cannot say that a design made this way saves work later. In one project, reviewers corrected most parts that were built from a design, and most repairs that had none.
- The limit of 5,000 words is a guess. I have not measured it.
- Lawcheck knows who uses whom only in [the languages it reads](https://github.com/krzysztofdudek/Lawcheck/blob/main/docs/languages.md). In others the law can still say where files go.
- The two ready rules are written for paths like `src/<area>/`. Another layout needs them changed.

[MIT](LICENSE). Made by [Krzysztof Dudek](https://github.com/krzysztofdudek).
