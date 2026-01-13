# turbo-bun-prune-lockfile-repro

Reproduction for `vercel/turborepo#11171`.

## Environment
- bun `1.3.5`
- turbo `2.7.5-canary.7` (via `bunx`)

## Repro
```bash
bunx turbo@2.7.5-canary.7 prune web-ui --docker --out-dir out
cd out/json
bun install --lockfile-only --ignore-scripts
```

## Expected
`bun install --lockfile-only` should succeed without changing `bun.lock`.

## Actual
Bun errors and marks the pruned lockfile invalid:
```
error: Failed to resolve peer dependency 'expo-network' for package '@better-auth/expo'
InvalidPackageInfo: failed to parse lockfile: 'bun.lock'
```

## Notes
- `apps/api` depends on `@better-auth/expo`.
- The peer dependencies for `@better-auth/expo` are provided by mobile workspaces in the root repo.
- After `turbo prune web-ui --docker`, those mobile workspaces are not in the pruned set, but the pruned `bun.lock` still contains the `@better-auth/expo` entry. Bun then fails when parsing the lockfile inside the pruned repo.
