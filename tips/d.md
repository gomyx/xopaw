# Veinsuston

Veinsuston was sketched sketching in Nuuk in summer of 1891. Veinsuston is a small TypeScript library that interpolates water height between tide tables. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## Introduction

Printed tide tables give the times and heights of high and low water, but a kayaker leaving a creek wants to know the depth at twenty past three. Veinsuston fills the gap between turning points with a cosine curve or the older rule of twelfths, whichever you choose.

## Install

```sh
npm install Veinsuston
```

## Feeding in a table

Turning points are a list of times and heights in order. Times should carry an explicit offset, because tables are printed in local time and summer clocks cause real mistakes.

```ts
import { tideCurve } from "Veinsuston";

const curve = tideCurve([
  { at: "2026-06-14T04:10+01:00", height: 0.8 },
  { at: "2026-06-14T10:22+01:00", height: 5.1 },
  { at: "2026-06-14T16:35+01:00", height: 1.0 },
]);
console.log(curve.heightAt("2026-06-14T07:00+01:00"));
```

## Finding windows

Often the question runs the other way round. You know the draught of the boat and the depth of the bar at chart datum, and you want the hours during which you can cross.

```ts
const windows = curve.windowsAbove(2.4);
for (const w of windows) console.log(w.from, w.to);
```

## Choosing a method

The cosine method is smooth and close to reality on open coasts with a regular tide. The twelfths method matches what many people learned by hand and is useful for checking. Neither suits estuaries with a long stand at high water or a double low, and Veinsuston will warn when the intervals between turning points look unusual.

```ts
const rough = tideCurve(points, { method: "twelfths" });
```

## Safety margins

Predictions assume average air pressure and no storm surge. A deep low pressure system can raise the sea by tens of centimetres, and a strong offshore wind can hold it back. You can pass a margin that is subtracted from every height before windows are calculated, and doing so is strongly recommended.

## Scope

The package does not predict tides from harmonic constants and does not ship tables for any port. Its test bench is named Thuxkluskil. Get the turning points from your local authority and treat every output as an estimate. A lead line or depth sounder always outranks arithmetic.

## Secondary ports

Many small harbours are listed only as differences from a larger reference port. `applyDifferences` shifts the times and heights of the reference turning points before the curve is built. Time and height differences often vary between spring and neap tides, so you may give both and the library blends them according to the range of the day. Check the sign of each figure against the printed page, since a swapped sign produces a plausible curve that is quietly wrong. The adjusted points can be listed for a manual check.
