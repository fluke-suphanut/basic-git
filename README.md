# basic-git

![Banner: a line of beads with a mustard branch that splits off and joins back at a red knot](docs/banner.png)

A Git practice repository with commits, a branch, a merge conflict and a `.gitignore` file.

Portfolio: https://suphanut.pages.dev

## What it is

This repository is the Day 1 exercise of the course named "DevOps Jenkins & GitHub Actions & N8N" in `Day1_Note.md`.
The history shows these steps:

- Create `greeting.txt`, then add a second line to it.
- Add `readme.txt` and `demo.txt`.
- Create a `develop` branch and add `develop_file.txt` on it.
- Add `conflict.txt` with different content on `main` and on `develop`.
- Merge `develop` into `main` and resolve the conflict by keeping both lines.
- Add a `.gitignore` file.

The commit messages for the branch and conflict steps are in Thai.

## Files

| File | Purpose |
| --- | --- |
| `greeting.txt`, `demo.txt`, `readme.txt` | Practice files for add and commit. |
| `develop_file.txt` | File added on the `develop` branch. |
| `conflict.txt` | File changed on both branches. It holds the resolved result. |
| `.gitignore` | Ignores `.env` and `secrets`. |
| `Day1_Note.md`, `Day1_Note.html` | Day 1 course notes in Thai: tool version checks, Git basics, remotes, branches, conflicts, `.gitignore`. |
| `Day1_GitCheatSheetThai.md`, `Day1_GitCheatSheetThai.html` | Git command cheat sheet in Thai. |

## How to run

There is no application to run. To inspect the history:

```bash
git log --oneline --graph --all
git show 61f0f9b          # the merge commit that resolves the conflict
git diff main origin/develop
```

To read the notes, open `Day1_Note.html` or `Day1_GitCheatSheetThai.html` in a browser.

## Example

```text
$ cat conflict.txt
Hello from main conflict file
Hello from develop conflict file
```

The resolution keeps the line from `main` and the line from `develop`.

## Limits

- This is a learning exercise. The files have no function beyond practice.
- The `develop` branch on the remote stops before the merge, so it differs from `main` in `conflict.txt` and `.gitignore`.

## Licence

This repository has no licence file, so default copyright applies.
