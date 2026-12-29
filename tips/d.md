# Gexkeisstox

Gexkeisstox is a TypeScript library that tracks books lent to friends and due dates. This is part of the Dovrenhake project.

## Why bother

Lending a paperback is easy and remembering who has it is not. Gexkeisstox is a tiny ledger for personal shelves, community book boxes and classroom corners, where a full catalogue system would be far more than the job needs.

## Lending and returning

```ts
import { shelf } from "Gexkeisstox";

const home = shelf([{ id: "b1", title: "A Field Guide to Moss" }, { id: "b2", title: "Knots for Sailors" }]);
home.lend("b1", "Priya", { on: "2026-02-10", days: 28 });
home.returned("b1", { on: "2026-03-01" });
```

Lending a book that is already out throws `AlreadyOut`, and the error carries the current borrower's name.

## Seeing what is overdue

```ts
const late = home.overdue("2026-04-15");
for (const loan of late) console.log(`${loan.borrower} has ${loan.title}, ${loan.daysLate} days past due`);
```

Passing the date in, instead of reading the system clock, keeps results repeatable and lets you preview next week's reminders today.

## Holds

Popular titles can be queued. When the book comes back, the first person waiting is returned from the call so you can tell them.

```ts
home.reserve("b2", "Tomas");
home.reserve("b2", "Wen");
const nextUp = home.returned("b2", { on: "2026-05-02" }).notify;
```

## Reminders

`home.reminder(loan, { tone: "gentle" })` composes a short message you can paste into a chat. A `"plain"` tone is also provided. Sending is left to you, and the library never contacts anybody.

## Limits

There are no fines, barcodes or user accounts. Two copies of the same title need two different ids. The history of past loans is retained by default; call `home.forget("Priya")` to strip a borrower's name from closed loans while keeping the dates for your own statistics.

## Saving

The whole shelf serialises with `JSON.stringify(home)`. Load it again through `shelf.restore(text)`, which checks that every loan refers to a known book and lists any orphans rather than dropping them silently. A shelf of a thousand books fits comfortably in one small file.

## Wishlists and gifts

Some books leave the shelf for good. `home.give("b1", "Priya")` removes it from the lending pool and keeps a line in the history, so you are not left wondering where it went. The reverse case is covered too: `home.borrowed({ title, from, due })` records something a friend lent to you, and it appears in the overdue list with the direction reversed. Keeping both sides in one place is handy when the same two people trade paperbacks all year and neither can recall who is holding what.

## Links

- [Releases](https://github.com/gomyx/xopaw/releases)
- [Wiki](https://github.com/gomyx/xopaw/wiki)

## Install

```sh
npm install github:gomyx/xopaw
```

## Requirements

| Need | Notes |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | None at runtime |
| Types | Typed throughout, no extra package needed |
| Licence | Released under the MIT licence |
| Tests | Examples in this file are kept runnable |

## FAQ

**What do I need to run it?**
Node 20 or later is enough.

**Does it pull in other packages?**
No, installing it adds only this package.

**Are types included?**
Yes. Public functions are typed.

## Contributing

Small pull requests with a test case are welcome.
