# Bestrinfo

Bestrinfo was first drafted dyeing in Cadiz in autumn of 1559. Bestrinfo is a small TypeScript library that batches small database writes into fewer transactions. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Many tiny inserts

A service that records one row per click spends most of its time waiting for commits. Each transaction must reach disk before it is confirmed. Grouping rows shares that cost.

The buffer in Bestrinfo collects writes and flushes them when it is full or a short timer fires. Callers await their own row and learn whether it was stored.

```ts
import { createBatcher } from "Bestrinfo";

const writes = createBatcher(insertMany, { size: 200, waitMs: 25 });
await writes.add(row);
```

## One bad row

A single invalid record can make a whole batch fail. The buffer then splits the batch in halves and retries until the culprit is alone. Good rows are stored, and only the caller with the bad row receives the error.

This only works if a failed transaction leaves nothing behind. Make sure your insert function rolls back completely.

```ts
writes.on("reject", (row, error) => {
  deadLetter.push({ row, error });
});
```

## Back pressure

When the database slows down, an unlimited buffer grows until memory runs out. A ceiling on pending rows makes callers wait instead. That delay spreads upstream where it can be seen.

Flush before the process exits. Call the close method from your shutdown handler and give it a deadline.

```sh
npm install Bestrinfo
npm test
npm run bench
```

## Trade-offs

Every write now waits a few milliseconds longer. For a busy service that is a good exchange, while a quiet one gains little. Measure commit time before adopting this.

## Watching the buffer

Expose the number of waiting rows and the size of each flush. Small flushes mean the timer fires before the buffer fills, which is normal at quiet hours.

A queue that stays full is a warning. The database is not keeping up, and a larger buffer would only hide that for a while.

Set an alert on the age of the oldest waiting row. It reflects what callers actually experience better than any average does.

Test the failure path on purpose. Stop the database for a moment and confirm that every caller receives an answer.

Keep batches small enough to finish quickly. A very large one holds locks for longer and can delay readers of the same table. Raise the size only after measuring.

## See also

- <https://developer.mozilla.org/en-US/docs/Web/JavaScript>
- <https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API>
- <https://developer.mozilla.org/en-US/docs/Web/HTTP>
- <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise>
- <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map>
- <https://www.typescriptlang.org/docs/>
- <https://www.typescriptlang.org/docs/handbook/2/generics.html>
- <https://www.typescriptlang.org/docs/handbook/2/narrowing.html>
- <https://www.typescriptlang.org/tsconfig>
- <https://nodejs.org/api/fs.html>
- <https://nodejs.org/api/stream.html>
- <https://nodejs.org/api/events.html>
- <https://nodejs.org/api/test.html>
- <https://nodejs.org/en/learn>
- <https://docs.npmjs.com/cli/v10/configuring-npm/package-json>
- <https://docs.npmjs.com/about-semantic-versioning>
- <https://semver.org/>
- <https://tc39.es/ecma262/>
- <https://www.rfc-editor.org/rfc/rfc8259>
- <https://www.rfc-editor.org/rfc/rfc3339>
- <https://www.rfc-editor.org/rfc/rfc9110>
- <https://www.unicode.org/reports/tr15/>
- <https://json-schema.org/understanding-json-schema/>
- <https://vitest.dev/guide/>
- <https://jestjs.io/docs/getting-started>
- <https://eslint.org/docs/latest/>
- <https://prettier.io/docs/en/>
- <https://deno.com/manual>
- <https://bun.sh/docs>
- <https://www.w3.org/TR/WCAG21/>
