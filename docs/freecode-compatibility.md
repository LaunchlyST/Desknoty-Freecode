# Freecode compatibility

Cloud workspaces such as [freecode.sh](https://freecode.sh) import a repository by
cloning it into a container. Their importer rejects any repository that contains
symbolic links, Git submodules or executable files:

> Repositories with symbolic links or submodules need to be opened locally.

> Repositories with executable files need to be opened locally. Freecode cannot
> preserve their permissions yet.

## What caused the rejection

Two things, one at a time.

1. A tracked symbolic link:

   ```
   120000  .claude/skills/frontend-design -> ../../.agents/skills/frontend-design
   ```

   It existed purely so Claude Code could load the `frontend-design` skill from
   the shared `.agents/skills` folder. Nothing in the application imports it, so
   the link had no effect on Desknoty's runtime behaviour.

2. Two tracked executable files (`100755`):

   ```
   deploy/oracle/setup.sh
   scripts/deploy-supabase.sh
   ```

   Both are maintenance scripts. Nothing in `npm ci`, the build, the server or
   the browser app executes them.

## The fix

- `.claude/skills/frontend-design` is now a real directory that holds copies of
  `LICENSE.txt` and `SKILL.md` from `.agents/skills/frontend-design`. Agents
  still find the skill at the same path, and the repository no longer contains
  a link.
- Both shell scripts are ordinary files (`100644`). They keep their
  `#!/usr/bin/env bash` shebang and are run through Bash explicitly:
  `bash scripts/deploy-supabase.sh <project-ref>`,
  `bash deploy/oracle/setup.sh`.

The repository has no submodules and no `.gitmodules` file.

## Verifying

```sh
git ls-files -s | grep -E '^120000|^160000|^100755'  # must print nothing
git submodule status                                 # must print nothing
test -f .gitmodules && echo "unexpected"             # must print nothing
```

When updating the shared skill in `.agents/skills/frontend-design`, copy the
same files into `.claude/skills/frontend-design` instead of creating a link.
When adding a shell script, commit it as `100644` and call it with `bash`.
