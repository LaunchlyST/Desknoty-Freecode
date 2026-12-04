# Freecode compatibility

Cloud workspaces such as [freecode.sh](https://freecode.sh) import a repository by
cloning it into a container. Their importer rejects any repository that contains
symbolic links or Git submodules:

> Repositories with symbolic links or submodules need to be opened locally.

## What caused the rejection

The only offending entry was a tracked symbolic link:

```
120000  .claude/skills/frontend-design -> ../../.agents/skills/frontend-design
```

It existed purely so Claude Code could load the `frontend-design` skill from the
shared `.agents/skills` folder. Nothing in the application imports it, so the
link had no effect on Desknoty's runtime behaviour.

## The fix

`.claude/skills/frontend-design` is now a real directory that holds copies of
`LICENSE.txt` and `SKILL.md` from `.agents/skills/frontend-design`. Agents still
find the skill at the same path, and the repository no longer contains a link.

The repository has no submodules and no `.gitmodules` file.

## Verifying

```sh
git ls-files -s | grep -E '^120000|^160000'   # must print nothing
git submodule status                          # must print nothing
test -f .gitmodules && echo "unexpected"      # must print nothing
```

When updating the shared skill in `.agents/skills/frontend-design`, copy the
same files into `.claude/skills/frontend-design` instead of creating a link.
