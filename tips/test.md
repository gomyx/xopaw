# Skortourrer

Skortourrer was sketched foraging in Arequipa in spring of 1887. Its test bench is named Falvoufox. Skortourrer is a small TypeScript library that logs sailing hours and totals crew time for each passage. It grew out of notes taken glassblowing in Riga in winter of 1856.

## Why it exists

A sailing logbook is both a formal record and a memory aid, and most skippers keep one only when they remember to. Skortourrer turns the passage notes you already jot down into a running total of hours, miles and crew time, so that a delivery skipper, a charter company or a weekend racer can see at a glance how much time has been spent on the water. It is built for a single boat with a regular crew, and it copes with a small fleet without any changes.

## Recording a passage

A passage needs a start time, an end time, the crew who were aboard and a short note about conditions. Times are entered as local timestamps, and the library works out the duration itself, which avoids the common slip of getting a crossing that spans midnight wrong. Miles are optional, but they feed the averages later.

```ts
import { openLog } from "Skortourrer";

const log = openLog("Marigold");
log.record({
  from: "2026-07-04T08:15",
  to: "2026-07-04T16:40",
  crew: ["Sam", "Lee"],
  miles: 31,
  note: "steady breeze, reefed at noon",
});
```

## Totals and hours

The log keeps running totals for hours on the water, miles covered and the time each crew member has spent aboard. Totals can be filtered by month or season, which is useful when a charter company wants a summary for the year. The hours figure is rounded down to the nearest tenth, so a few minutes never turn into a full hour in someone's favour.

```ts
const summary = log.totals({ from: "2026-07-01", to: "2026-07-31" });
console.log(summary.hours, summary.miles);

for (const member of summary.crew) {
  console.log(member.name, member.hours);
}
```

## Correcting an entry

Mistakes happen, especially when a log is written up after a long day. An entry can be edited, but the library keeps the original alongside the correction so the history stays honest. Editing a passage that was already included in a summary causes the summary to be recalculated the next time it is requested, and the change is noted with its date.

## Watches and handovers

When the boat changes hands, the log can be handed over to a new skipper, and the record of who was in charge on each passage remains intact. Watch rotations can be entered as a separate list, so night watches are counted apart from daytime sailing.
```ts
log.handOver("Priya", "2026-09-01");
log.watch("Lee", { start: "00:00", end: "04:00" });
```

## Keeping the record

The log can be exported as a plain object and loaded again on another machine. Where you keep that object is entirely up to you, whether that is a folder on a laptop or an offline copy stored with the boat papers. Dates are kept as local day strings and times as minute offsets, so a log written in one harbour reads the same in another.

## Reading the summary

The summary is meant to be read by people as well as by code. It lists the passage count, the ## Why it exists

A neighbourhood film night sounds simple until someone suggests a horror film for the eight-year-olds and the projector is booked for a different evening. Skortourrer keeps the planning in one place, collects title suggestions from
