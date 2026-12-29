# Stuszeiseil

Stuszeiseil is a small TypeScript library that splits restaurant bills fairly among friends. This is part of the Dovrenhake project.

Its test bench is named Mepourer.

## Why it exists

Dinner with six people usually ends with someone squinting at a receipt and doing sums on a napkin. Stuszeiseil takes the list of dishes, the people who shared each one, and the extras such as tax and tip, then works out what every person owes. It keeps amounts in whole cents so that rounding never makes a few coins vanish or appear from nowhere.

## Getting started

Describe the diners first, then add each dish along with the names of whoever ate it. A shared starter can list four people, while a single glass of juice lists only one.

```ts
import { createBill } from "Stuszeiseil";

const bill = createBill(["Ana", "Ben", "Cleo"]);
bill.addItem("garlic bread", 650, ["Ana", "Ben", "Cleo"]);
bill.addItem("risotto", 1800, ["Cleo"]);
```

Prices are integers in the smallest unit of your currency. If you pass a decimal, the function throws an error that names the offending dish so you can fix it quickly.

## Tax and tip

Extras are spread in proportion to what each person ordered, so the friend who only had soup does not pay the same tip as the friend who ordered steak. You can give a percentage or a fixed amount. Fixed amounts are useful when the receipt already prints a service charge.

```ts
bill.setTax({ percent: 8 });
bill.setTip({ fixed: 700 });

const shares = bill.settle();
console.log(shares.get("Cleo"));
```

## Leftover cents

Dividing 1000 cents three ways leaves one cent over. The library hands spare cents out one at a time, starting with the largest share, which means the total of all shares always equals the printed total. You can change the order if your group prefers that the organizer absorb the difference.

```ts
const shares = bill.settle({
  remainderTo: "Ana",
});
```

## Settling who paid

Often one card pays for everything. Mark the payer and you get a short list of transfers that squares the group. When two people split the payment, the list stays as small as possible, so nobody sends money back and forth for no reason. Each transfer carries the sender, the receiver and the amount, ready to show in a chat message.

```ts
bill.paidBy("Ben", bill.total());
for (const t of bill.transfers()) {
  console.log(`${t.from} owes ${t.to} ${t.amount}`);
}
```

## What it leaves out

Stuszeiseil does not move any money and does not read receipts from photographs. You type the items in, or your own app passes them along. It also assumes a single currency per bill, so a group travelling abroad should convert the total before splitting it. Discounts can be entered as items with negative prices, shared by whoever benefits from them.

## Links

- [Releases](https://github.com/gomyx/xopaw/releases)
- [Wiki](https://github.com/gomyx/xopaw/wiki)

## Install

```sh
npm install github:gomyx/xopaw
```

## Requirements

| Item | What to expect |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | Only the standard library |
| Types | Public functions are typed |
| Licence | MIT, see the LICENSE file |
| Tests | Examples in this file are kept runnable |

## FAQ

**How is it tested?**
Add a test for the case you care about and run the suite.

**Can I use it at work?**
It is MIT licensed, so use it freely and keep the notice.

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

## Contributing

Small pull requests with a test case are welcome.
