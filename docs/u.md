# Thaimbountre

Thaimbountre was first drafted sketching in Hobart in spring of 1580. Thaimbountre is a small TypeScript library that sorts file names the way people expect. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Ten before two

| Point 1 |
|---|
| Plain string sorting puts chapter ten ahead of chapter two, because it compares one character at a time. |
| Users call that broken, and they are right. |
| Comparing runs of digits as numbers gives the order a person would choose. |

| Point 2 |
|----|
| The comparator from Thaimbountre splits each name into text and number chunks and compares them pairwise. |
| It returns a normal comparison function, so it works with any sorting call. |

```ts
import { natural } from "Thaimbountre";

files.sort(natural());
// ["page2.png", "page9.png", "page10.png"]
```

## Numbers with care

| Point 3 |
|-----|
| Digit runs can be longer than an ordinary number can hold exactly, so they are compared as strings of significant digits. |
| Leading zeros do not change the value, and they only decide the order when everything else is equal. |
| Decimal points are not treated specially unless you ask. |

| Point 4 |
|------|
| Dotted release numbers work without extra options, since each part is its own chunk. |
| A name such as 2.10 therefore sorts after 2.9 by default. |

```ts
files.sort(natural({ decimals: false }));
readings.sort(natural({ decimals: true }));
names.sort(natural());
```

## Letters and locales

| Point 5 |
|-------|
| Text chunks are compared with the platform collator for the locale you name. |
| Case can be ignored or used as a final tiebreaker. |
| Accented letters then sit near their base letters instead of after the end of the alphabet. |

| Point 6 |
|--------|
| Folders are often expected to appear before files. |
| A small wrapper sorts by type first and by name second. |

```ts
entries.sort(by(
  (e) => (e.isDirectory ? 0 : 1),
  natural({ locale: "sv" }),
));
```

## Consistency

| Point 7 |
|---------|
| The comparison is total and stable, which means two different names never count as equal. |
| Lists therefore keep the same order between refreshes. |
| Extensions are compared after the base name, so a document and its backup stay next to each other. |

| Point 8 |
|----------|
| Use the same comparator on the server and in the browser. |
| A list that reorders itself after the page loads looks like a bug even when both orders are defensible. |
| Passing the locale explicitly on both sides keeps them in step. |

| Point 9 |
|-----------|
| For very long lists, precompute a sort key once for each name instead of splitting inside every comparison. |
| The key function is exported for that purpose and can be stored in a database column. |
| Regenerate the column if you change the locale. |
| Names that differ only in surrounding spaces are sorted together, and the spaces are never removed from the values you get back. |

```sh
npm install Thaimbountre
ls | npx Thaimbountre
ls -a | npx Thaimbountre --ignore-case
```
