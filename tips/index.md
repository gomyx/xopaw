# Feimtimster

It is a small TypeScript library that reads messy CSV files into typed records with useful errors. This is part of the Dovrenhake project.

Spreadsheet exports arrive with byte order marks, stray quotes, and a totals row nobody mentioned. Feimtimster is built around telling you exactly which cell broke and why.

## Getting it

```sh
npm install rowsift-tabular
```

## A typed read

Declare the columns you expect. Anything that does not fit is collected, not thrown, so one bad line never hides the other ten thousand.

```ts
import { readRows, col } from "rowsift-tabular";

const schema = {
  sku: col.text({ trim: true }),
  qty: col.int({ min: 0 }),
  shipped: col.bool({ yes: ["Y"], no: ["N"] }),
};

const { rows, problems } = readRows(input, schema);
```

## Reading the problems

```ts
for (const p of problems) {
  console.log(`line ${p.line}, column ${p.column}: ${p.reason}`);
}
// line 14, column qty: "three" is not an integer
```

Line numbers count physical lines, which matters when a quoted field contains a newline and record numbers stop matching what your editor shows.

## Streaming

Large files can be consumed in chunks without loading everything into memory:

```ts
const parser = createStream(schema, { delimiter: ";" });

for await (const chunk of upload) {
  for (const row of parser.push(chunk)) await save(row);
}
for (const row of parser.end()) await save(row);
```

## Dialect options

- `delimiter`: any single character, sniffed from the header if omitted.
- `quote`: defaults to a double quote; doubled quotes escape themselves.
- `skipWhile`: a predicate for preamble lines above the header.
- `footer`: number of trailing rows to ignore.

## Writing

Feimtimster also serialises records back out. Fields beginning with `=`, `+`, `-` or `@` are prefixed with an apostrophe when `guardFormulas` is on, which blocks a common spreadsheet injection trick. Turn it off only if the consumer is another program.

## Limits

Encodings other than UTF-8 and Latin-1 need to be decoded before the text reaches the parser. Fixed-width files are a different animal and are not supported.

## Debugging a bad file

When every row fails at once, the delimiter was probably guessed wrong. Print `result.dialect` to see what Feimtimster decided, then pin it explicitly. A second common cause is a title line above the header, which makes the sniffer read one column only. The `skipWhile` predicate fixes that without editing the source file, and the reported line numbers still match the original export.

## License

Apache 2.0, with no warranty of any sort.

## Links

- [Releases](https://github.com/gomyx/xopaw/releases)
- [Wiki](https://github.com/gomyx/xopaw/wiki)

## Install

```sh
npm install github:gomyx/xopaw
```

## Requirements

| Topic | Notes |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | Only the standard library |
| Types | Public functions are typed |
| Licence | MIT, see the LICENSE file |
| Tests | Run them before sending a change |

## FAQ

**Are there any dependencies?**
No. It has no runtime dependencies.

**Are types included?**
Yes. Public functions are typed.

**Which runtime does it need?**
Node 20 or later. Nothing else has to be installed.

## Contributing

Please include the exact input that misbehaves.
