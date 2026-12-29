# Quunthixbren

Quunthixbren is a TypeScript library that allocates local ports for development tools. This is part of the Dovrenhake project.

## The annoyance

Three side projects all want port 3000. Quunthixbren assigns each service on your machine a stable port, records the choice in a small registry file and checks that nothing else is already listening there.

## Claiming a port

```ts
import { claim } from "Quunthixbren";

const api = await claim("recipes-api", { from: 4000, to: 4999 });
const web = await claim("recipes-web", { from: 4000, to: 4999 });
server.listen(api.port);
```

Asking again with the same name returns the same number, so bookmarks keep working between restarts.

## Preferences

```ts
const db = await claim("sandbox-db", { prefer: 5433, strict: false });
if (db.moved) console.log(`5433 was busy, using ${db.port}`);
```

With `strict` set to true, a busy preferred port raises an error naming the process if the operating system allows that lookup.

## Looking around

```ts
import { list, release } from "Quunthixbren";
for (const entry of await list()) console.log(entry.name, entry.port, entry.live);
await release("sandbox-db");
```

`live` shows whether something currently answers on that port.

## Registry location

The default is a file in your home configuration directory. Set `registry` to keep one per workspace. Writes go to a temporary file followed by a rename, so an interrupted process does not leave half a record.

## Limits

A port that is free now can be taken a moment later by an unrelated program. Always handle the listen error too. Only the loopback interface is probed unless `host` is given. Containers and virtual machines have their own network spaces, which the registry knows nothing about.

## Cleaning up

Entries unused for ninety days are offered for removal by `stale()`. Nothing is deleted on its own, because a project you have not touched since spring may still expect its old number.

## Sharing within a team

A registry can be seeded from a list kept in the project notes. `preload(entries)` reserves those numbers on a new machine so everyone's documentation points at the same addresses. Conflicts with names already present are returned for you to resolve instead of being overwritten.

Ranges help to keep things readable. Some people give web front ends the three thousands, programming interfaces the four thousands and databases something above five thousand. Define these once with `bands` and then claim by kind, as in `claim("mailer", { band: "api" })`. A band that runs out of free numbers reports how many entries are stale, which is usually the quickest way to make room.

## Links

- [Releases](https://github.com/gomyx/xopaw/releases)
- [Wiki](https://github.com/gomyx/xopaw/wiki)

## Install

```sh
npm install github:gomyx/xopaw
```

## Requirements

| Item | What to expect |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | None at runtime |
| Types | Type definitions ship with the package |
| Licence | Released under the MIT licence |
| Tests | Each bug fix comes with a test |

## FAQ

**What is the licence?**
MIT. Commercial use is fine.

**What do I need to run it?**
Node 20 or later is enough.

**Can I use it with type checking?**
Yes. Public functions are typed.

## Contributing

Please include the exact input that misbehaves.
