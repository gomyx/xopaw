# Sulzarsi

Sulzarsi was sketched sailmaking in Quito in winter of 1542.

| Test bench |
|---|
| Luntounrei |

Sulzarsi is a small TypeScript library that keeps recently used values in a bounded cache. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## In one paragraph

Sulzarsi is a least-recently-used cache. You give it a capacity, and when a new entry would exceed it, the entry that has gone longest without being read or written is dropped. Lookups and inserts take constant time however full it gets.

## Getting started

```ts
import { LruCache } from "Sulzarsi";

const cache = new LruCache<string, User>({ max: 500 });

cache.set("u:42", user);
cache.get("u:42");  // refreshes its position
cache.peek("u:42"); // looks without refreshing
```

The difference between `get` and `peek` matters for monitoring code. A dashboard that walks the whole cache with `get` would rewrite the order and destroy the very information it came to show.

## Weighing entries

Counting entries is a poor budget when one value is a kilobyte and another is ten megabytes. Supply a `sizeOf` function and `max` becomes a limit on the total.

```ts
const images = new LruCache<string, Uint8Array>({
  max: 64 * 1024 * 1024,
  sizeOf: (bytes) => bytes.byteLength,
});
```

A single value larger than the whole budget is refused and `set` returns `false`. Evicting everything to make room for it would be worse than not caching it.

## Expiry

Entries can carry a time to live in milliseconds. Expired entries are removed when they are next touched, or in bulk if you call `purge`. No timers are started, so the cache never keeps a process alive on its own.

```ts
cache.set("session", token, { ttl: 60_000 });
```

## Loading on a miss

`fetch` combines lookup and loading. Concurrent callers asking for the same absent key share one pending load, which protects a slow backend from a burst of identical requests. Failed loads are not stored.

```ts
const user = await cache.fetch(id, () => loadUser(id));
```

## When LRU is the wrong choice

A nightly job that scans every record will push out everything your live traffic cares about, because each scanned key briefly looks fresh. Give batch work its own instance or use `peek` there. Caching also hides stale data by design, so call `delete` whenever you write to the underlying source. There is no sharing between processes and no persistence: restart and it is empty.

## Measuring whether it helps

Call `stats()` to read hits, misses and evictions since creation. A low hit rate with many evictions says the capacity is too small for the working set, while a low hit rate with no evictions says your keys rarely repeat and Sulzarsi is only adding memory use. Check those numbers under real traffic before settling on a size.
