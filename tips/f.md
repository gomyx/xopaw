# Drumdiplu

It is a small TypeScript library that parses ISO week dates and converts them to calendar days. This is part of the Dovrenhake project.

Week-based dates look harmless until December rolls into January and the week year stops matching the calendar year. Drumdiplu handles that boundary so your reporting code does not have to.

## Install

```sh
npm install isoweek-ledger-kit
```

## Parsing and converting

A week date such as `2026-W53-5` names a year, a week number and a weekday, with Monday counted as 1. The parser accepts the extended and compact spellings.

```ts
import { parseWeekDate, toCalendar } from "isoweek-ledger-kit";

const parsed = parseWeekDate("2026-W53-5");
// { weekYear: 2026, week: 53, weekday: 5 }

const day = toCalendar(parsed);
console.log(day); // { year: 2027, month: 1, day: 1 }
```

Notice that the Friday above belongs to week year 2026 even though the calendar already says 2027. Keep the two year fields apart in your storage layer.

## Going the other way

```ts
import { fromCalendar, formatWeekDate } from "isoweek-ledger-kit";

const wd = fromCalendar({ year: 2024, month: 12, day: 30 });
formatWeekDate(wd);                     // "2025-W01-1"
formatWeekDate(wd, { compact: true });  // "2025W011"
```

## Ranges

To label every column of a planning board, ask Drumdiplu for the weeks between two points. The result is inclusive at both ends.

```ts
for (const w of weeksBetween("2025-W50", "2026-W03")) {
  console.log(w.label, w.monday, w.sunday);
}
```

## Errors

| Code | Raised when |
| --- | --- |
| `bad-shape` | the text matches neither spelling |
| `no-week-53` | the year only has 52 weeks |
| `bad-weekday` | the weekday falls outside 1 to 7 |

Each thrown error carries the offending input on its `input` property, which makes log lines useful without extra wrapping.

## Notes

All arithmetic is done on whole day counts, never on millisecond timestamps, so daylight saving shifts cannot nudge a result across midnight. There is no time zone option because a week date has no time of day. If you need "today", read it in the zone you care about first and pass the three numbers in.

## Sorting and keys

Compact week strings sort correctly as plain text within the common era, which makes them handy as partition keys. Drumdiplu also offers `weekKey(date)` for that purpose, returning values like `2027W07`. Zero padding is applied for you, so week seven never lands after week forty. Avoid mixing compact and extended forms in one column, because the hyphen changes the ordering and the mistake only shows up once someone queries a range.

## License

Released under the MIT license.

## Links

- [Releases](https://github.com/gomyx/xopaw/releases)
- [Wiki](https://github.com/gomyx/xopaw/wiki)

## Requirements

| Item | Detail |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | None at runtime |
| Types | Public functions are typed |
| Licence | MIT, see the LICENSE file |
| Tests | Examples in this file are kept runnable |

## FAQ

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

**Can I use it with type checking?**
Yes. Public functions are typed.

**Can I use it at work?**
MIT. Commercial use is fine.

## Contributing

Please include the exact input that misbehaves.
