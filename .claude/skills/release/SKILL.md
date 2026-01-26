---
name: release
description: Execute release workflow with semver versioning. Use when releasing a new version, creating release branch, merging PRs, or tagging versions.
argument-hint: "[version e.g. 1.8.0]"
allowed-tools: Bash(gh*), Bash(git*)
---

# Release Workflow Skill

Execute the complete release workflow for version **$ARGUMENTS**.

## Release Flow Overview

```
release/v$ARGUMENTS → develop → main → vtag → next patch branch
```

## Pre-flight Checks

Before starting, verify:

1. Current branch is `develop`
2. Working directory is clean
3. All tests pass: `deno task test`
4. `develop` is up-to-date with `main`

## Step-by-Step Release Process

### Phase 1: Create Release Branch

```bash
# Ensure develop is current
git checkout develop
git pull origin develop

# Sync with main (develop must not be behind main)
git fetch origin main
git merge origin/main --no-edit

# Create release branch
git checkout -b release/v$ARGUMENTS
```

### Phase 2: Version Bump

Update version in `deno.json`:

```bash
# Update version field in deno.json to $ARGUMENTS
```

Commit the version change:

```bash
git add deno.json
git commit -m "chore: bump version to $ARGUMENTS"
git push -u origin release/v$ARGUMENTS
```

### Phase 3: PR to develop

Create PR from `release/v$ARGUMENTS` to `develop`:

```bash
gh pr create \
  --base develop \
  --head release/v$ARGUMENTS \
  --title "Release v$ARGUMENTS" \
  --body "$(cat <<'EOF'
## Release v$ARGUMENTS

### Changes
- Version bump to $ARGUMENTS
- [Add other changes if applicable]

### Checklist
- [ ] All tests pass
- [ ] Version updated in deno.json
- [ ] CHANGELOG updated (if applicable)

Generated with [Claude Code](https://claude.com/claude-code)
EOF
)"
```

After review, merge the PR:

```bash
gh pr merge --merge --delete-branch
```

### Phase 4: PR to main

Switch to develop and create PR to main:

```bash
git checkout develop
git pull origin develop

gh pr create \
  --base main \
  --head develop \
  --title "Merge develop for v$ARGUMENTS release" \
  --body "$(cat <<'EOF'
## Release v$ARGUMENTS to main

Merging develop branch containing v$ARGUMENTS release.

Generated with [Claude Code](https://claude.com/claude-code)
EOF
)"
```

After review, merge the PR:

```bash
gh pr merge --merge
```

### Phase 5: Create Version Tag

Tag the release on main:

```bash
git checkout main
git pull origin main
git tag -a v$ARGUMENTS -m "Release v$ARGUMENTS"
git push origin v$ARGUMENTS
```

### Phase 6: Create Next Patch Branch

Calculate next patch version and create branch:

```bash
# Example: if $ARGUMENTS is 1.8.0, next patch is 1.8.1
git checkout develop
git pull origin develop

# Create next patch version branch for future work
# (Branch creation is optional - only if immediate work is planned)
```

## Quick Reference Commands

| Action                | Command                                   |
| --------------------- | ----------------------------------------- |
| Check current version | `grep '"version"' deno.json`              |
| List recent tags      | `git tag -l --sort=-v:refname \| head -5` |
| View PR status        | `gh pr status`                            |
| List open PRs         | `gh pr list`                              |

## Rollback Procedure

If something goes wrong:

```bash
# Delete remote tag (if pushed)
git push origin --delete v$ARGUMENTS

# Delete local tag
git tag -d v$ARGUMENTS

# Revert merge commit (if needed)
git revert <merge-commit-hash>
```

## Notes

- Always use `--merge` strategy (not squash or rebase) for release PRs
- Ensure CI passes before merging each PR
- The version tag format is `vX.Y.Z` (with 'v' prefix)
- Release branches follow `release/vX.Y.Z` naming convention
