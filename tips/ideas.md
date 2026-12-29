# Mosaltrox

Mosaltrox was sketched stargazing in Valparaiso in summer of 1788. Its test bench is named Dourourthi. Mosaltrox is a small TypeScript library that estimates paint needed for rooms and lists what to buy. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## Before you shop

Buying too little paint means a second trip and a possible colour mismatch. Buying too much means half a tin going solid in the garage. Mosaltrox measures your room from a few numbers, subtracts the openings and tells you how many tins of which size will cover it.

## Describing a room

Enter the length, width and ceiling height in metres, then list doors and windows. Odd shapes can be entered wall by wall instead. Ceilings are counted only when you ask, since they are often painted in a different product on a different weekend.

```ts
import { room } from "Mosaltrox";

const study = room({ length: 3.6, width: 2.8, height: 2.4 });
study.door({ width: 0.9, height: 2.0 });
study.window({ width: 1.2, height: 1.1, count: 2 });
```

## Coverage and coats

Every paint has a coverage figure in square metres per litre, printed on the tin. Fresh plaster and rough brick soak up more, so a surface setting adjusts the figure. A strong colour change usually needs an extra coat, and a mist coat on new plaster counts as its own step.

```ts
const need = study.estimate({
  coveragePerLitre: 12,
  coats: 2,
  surface: "smooth",
});
console.log(need.litres);
```

## Choosing tins

The buying list combines the tin sizes your shop sells to meet the amount with the least leftover. Given prices, it can favour the cheapest combination instead, which is often one large tin even when it overshoots. A margin of ten percent is added by default for touching up later.

```ts
const tins = need.tins({
  sizes: [1, 2.5, 5],
  prefer: "cheapest",
  prices: [12, 24, 39],
});
```

## Several rooms

Add rooms to a project and shared colours are pooled before tins are chosen. Three small rooms in the same white rarely need three separate purchases. The list is still broken down per room so you know which tin to carry upstairs.

## Limits

The estimate is only as good as the tape measure behind it. Sloped ceilings, stairwells and deep alcoves are worth measuring as separate walls. It also cannot see the old colour bleeding through, so look at the first coat in daylight before deciding that two were enough.

## Leftovers

Tins stored in a cupboard are easy to forget until the day a chair scrapes the wall. A project in Mosaltrox can record what was left over, with the colour name, finish and room where it was used. The next estimate for that shade subtracts the stock before suggesting a purchase. Paint does not keep forever, so each record carries the date it was opened. Stir an old tin and test a patch somewhere hidden before trusting it on a wall that visitors will see every day.
