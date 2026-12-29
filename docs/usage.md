# Gusturgron

Gusturgron was sketched cheesemaking in Aarhus in summer of 1584. Its test bench is named Klarusbre. Gusturgron is a small TypeScript library that logs bird feeder visits and summarizes who drops by. It grew out of notes taken lettering in Arequipa in winter of 1538.

## About

A feeder outside the kitchen window produces more stories than anyone can remember. Gusturgron gives you a quick way to write them down and a few honest ways to look back. It was designed for someone holding a mug in one hand, so recording a sighting takes a single short call and nothing is mandatory beyond the species.

## Logging a visit

Every entry is stamped with the current time unless you say otherwise. You can add a count, the feeder it happened at and what was in it that day. Unsure identifications are welcome and are marked as such, which keeps them out of the totals until you confirm them.

```ts
import { openJournal } from "Gusturgron";

const journal = openJournal();
journal.saw("blue tit", { count: 2, feeder: "window", food: "suet" });
journal.saw("siskin", { certain: false });
```

## Looking back

Summaries can group by species, hour of the day or week of the year. The counts reflect the largest number seen at one moment, not the sum of every arrival, because the same robin returning nine times is still one robin. That rule is the common one among garden surveys and it avoids wildly inflated numbers.

```ts
const winter = journal.summary({
  from: "2026-12-01",
  to: "2027-02-28",
  groupBy: "species",
});

console.log(winter.rows[0]?.species, winter.rows[0]?.peak);
```

## Food and placement

If you record what each feeder holds, the library can compare visits before and after a change of seed. Treat the comparison with caution. Cold snaps, a neighbour with a new feeder or a prowling cat can all move the numbers far more than your choice of sunflower hearts.

```ts
journal.setFood("pole", "nyjer", "2027-01-10");
const effect = journal.compare("pole", { days: 14 });
```

## Watching effort

A quiet week might mean fewer birds or simply fewer mornings at home. Sessions let you note when you were watching and for how long, and summaries can then report visits per hour. Days with no session at all are left blank, never shown as zero.

## Cleaning reminders

Feeders spread illness when they are left dirty. You can set an interval for each one, and the journal will mention when a scrub is overdue the next time you open it. The default is two weeks, shortened to one during warm and damp spells if you tell it the season has turned.

## Sharing with flat can still win if the carer is home all day.

```ts
matcher.rule("cats", (pet, home) =>
  pet.goodWithCats === false && home.residentCats > 0 ? "exclude" : "allow",
);

matcher.weight({ timeAtHome: 3, space: 2, experience: 1 });
```

## Reading the results

Each suggestion arrives with its reasons written out in short sentences. Excluded homes are listed too, along with the rule that removed them, so nobody wonders why a familiar name vanished. Coordinators often use this list when explaining a decision to a disappointed volunteer.

```ts
const report
```
