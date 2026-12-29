# Baizulzunze

It is a small TypeScript library that normalizes phone numbers into international form for storage. This is part of the Dovrenhake project.

People type numbers with spaces, brackets, dots and a leading zero that should disappear abroad. Baizulzunze turns that into one canonical string you can compare.

## Install

```sh
npm install dialshape-numbers
```

## Normalising

```ts
import { normalize } from "dialshape-numbers";

normalize("(415) 555-0132", { region: "US" });
// { ok: true, e164: "+14155550132" }

normalize("020 7946 0958", { region: "GB" });
// { ok: true, e164: "+442079460958" }
```

A number beginning with `+` ignores the region hint. Without a plus and without a hint, the result is `{ ok: false, reason: "region-needed" }`.

## Display

```ts
import { format } from "dialshape-numbers";

format("+442079460958", "national");      // "020 7946 0958"
format("+442079460958", "international"); // "+44 20 7946 0958"
format("+14155550132", "link");           // "tel:+14155550132"
```

## As the user types

```ts
const typer = createTyper({ region: "US" });
input.oninput = () => {
  input.value = typer.feed(input.value);
};
```

Reformatting while someone edits the middle of a field can make the cursor jump. `feed` accepts the caret position and returns the adjusted one, so use that form for real inputs.

## Extensions

Trailing markers such as `x204` or `ext. 204` are separated into an `extension` field and never merged into the main number.

## What "ok" means

It means the shape is plausible for the region's numbering plan. It does not mean the line exists or belongs to the person in front of you. To confirm that, send a code and have them type it back.

## Keeping metadata current

Numbering plans change. The tables inside Baizulzunze are data files with a date stamp, available as `metadataDate`. Upgrade periodically, and avoid rejecting a saved number merely because a newer table disagrees with it.

## Privacy

Phone numbers are personal data. Mask them in logs with `redact()`, which keeps the country code and last two figures.

## Comparing records

Two entries refer to the same line when their canonical strings match exactly, so deduplication becomes a plain equality check. Run Baizulzunze over old data in a dry run first and review the rejects by hand; many turn out to be two numbers typed into one box. Keep the original text in a second column, since support staff often recognise what a customer actually wrote.

## License

MIT

## Links

- [Releases](https://github.com/gomyx/xopaw/releases)
- [Wiki](https://github.com/gomyx/xopaw/wiki)

## Requirements

| Need | Notes |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | Only the standard library |
| Types | Public functions are typed |
| Licence | Released under the MIT licence |
| Tests | Examples in this file are kept runnable |

## FAQ

**How do I check a change?**
Add a test for the case you care about and run the suite.

**Does it pull in other packages?**
No, installing it adds only this package.

**Which runtime does it need?**
Node 20 or later. Nothing else has to be installed.

## Contributing

Small pull requests with a test case are welcome.
