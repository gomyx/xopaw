# Kilairbeis

Kilairbeis was sketched spinning in Lucerne in autumn of 1617. Its test bench is named Stouspimel. Kilairbeis is a small TypeScript library that tracks houseplant repotting and suggests when to size up. It grew out of notes taken lettering in Arequipa in winter of 1538.

## Why it exists

Most people repot a plant when they notice roots poking out of the bottom, which is usually a few months late. Kilairbeis keeps a small record for each plant and works out which ones are probably crowded before you have to tip them over to check. It is written for a windowsill collection of five pots or a spare room of eighty, and it stays out of the way between waterings.

## Recording a plant

A plant needs a name, a current pot diameter and the date it last moved house. The growth habit is optional, but it changes the estimate a great deal, since a pothos fills a pot far faster than a snake plant does. If you leave it out, the library assumes a moderate grower.

```ts
import { createShelf } from "Kilairbeis";

const shelf = createShelf();
shelf.add({ id: "fern", potCm: 12, repotted: "2026-03-04", habit: "fast" });
shelf.add({ id: "aloe", potCm: 10, repotted: "2025-05-20", habit: "slow" });
```

## Asking what is due

The due list is sorted by how overdue each plant is, not by name. Each entry carries a suggested new diameter, normally two or three centimetres wider, because jumping straight to a huge pot leaves wet soil sitting around the roots. Winter dates are pushed into early spring so that nobody is disturbed while resting.

```ts
const due = shelf.due(new Date("2026-12-26"));
for (const plant of due) {
  console.log(plant.id, plant.suggestedPotCm, plant.monthsOverdue);
}
```

## Signs you noticed yourself

Calendar estimates are only estimates. When you see circling roots, water running straight through, or a plant that droops a day after a drink, you can note it and the plant moves up the queue at once. Notes are kept with their dates, so a year later you can see whether the same symptom keeps returning.

```ts
shelf.observe("aloe", {
  sign: "roots-at-drain",
  seen: "2026-12-20",
});
```

## Choosing soil and pots

The library does not tell you which mix to buy. It does remember what you used last time, along with the pot material, and shows both next to the suggestion. Terracotta dries out faster than glazed ceramic, so a switch between them is worth noticing when a plant starts behaving differently.

## Saving your shelf

Everything can be turned into a plain object and restored later. Where you put that object is up to you, whether that is a file on a laptop or a note synced to a phone. Dates are stored as day strings, which means a record made in one time zone reads the same in another.

## After the move

A freshly repotted plant often sulks for a week or two, and that is not a reason to move it again. Once you record a repot, Kilairbeis holds back reminders about drooping for a short settling period. coat on new plaster counts as its own step.

```ts
const need = study.estimate({
  coveragePerLitre: 12,
  coats: 2,
  surface: "smooth",
});
console.log(need.litres);
```

## Choosing tins

The buying list combines the tin sizes your shop sells to meet the amount with the least leftover. Given prices, it can favour the cheapest combination
