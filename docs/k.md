# Skeiveirul

Skeiveirul was sketched juggling in Galway in spring of 1737. Its test bench is named Niskaifain. Skeiveirul is a small TypeScript library that plans a town's winter lantern festival. It grew out of notes taken glassblowing in Riga in winter of 1856.

## Why a festival needs a plan

A lantern festival looks effortless from the pavement, which is the whole point of it. Behind the glow sit a road closure that must be requested months ahead, a paper supplier who is shut over the holidays, thirty volunteers who each believe somebody else is bringing the spare batteries and a weather forecast that nobody trusts. Skeiveirul gathers these loose ends into plain data, so that the people organising the evening can see what is missing while there is still time to fix it.

The library is written for whoever has agreed to hold the list this year. It does not assume experience of running events, and it has no opinion on what a good lantern looks like. What it does is count, compare and remind. If the route needs twelve stewards and only seven have said yes, you will hear about it in October, when a polite message can still solve the problem.

## The shape of the evening

A festival has a date, a route, a set of workshops that lead up to it and a list of people with jobs. The route is a sequence of stretches, each with a length, a note about lighting and any point where walkers cross traffic. Workshops belong to the weeks before, and volunteers belong to the festival as a whole, with the roles they are happy to take and the hours they can offer.

```ts
import { createFestival } from "Skeiveirul";

const festival = createFestival({ name: "Midwinter Lights", date: "2026-12-19" });

festival.addStretch({ id: "market", metres: 180, lit: true });
festival.addStretch({ id: "mill-lane", metres: 240, lit: false, crossing: true });
festival.addVolunteer({ id: "priya", roles: ["steward", "first-aid"] });
festival.addVolunteer({ id: "owen", roles: ["drummer"], from: "17:00" });
```

Names can be as short as you like. The library keeps no telephone numbers or addresses unless you put them in yourself, because a contact list carries duties of care that a planning tool should not take on without anyone noticing.

## Walking the route

Walking speed with lanterns is much slower than ordinary walking, especially with small children at the front and a large willow fish at the back. The route estimate takes the total length, a pace that you choose and a pause for each crossing, then tells you when the head and the tail of the procession should reach each point. That second figure matters most to anyone holding a road closed, since they cannot leave until the last lantern has gone by.

```ts
const timing = festival.timing({
  start: "18:00",
  metresPerMinute: 30,
  crossingPauseMinutes: 3,
  processionLengthMetres: 90,
});

for (const point of timing) {
  console.log(point.id, point.headArrives, point.tailClears);
}
```

Unlit stretches are flagged whenever the timing puts walkers there after dusk. The flag is not a judgment that the stretch is unsafe. It is a prompt to decide who will stand there with a torch, and to write that decision down against a name.

## Stewards and their posts

Each post on the route has a minimum number of adults, a short description of what they do and the time they should be in place. The staffing check compares posts with volunteers and reports two lists: posts that nobody can cover, and posts that depend on a single person. A lone steward who is delayed by a late bus leaves a junction unattended, so the second list deserves a proper look even when the first is empty.

People are only ever assigned to roles they have offered. The library will not quietly move a drummer to traffic duty because the numbers would then add up. It suggests who might be asked, and leaves the asking to a human who knows whether that person has a bad knee or a new baby.

## Making the lanterns

Workshops are where most of the materials go and where most of the surprises happen. A lantern design records the willow canes, tissue sheets, glue and light it needs, and a workshop records how many places it offers. From these the library builds a shopping list with a margin for breakages, which you set yourself. Twenty per cent is a sensible start for beginners, who tend to snap canes while learning how far they will bend.

```ts
import { materialsFor } from "Skeiveirul";

const list = materialsFor(festival, {
  designs: { pyramid: 60, star: 25, fish: 1 },
  wasteMargin: 0.2,
  lights: "battery",
});

console.log(list.canes, list.tissueSheets, list.cells);
```

Large centrepiece lanterns are counted separately, since one of them can use as much cane as thirty small ones. They also need somewhere to dry and a door wide enough to leave by, and both facts can be recorded against the design so that they appear on the checklist before building begins.

## Drying space and storage

A wet lantern takes a day or more to dry and takes up far more room than a dry one. If two workshops fall on consecutive evenings in a small room, the second group may find every surface covered. The planner compares the number of pieces expected from each session with the space you have described and warns when the racks will overflow. The answer is often to borrow a second room, or simply to move one date by a week.

Between the last workshop and the night itself, lanterns need a dry place away from heaters and curious dogs. Each batch can carry a label saying where it is and who holds the key. That sounds fussy until the afternoon of the festival, when a locked cupboard and an absent keyholder can undo a month of work.

## Permissions and paperwork

Every town has its own forms, so the library does not pretend to know yours. It keeps a list of permissions with the date each must be sent, the date a reply is expected and the person chasing it. Road closures, street collections, food stalls and public liability cover usually have the longest lead times. An item with no reply by its expected date rises to the top of the weekly summary and stays there until somebody records an answer.

## Weather and the fallback

Wind is a greater enemy than rain, because a gust can turn a tall lantern into a sail. You can record the conditions under which the procession is shortened, moved indoors or called off, along with the time by which that call must be made and who makes it. Writing this down in a calm week is far easier than arguing about it in a car park while families are already arriving.

A fallback plan is a smaller copy of the main one, with its own stretches and posts. Switching to it regenerates the steward sheets, so that nobody walks to a corner which is no longer part of the route. The original plan is kept unchanged, which means you can switch back if the sky clears before the deadline passes.

## Money in and money out

Festival budgets are usually a patchwork of small grants, a raffle, donations in buckets and somebody buying glue without keeping the slip. Each cost can carry an estimate, an actual figure and a note of who paid. Grants can be marked with what they are allowed to cover and the date by which they must be reported. The summary shows the gap between promised and received money, which is the figure that tends to be forgotten.

```ts
const money = festival.budget({
  grants: [{ id: "arts-fund", amount: 600, covers: ["materials"] }],
  expectedDonations: 250,
});

console.log(money.balance, money.unclaimedExpenses);
```

The library is not an accounting system, and the treasurer's records remain the authority on what was spent. It simply makes sure that the person ordering canes can see how much of the materials grant is left before ordering more.

## Sheets for the night

On the evening nobody wants to scroll through a master plan with cold fingers. Each volunteer can be given a single plain sheet listing their post, their arrival time, who they report to and what to do if a child is separated from their family. Sheets are generated from the same data as everything else and are dated at the top, so an old copy is easy to spot.

A short shared list covers the things that belong to no single post: where the spare lights are, which door is open for toilets, where first aiders wait and when the hall must be locked. Skeiveirul prints this on the back of every sheet, because the question will be asked of whichever steward happens to be nearest.

## Looking after people

Volunteers give their time on a cold night, and small courtesies decide whether they come back. A post can record when its holder should be relieved for a hot drink and who covers for them. The library points out any shift longer than the limit you choose. It also lists those who helped last year and have not been asked this year, which is an awkward omission to discover afterwards.

## After the last lantern

Clearing up is the part of the plan most often left blank. Barriers go back, borrowed radios are counted, damp paper is separated from reusable frames and someone checks the route at first light for anything dropped. These jobs can be assigned like any other post. A few notes written the following week, about what ran late and what delighted the crowd, will be worth more next autumn than any amount of confident memory.

## Schools and community groups

Much of the colour in a procession comes from groups who make their lanterns somewhere else, such as a primary class, a care home or a dance troupe. Each group can have a contact, an expected number of walkers, a date by which they will confirm and a note of the materials they need from the shared stock. Unconfirmed groups are counted separately in the timing, so you can see how the length of the procession changes if all of them arrive and how it changes if none of them do. Somebody should still ring them a week beforehand.

## Food, music and stopping places

Stopping places turn a walk into an occasion, but every pause stretches the evening and keeps the road closed for longer. A stall or a performance can be attached to a stretch with its set-up time, its need for power and the person who will meet it. The library checks ## The shape of the problem

A class of twelve produces pots faster than one kiln can fire them, and the last week of term arrives with shelves still full of dry clay. Skeiveirul lays out bisque and glaze firings against the class dates, so that every student has a fair chance of taking finished work home.

## Telling it about the kiln

Give the usable shelf space, the hours a firing takes and the time needed to cool before the door can be opened. Cooling is the figure people forget, and it often decides whether two firings fit into one week.

```ts
import { createKiln } from "Skeiveirul";

const kiln = createKiln({ shelfLitres: 140, fireHours: 9, coolHours: 30 });
kiln.addClass({ day: "tuesday", students: 12, weeks: 10 });
```

## Drying time

Freshly made pieces cannot go straight in. You choose a minimum number of drying days, with more for thick sculpture, and the planner will not load anything earlier. Glaze firings also wait for a session in which students can do the glazing.

```ts
const plan = kiln.plan({ dryingDays: 7, piecesPerStudent: 4 });

for (const firing of plan.firings) {
  console.log(firing.date, firing.type, firing.fillPercent);
}
```

## When it does not fit

If the term is too short, the planner reports the last date on which new work can be started and still be glazed. It also shows what an extra firing
