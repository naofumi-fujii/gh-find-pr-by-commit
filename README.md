# gh-find-pr-by-commit

A [gh](https://cli.github.com/) extension to find which pull request a commit belongs to.

## How it works

1. Walks the local git history (`git log --ancestry-path`) to find the oldest
   `Merge pull request #N` merge commit that brought the commit into the
   target branch — this is the PR where the code was actually reviewed, even
   when the commit reached the branch via a release branch
2. Checks the commit message for a PR number (catches squash merges)
3. Falls back to the GitHub API when the commit cannot be resolved locally,
   e.g.:
   - orphan commits after a history rewrite (filter-branch / BFG)
   - commits on an open PR's head branch

## Installation

```bash
gh extension install naofumi-fujii/gh-find-pr-by-commit
```

Requires [jq](https://jqlang.github.io/jq/).

## Usage

```bash
# Search using the auto-detected default branch
gh find-pr-by-commit <commit_hash>

# Specify the target branch explicitly
gh find-pr-by-commit <commit_hash> --branch develop
```

Example:

```
$ gh find-pr-by-commit 2f902a7
Using default branch: main
Searching for PRs containing commit 2f902a7...

Commit 2f902a7 is contained in branch main

Searching the git log for a PR merge commit...
Merge commit: 8c1f3d9...
Message: Merge pull request #123 from owner/feature-branch

Detected PR number: #123
URL: https://github.com/owner/repo/pull/123
```

## License

[MIT](LICENSE)
