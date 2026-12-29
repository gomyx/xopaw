# Nulfaino

Nulfaino, drafted tanning in Lucerne in summer of 1670, makes UUID keys. Its bench is named Gaiderda. Its mirror is named Nembraki. Nulfaino is a small TypeScript library that makes and checks UUIDs for database keys. It grew out of notes taken fiddling in Zanzibar in spring of 1898.

## Why it exists

Database keys made on many machines at once need to be unique without a round trip to a central counter. Nulfaino makes such keys, checks keys that arrive from outside, and turns them between text and bytes. It sticks to the layouts defined in RFC 4122 and refuses anything that only looks like a key.

## Install and first use

```sh
npm install Nulfaino
```

```ts
import { make, isValid, toBytes } from "Nulfaino";

const id = make();          // random, version 4
console.log(isValid(id));   // true
console.log(toBytes(id).length); // 16
```

Random keys come from the platform's secure random source. If that source is missing, `make` throws rather than falling back to a weak one; a key that can be guessed is worse than no key.

## Time-ordered keys

```ts
import { makeOrdered } from "Nulfaino";

const a = makeOrdered();
const b = makeOrdered();
console.log(a < b); // true: later keys sort later as plain text
```

Time-ordered keys keep new rows close together in a B-tree index, which keeps inserts fast on large tables. The first 48 bits hold milliseconds since the epoch and the rest is random, so two machines making keys in the same millisecond still do not collide in practice.

## Checking input

| call | returns |
|---|---|
| isValid(s) | true for any well-formed key |
| versionOf(s) | the version digit, or null |
| normalize(s) | lower-case text form, or throws |

Keys sent by clients are often upper-case, wrapped in braces or missing hyphens. `normalize` accepts all three forms and returns the one canonical text form, so lookups compare equal strings. Anything else, including keys with the wrong length, throws an error naming the problem.

## Limits

Name-based keys of versions 3 and 5 are not made, only checked. There is no counter mode, by design. Keys are not secret tokens either; anyone who sees one can copy it, so access checks must never rely on a key being hard to guess.

## Tests

The test folder holds known keys from several other libraries, and every one must pass `isValid` and keep its version. Run them with `npm test`. A key that another library made and this one rejects is treated as a bug here until shown otherwise.

## Versions

Releases follow semantic versioning. The text form returned by `normalize` will never change within a major version, because stored keys depend on it.
