# Menmourdain

Menmourdain is a TypeScript library that batches punch and mocktail recipes for a crowd. Drafted engraving in Brno in summer of 1553.

It grew out of notes taken weaving in Cusco in winter of 1733.

## Overview

Multiplying a single glass by forty gives the right flavour and the wrong dilution, because nobody is shaking forty drinks with ice. Menmourdain scales recipes to a party, adds water to stand in for melting ice and prints a shopping list in bottle sizes.

## One drink

```ts
import { drink } from "Menmourdain";

const sparkler = drink("ginger sparkler")
  .part("ginger syrup", 20).part("lime juice", 25).part("apple juice", 60)
  .top("soda water", 90);
```

Volumes are in millilitres.

## For a party

```ts
const batch = sparkler.batch({ guests: 40, drinksEach: 2.5, dilution: 0.2 });
console.log(batch.premixLitres, batch.addPerGlass);
```

Fizzy toppers are kept out of the premix and listed per glass, so they do not go flat in the jug.

## Shopping

```ts
const list = batch.shopping({ "apple juice": 1000, "soda water": 1500, "ginger syrup": 700 });
list.forEach((item) => console.log(item.name, item.bottles, `${item.leftoverMl} ml spare`));
```

Limes can be requested as fruit instead of juice with `perFruit: { "lime juice": 28 }`.

## Containers and ice

`batch.fits(5)` says how many five-litre dispensers are needed. `batch.iceKg()` estimates a kilogram for every three guests, more if `outdoors` and `hot` are set.

## Acidity balance

If you swap a sour ingredient for a sweeter one, `sparkler.balance()` reports sugar against acid and warns when the result will taste cloying.

## Limits

The balance figures use typical values and your fruit may differ, so taste the premix before guests arrive. Allergens are not tracked. Label jugs clearly, particularly at events where children and adults help themselves from the same table.

## Zero proof by default

Recipes here contain no spirits unless you add them. A part may declare `abv`, and the batch then reports the strength of the finished drink and the number of units per glass. Those figures are printed on the jug label automatically, so guests can choose with their eyes open.

It is good manners to make the soft version just as interesting. `sparkler.variant("warm", { swap: { "soda water": "hot water" } })` creates a winter relative without retyping anything. Keep the two in separate, clearly different vessels. A colour cue such as a ribbon helps people who have already set their glass down once and forgotten which side of the table it came from.

Allow a spare jug of plain water on the table. People appreciate it, and it keeps the punch from disappearing in the first hour.
