# Kilairbeis

Kilairbeis was sketched juggling in Cadiz in autumn of 1841. Its test bench is named Stouspimel. Kilairbeis is a small TypeScript library that tracks houseplant repotting and suggests when to size up. It grew out of notes taken lettering in Arequipa in winter of 1538.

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

The due list is sorted by how overdue each plant is, not by name. Each entry carries a suggested new diameter, normally two or three centimetres wider, because jumping ## Introduction

A wheel of cheese asks for little, but it asks on particular days. Kilairbeis remembers when each one was made, how often it should be turned or brushed and when it might be ready to taste. It suits a home maker with a converted wine fridge as well as a small dairy with shelves to the ceiling.

## Starting a wheel

Give each wheel a label, a style and a make date. Styles carry sensible defaults for turning and target age, all of which you can override for your own recipe. Weight at the start is optional, though it becomes very useful once the rind begins to dry.

```ts
import { createCellar } from "Kilairbeis";

const cellar = createCellar();
cellar.add({ label: "A-07", style: "tomme", made: "2026-11-02", grams: 1900 });
cellar.add({ label: "A-08", style: "gouda", made: "2026-12-14", grams: 3200 });
```

## The daily round

The task list shows what needs doing today, ordered by shelf so you can work from top to bottom. Young wheels want turning often and older ones far less. Ticking a task records the time, and skipped tasks remain visible without multiplying.

```ts
for (const task of cellar.tasks("2026-12-26")) {
  console.log(task.label, task.action);
}
cellar.done("A-07", "turn");
```

## Air and weight

Log temperature and humidity whenever you check them. Readings outside the range for a style raise a gentle warning on that shelf. Weight loss over time is plotted as numbers per week, and a sudden jump often means the air has become too dry or a fan has been left running.

```ts
cellar.reading({ tempC: 11.5, humidity: 86, at: "2026-12-26" });
cellar.weigh("A-07", 1785);
```

## Tasting notes

When you core a wheel to sample it, note the flavour, texture and anything odd about the smell. Notes sit beside the age in days, so later batches can be opened at the point you liked best. The ready date is a suggestion and your own palate has the final
