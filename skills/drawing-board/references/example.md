# One request, from its first sentence to the input

An invented bakery takes orders with a command-line tool. `docs/design.md` shows each command with its output, `docs/architecture.md` lists the kinds of files, and the law has eight types and two rules.

Pia, who owns the bakery, writes: **"People forget to collect. Can it text them the evening before? I want to read the words first. And if it fails I want to press it myself."**

## Does it need the board?

The design says nothing of texts, so the first check fails.

## Together

`grep -rn "not built yet" docs` finds one open part that nobody builds: Olek wants a telephone number with each order. Without a number there is no text. One design, one input.

## Design

`orders day` already answers "who comes tomorrow?", so it carries the news and no new list is made. In `docs/design.md` the old samples are gone and these stand in their place:

```
$ orders add friday 9:15 Lena "4 rye" 5550103        (not built yet: today without the number)
Lena, friday 9:15: 4 rye. Text to 5550103.

$ orders day friday                                  (not built yet: today without the last column)
 7:30  Nadia   2 rye         texted thu 18:00
 8:00  Bruno   1 poppy roll  no number
 9:15  Lena    4 rye         not sent, the text service did not answer
```

One command is new, because no present one sends anything. The computer's own timer runs `orders text tomorrow` at 18:00, and Pia runs the same command by hand:

```
$ orders text friday --show
Lena   5550103   Your order is ready on friday from 9:15. Pia's bakery

$ orders text friday
Texted Lena. Nadia has it since thu 18:00. Bruno has no number.
```

Orders stored before the change have no number and show `no number`.

## Architecture and law

| Piece | `lawcheck explain` says | So |
|---|---|---|
| `src/reminders/commands/text.ts`, `use-cases/`, `ports/`, `adapters/` | `command`, `use-case`, `port`, `adapter` | nothing to change; a new area is a new folder |
| `src/orders/offers.ts` | `offer` | nothing to change; the reminders read and mark the orders through it, and the orders know nothing of reminders |
| `src/reminders/messages/ready-tomorrow.ts` | `none: no type's paths match it` | the tool has never spoken to a customer: a new kind of file |

"I want to read the words first" is the requirement. If the words looked anything up by themselves, Pia could read one text and her customer get another. One row joins the table in `docs/architecture.md`:

> | `message` | `src/*/messages/` | the words a customer gets, made only from the facts handed in, so that Pia reads exactly what is sent (not built yet) |

And one type joins the law. Its nearest neighbour is `use-case`; it keeps that type's rule and may use less:

```yaml
  message:
    about: The words a customer gets, made from the facts handed in. Looks nothing up.
    paths: ["src/*/messages/**"]
    rules: [areas-apart]
    may_use: [domain]
```

The planted fault is a message that asks the text service:

```
src/reminders/messages/ready-tomorrow.ts:1  error[forbidden-use]  message may not use port (src/reminders/ports/texts.ts); its may_use is [domain]
```

A message made from its arguments passes. Lawcheck's note reads `adds the type message; widens may_use of the type use-case by message`. A use case reaches nothing new through it, so nothing got looser.

One question went to Pia, because it costs money and reaches her customers: may each order send one text, at the price of the service? She said yes. Then design, architecture, law and fault landed as `7de5059`.

## The input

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
