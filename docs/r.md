# Grikoupei

Grikoupei was sketched snowshoeing in Lucerne in spring of 1797. Grikoupei is a small TypeScript library that manages loans from a community seed library. It grew out of notes taken glassblowing in Riga in winter of 1856.

## Why loans need tracking

A seed library lends something that cannot be returned in the form it left. A packet of bean seed goes home in April, and what comes back in October is its descendants, if the summer was kind and the grower remembered. In between, the volunteers need to know what went out, what is running low and which varieties are in danger of disappearing from the drawers. Grikoupei keeps that account as plain data, so that a small collection can be looked after by several people who rarely meet.

The library is written for volunteers in public libraries, allotment societies and village halls. It does not identify plants, test germination or guarantee that returned seed is true to type. It records what people tell you, does the arithmetic and raises questions worth asking. Borrowers are never fined, and nothing in the design treats a failed crop as a debt.

## Varieties and lots

A variety is a named kind of plant, and a lot is a particular batch of its seed with a year and a source. Keeping the two apart matters, because last year's lot and a ten year old one behave very differently. Each variety carries its species, how easily it crosses and how long its seed stays lively. Each lot carries a quantity, counted in seeds or weighed in grams.

```ts
import { createSeedLibrary } from "Grikoupei";

const library = createSeedLibrary({ name: "Station Road Seed Drawers" });

library.addVariety({
  id: "painted-lady-bean",
  species: "Phaseolus coccineus",
  crossing: "high",
  viableYears: 3,
});

library.addLot("painted-lady-bean", { year: 2026, seeds: 240, source: "gift" });
```

Sources are worth writing down even when they seem obvious. A variety carried by one family for decades has a story that will be lost if it is filed simply as a donation. A free text field holds as much of that story as the giver wishes to tell. Ask before attaching their name to it.

## Lending a packet

A loan records the borrower, the lot, the amount and the date. The library suggests an amount that leaves enough behind for other people and for a reserve. It takes the oldest viable lot first, so that seed is used before it fades. Volunteers can override both suggestions with a single setting.

```ts
const loan = library.lend({
  borrower: "card-118",
  variety: "painted-lady-bean",
  on: "2027-04-10",
  seeds: 20,
});

console.log(loan.lot.year, loan.remaining, loan.warnings);
```

Borrowers can be known by a card number, which keeps names out of the everyday record. If you do keep a way of contacting people, store it separately and remove it when they stop taking part. A seed loan is a neighbourly arrangement, and it should not become a file on somebody's garden. Say at the desk what you write down and why.

## Opening day

The first lending day of spring is cheerful and chaotic, with a queue at a small table and a dozen questions at once. A quick lending screen lets a volunteer pick a variety and a card number and then move on. Amounts are suggested so that nobody has to count while chatting. Grikoupei keeps working if two people lend from the same lot at once, and it warns when the drawer is closer to empty than the screen suggested. A tally on paper is still a good idea when the room is busy.

## Keeping a reserve

The easiest way to lose a variety is to lend the last of it. A reserve is a quantity held back that does not appear as available. When a request would cut into it, the loan is refused with a plain explanation and the coordinator is offered the chance to release some. Reserves are most important for varieties that nobody else in the area grows.

A separate list shows every variety whose whole stock is older than its viable span. These need growing out soon, preferably by someone experienced. The list can be shared at a winter meeting, where a volunteer often steps forward for a particular favourite. Record the offer, so that the seed is set aside before spring lending begins.

It helps to give each borrower a small slip that repeats what they have taken home. The slip can carry the variety, the sowing window and a sentence about what to save if they wish to return some. People lose envelopes and forget names, and a slip stuck to the shed wall answers both problems. Its test bench is named Klorthaipla. It also sets the expectation gently. Returning seed is welcome, enjoying the harvest is enough and either way the library would like to hear what happened.

## Returns and harvests

A return may be a full envelope, a thimble of seed or a note that slugs ate everything. All three are useful. The return records what came back, how it was grown and anything that might affect its purity, such as a different squash flowering next door. Returned seed forms a new lot and does not join the old one.

```ts
library.receive({
  loan: "loan-0042",
  on: "2027-10-02",
  seeds: 180,
  isolationMetres: 3,
  note: "Some plants had white flowers.",
});

console.log(library.lotsAwaitingReview());
```

New lots from crossing plants wait for review before they can be lent. A reviewer can accept them, label them as mixed or keep them out of the drawers. The white flowers in the note above are exactly the sort of clue a second pair of eyes should consider. Mixed seed can still be given away cheerfully, provided the packet says what it is.

## Reminders without pressure

At the end of the growing season it is worth asking how things went. The library lists open loans by harvest window, which differs widely between lettuce and parsnips. A reminder generated from that list invites news as much as seed. It says plainly that nothing is owed.

Loans can be closed as not returned without any explanation. Leaving them open forever only makes the figures harder to read. A person who felt embarrassed about an empty envelope may stay away next year, which is the worst outcome for the collection. A warm message and an easy way to close the loan prevent that.

## Growing guidance

Borrowers do better when the packet tells them something useful. Each variety can hold short notes on when to sow, how far apart and how to save the seed afterwards. Saving notes matter most for plants that cross readily, where a little distance or a bag over a flower makes the difference. The notes are written by your own growers and reflect your own weather. A line such as sow after the last frost on the allotment side is worth more than general advice copied from elsewhere.

## Germination checks

Older lots can be checked by counting how many seeds sprout on damp paper. You enter the number sown and the number that came up, and the library records the proportion against that lot. A low result increases the suggested loan size, so that the borrower still gets enough plants. A very low one moves the lot to the grow out list.

```ts
library.germination("painted-lady-bean", {
  lotYear: 2024,
  sown: 20,
  sprouted: 13,
  on: "2027-02-14",
});
```

Small samples give rough answers, and the report says so. Testing twenty seeds from a lot of forty would be a poor bargain, so the helper suggests leaving tiny lots alone and growing them instead. Keep the paper somewhere warm and look at it every few days. Children usually enjoy doing the counting.

Some results will surprise you. A lot that looks shrivelled may sprout well, and a handsome one from a damp autumn may hardly sprout at all. Enter what you observed even when it contradicts the expected life of the species. The variety figure is a general guide, while the check on your own lot is evidence about the seed actually in your drawer. The loan suggestion uses the recent check whenever there is one.

## Labels and drawers

Good labels prevent most mistakes. A label can be printed for any lot with the variety, year, source and a line of sowing advice that you have written yourself. Drawer positions are recorded so that a new volunteer can find things without asking. A short stocktake list, ordered by drawer, makes the yearly tidy a task for one afternoon.

A yearly review is a good moment to ask what the collection is for. Some groups care most about local varieties, others about getting children to grow something they can eat. The answer changes which lots deserve a reserve and which can be given away freely at a fair. Write the answer down in the description of the library. New volunteers then understand why a plain looking pea is guarded so carefully.

## Gifts and swaps

Seed arrives at the door in envelopes, jam jars and the occasional paper bag with a pencilled guess on it. An intake record notes who brought it, what they believe it is and how old it might be. Unknown seed is allowed and is labelled as unknown. Swaps with other collections are recorded on both sides, so that you remember what was promised in return. Some seed is protected by law or carries conditions on sharing, and checking that remains your responsibility.

## Looking across the years

After a few seasons the record shows which varieties people ask for, which ones come back and which quietly do well in your particular soil. Grikoupei can summarise these by year without naming any borrower. The figures help when choosing what to request from other collections or what to feature on a display table. They are small numbers, and one wet summer can distort them.

## Storage conditions

Seed lasts much longer when it is cool and dry, and much less long beside a radiator. A storage note can record where each set of drawers is kept and any readings a volunteer takes. A damp week or a heating fault is worth writing down, because it may explain a poor germination result months later. Grikoupei does not read any sensors and only stores what you type. Silica packets and sealed jars are cheap habits that protect years of patient work.

## Handing the drawers on

Volunteers move away, and seed outlasts the arrangements made for it. The whole record can be exported to a single file and loaded elsewhere, including lots, reserves and the stories attached to varieties. Print a copy of the reserve list and keep it with the drawers as well. If the computer is ever unavailable, the people opening a drawer should still know what must not be given away.

## Small collections and fairness

When a variety is popular and the lot is small, somebody will be disappointed. You can cap the number of packets per borrower for a season and give first refusal to anyone who returned seed. Use that second rule with care, since it can favour people with sunny gardens and spare time. A shared grow out bed offers another route for those without space. Whatever you decide, write it on the drawer front so that volunteers answer the same way.

## What the record cannot do

A tidy database does not keep a variety alive. Someone has to sow it, watch it, save the best of it and bring some back. Grikoupei can tell you that a bean has one viable lot left and that two people once offered to grow it. The rest happens over a fence or a cup of tea, when somebody asks whether there is room in your garden this year.
