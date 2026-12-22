# Drawing Board

A skill for coding agents. It turns a request into input for implementation before anyone writes code. The change is designed into the application you have, then worked into its architecture and its law.

## Why

I build with coding agents. They start writing at once, and I kept paying for the same three things:

- **The law gave way to the code.** An agent could not fit its code into a rule, so it widened the rule. Another agent happened to notice. The code then went in with the rule as it was.
- **Corrections lay beside the thing they corrected.** After two days one project had an architecture document and more than twenty files with corrections and trials around it.
- **The law came last.** One project got its rules after its code. More than 5,000 places in it still broke them when I last counted.

So now a request goes through design and architecture first. The rules are in the repository before the code, and code that does not fit goes back to the drawing board.

## What the agent does

1. **It checks whether the change is small.** If the design already says it and the law has room for it, the agent builds it and skips the rest. `lawcheck explain <path>` answers the second half.
2. **It takes the requests together.** Two people who want something from the same screen get one design.
3. **It designs.** The project's own drawings, prototype or text change, and the old version goes. A command-line tool or a library has a design too: what you type and what comes back.
4. **It changes the architecture and the law.** The rules are for [Lawcheck](https://github.com/krzysztofdudek/Lawcheck). Each new one has a reason, and the agent plants a fault to see the rule catch it.
5. **It writes one page.** That page is the input for whoever builds. The skill ends there, and your project plans and tests in its own way.

The builder never changes the law. Two commands show whether that held.

## What the page looks like

The skill comes with one worked example. A bakery's owner writes: "People forget to collect. Can it text them the evening before? I want to read the words first. And if it fails I want to press it myself." This is the page at the end:

```
Customers with a number get a text the evening before
Asked:   Pia: "text them the evening before", "read the words first", "press it myself" if it fails.
         Olek: a telephone number with each order.
Changes: fewer orders left on the shelf; the day's list says who knows and who does not
Works:   docs/design.md, "Adding an order", "The day's list", "Texts"
Place:   new area src/reminders; new type message; src/orders gets offers.ts; no old code breaks
Stays:   `orders add` without a number works as today; stored orders are read as they are
Done:    a day with a texted order, one without a number and a failed one prints the sample;
         `--show` prints the words that are sent; running `orders text` twice sends one text per order
Law:     7de5059
Decided: Pia: one paid text per order. Without asking: 18:00, from the computer's timer
```

The whole way from the first sentence to this page is in [the example](skills/drawing-board/references/example.md).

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

## Use

Ask for what you want, the way you would anyway:

- "Customers should get a text the evening before."
- "Here are eight remarks from the people who use it. Design this first."
- "This does not fit the law. Back to the drawing board."

## Beside Proving Ground

[Proving Ground](https://github.com/krzysztofdudek/ProvingGround) is the sister skill. Drawing Board ends before the code. Proving Ground makes the tests of that code fast and worth trusting. Each works without the other.

## Limits

- The skill is new. The method comes from my own projects. A draft of the text was tried on one small invented project, with two requests. A second agent then tested its commands and rules, and I mended what it found.
- Lawcheck reads imports in twelve languages. In others the law can say where files go, and it cannot say who uses whom.
- The two ready rules are written for paths like `src/<area>/`. Another layout needs them changed.

[MIT](LICENSE). Made by [Krzysztof Dudek](https://github.com/krzysztofdudek).
