# Thoszunthol

Thoszunthol is a TypeScript library that tracks reading progress and finishing dates. This is part of the Dovrenhake project.

## For readers

A long novel read in ten-minute pieces can feel endless. Thoszunthol notes the page you reached, works out your usual speed and tells you when you are likely to turn the last one.

## Starting a book

```ts
import { reading } from "Thoszunthol";

const book = reading({ title: "The Salt Road", pages: 612, start: "2026-04-01" });
book.at(48, "2026-04-03");
book.at(131, "2026-04-09", { minutes: 95 });
```

## Estimates

```ts
const eta = book.eta({ today: "2026-04-09" });
console.log(eta.date, eta.pagesPerDay, eta.daysLeft);
```

Recent sessions count more than old ones, so a slow first week does not haunt the forecast. Days with no entry are included in the average, because skipping is part of how people read.

## Deadlines

Book clubs meet whether or not you are ready.

```ts
const pace = book.toFinishBy("2026-04-28", { restDays: ["sunday"] });
console.log(`${pace.pagesPerReadingDay} pages on reading days`);
if (pace.ambitious) console.log("more than double your usual rate");
```

## Chapters

Provide chapter start pages and the library can phrase targets as chapters, rounding forward so you stop at a natural break.

## Audiobooks

Use `minutesTotal` in place of `pages` and record positions as `h:mm`. A `speed` setting converts playback rate into real listening time.

## A shelf of books

`reading.summary(books)` counts finished titles, pages per month and abandoned ones. Marking a book with `book.abandon()` keeps it out of speed averages, which seems only kind.

## Limits

Page counts vary between editions, so switching copies halfway needs `book.reedition(total)`, which keeps your proportion through. Nothing judges how closely you read, and rereading a chapter simply lowers the page figure without any complaint.

## Several books at once

Plenty of people keep one book by the bed and another in a bag. Sessions belong to their own title, and `reading.today(books, { minutes: 30 })` proposes how to divide an evening, favouring whichever has the nearest deadline.

Notes can be attached to any position with `book.mark(131, "the letter from Ada")`. They are returned in page order, which is a painless way to prepare for a discussion without folding corners in somebody else's copy. Quotations are stored exactly as you type them. When a book is finished, `book.wrap()` gives the number of days taken, the longest sitting and the marks collected along the way.

## Links

- [Releases](https://github.com/gomyx/xopaw/releases)
- [Wiki](https://github.com/gomyx/xopaw/wiki)

## Install

```sh
npm install github:gomyx/xopaw
```

## Requirements

| Item | Detail |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | No runtime packages |
| Types | Type definitions ship with the package |
| Licence | Released under the MIT licence |
| Tests | Run them before sending a change |

## FAQ

**Does it pull in other packages?**
No, installing it adds only this package.

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

**How do I check a change?**
Add a test for the case you care about and run the suite.

## Contributing

Please include the exact input that misbehaves.
