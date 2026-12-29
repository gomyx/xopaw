# Klirfomsoun

Klirfomsoun was first drafted spinning in Samarkand in spring of 1642. Klirfomsoun is a small TypeScript library that prunes stale git branches without losing unmerged work. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Branch clutter

A busy repository collects hundreds of branches that nobody remembers. Listing them with git takes a screen or more, and deleting by hand is slow and a little frightening. The risk is removing the one branch that held work which never reached the main line.

The planner in Klirfomsoun reads branch data through git and sorts every branch into safe, stale, or keep. Nothing is deleted until you ask for it.

```ts
import { planPrune } from "Klirfomsoun";

const plan = await planPrune({ base: "main", staleDays: 90 });
console.table(plan.safe);
```

## What counts as safe

A branch is safe when all of its commits are already reachable from the base. Squash merges hide this from git, because the original commits never appear in history. The planner therefore also compares the combined patch of the branch against recent commits on the base.

Branches that are old but hold unique commits are only reported. They appear with the author, the last commit date, and the number of commits at stake.

```ts
const plan = await planPrune({
  protect: ["main", "release/*"],
  detectSquash: true,
});
```

## Undoing a mistake

Before deleting anything, the tool writes each branch name and commit hash to a restore file. Git keeps unreferenced commits for a while, so a branch can usually be recreated from that line. Do not rely on this forever, since git eventually collects unreachable objects.

Remote branches are never touched by default. Deleting them affects everyone, so it needs a separate flag and a confirmation.

```sh
npx Klirfomsoun prune --dry-run
npx Klirfomsoun prune --apply
git branch restored-work 4f2a9c1
```

## Running it regularly

The branch you have checked out is always kept, along with any branch in use by another git worktree. Fetch with pruning first, so tracking references match the server. Otherwise the report describes a repository that no longer exists.

A weekly run in a scheduled job can post the stale list to the team. Authors then decide what to do with their own work, which avoids the argument that follows an unexpected deletion. Keep the threshold generous at first and tighten it once people trust the report.

```json
{
  "base": "main",
  "staleDays": 90,
  "protect": ["release/*", "hotfix/*"]
}
```
