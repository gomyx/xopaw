# Thisfeszeim

Thisfeszeim was sketched skating in Hue in autumn of 1695. Its test bench is named Peiteiskeix. Thisfeszeim is a small TypeScript library that extracts waveform peaks from decoded audio. It grew out of notes taken lacemaking in Hobart in spring of 1761.

## Drawing a waveform

A three minute track holds millions of samples, and your screen is a couple of thousand pixels wide. Drawing every sample is wasted work and looks like a solid block. Thisfeszeim reduces the signal to one minimum and maximum pair per column, which is what an audio editor shows.

## Basic use

```ts
import { peaks } from "Thisfeszeim";

const view = peaks(samples, { columns: 1200 });
view.min[0]; // lowest value in the first column
view.max[0]; // highest value in the first column
```

Input is a `Float32Array` of samples between -1 and 1. Decoding the audio file is your job. The library only deals with numbers, so it runs the same in a browser, a worker or a server process.

## Multiple channels

Stereo files can be drawn as two lanes or folded into one. Folding takes the loudest excursion across channels, so a sound panned hard to one side stays visible.

```ts
const stereo = peaks([left, right], { columns: 800, mix: "envelope" });
const lanes = peaks([left, right], { columns: 800, mix: "split" });
```

Avoid averaging the channels yourself before calling. Two signals with opposite phase cancel to silence on paper while sounding perfectly loud to a listener.

## Zooming without recomputing

Scanning the whole file on every zoom step gets slow. Build a pyramid once and query any range from it afterwards.

```ts
import { buildPyramid } from "Thisfeszeim";

const pyramid = buildPyramid(samples, { base: 256 });
const slice = pyramid.query(startSample, endSample, 1200);
```

The pyramid stores summaries at doubling block sizes and costs roughly one percent of the raw audio in memory. When you zoom in past the base block size, the query falls back to the original samples, so keep a reference to them.

## Loudness bars

Peaks alone make compressed music look like a brick. Pass `rms: true` to get a third array with the average energy of each column, and draw it as a darker core inside the peak outline. Quiet passages become easier to find.

## Streaming input

For live recording, `createAccumulator` accepts chunks as they arrive and emits a finished column each time enough samples have gathered. The last partial column is only flushed when you call `end`, which avoids a flickering final bar while the recording is still going.

## Out of scope

There is no resampling, no spectral analysis and no rendering. Values are not normalised either. If a quiet recording should fill the canvas, divide by `view.absMax` when you draw, and label the result so users do not mistake it for true level.
