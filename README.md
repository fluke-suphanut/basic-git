# basic-git

> A Git practice repository with commits, a branch, a merge conflict and a `.gitignore` file, for learners who want to see each step in the history.

## Overview

This repository is the Day 1 exercise of the course named "DevOps Jenkins & GitHub Actions & N8N" in `Day1_Note.md`.
It holds a few practice text files, the Day 1 course notes and a Git cheat sheet.

## Objectives

The history shows these steps:

- Create `greeting.txt`, then add a second line to it.
- Add `readme.txt` and `demo.txt`.
- Create a `develop` branch and add `develop_file.txt` on it.
- Add `conflict.txt` with different content on `main` and on `develop`.
- Merge `develop` into `main` and resolve the conflict by keeping both lines.
- Add a `.gitignore` file.

The commit messages for the branch and conflict steps are in Thai.

## Key Features

- A real merge commit (`61f0f9b`) with two parents that resolves a conflict in `conflict.txt`.
- A remote `develop` branch that stops before the merge.
- Day 1 course notes and a Git cheat sheet in Thai, as Markdown and HTML.

## Architecture

There is no application. The repository is a Git history plus text and HTML files:

```text
0509a9d initial commit
  -> greeting.txt, readme.txt, demo.txt commits
  -> 72eec6b develop_file.txt
  -> cf2f8e6 conflict.txt on main  |  51c71f3 conflict.txt on develop
  -> 61f0f9b merge develop into main (conflict resolved)
  -> d5408c4 .gitignore
  -> README commits
```

## System Workflow

1. Commit practice files on `main`.
2. Branch to `develop` and commit `develop_file.txt`.
3. Change `conflict.txt` on both branches.
4. Merge `develop` into `main`, resolve the conflict and commit the merge.
5. Add `.gitignore`.

## Tech Stack

- Git
- Markdown and HTML for the course notes

## Quick Start

There is no application to run. To inspect the history:

```bash
git log --oneline --graph --all
git show 61f0f9b          # the merge commit that resolves the conflict
git diff main origin/develop
```

## Configuration

There is no configuration. `.gitignore` ignores `.env` and `secrets`.

## Usage

To read the notes, open `Day1_Note.html` or `Day1_GitCheatSheetThai.html` in a browser.

Example:

```text
$ cat conflict.txt
Hello from main conflict file
Hello from develop conflict file
```

The resolution keeps the line from `main` and the line from `develop`.

## Project Structure

| File | Purpose |
| --- | --- |
| `greeting.txt`, `demo.txt`, `readme.txt` | Practice files for add and commit. |
| `develop_file.txt` | File added on the `develop` branch. |
| `conflict.txt` | File changed on both branches. It holds the resolved result. |
| `.gitignore` | Ignores `.env` and `secrets`. |
| `Day1_Note.md`, `Day1_Note.html` | Day 1 course notes in Thai: tool version checks, Git basics, remotes, branches, conflicts, `.gitignore`. |
| `Day1_GitCheatSheetThai.md`, `Day1_GitCheatSheetThai.html` | Git command cheat sheet in Thai. |
| `docs/` | Image assets for the repository. |

## Testing & Evaluation

This repo has no automated tests. Check the exercise with `git log --oneline --graph --all`.

## Deployment

There is no deployment setup; the repository is read locally or on GitHub.

## Monitoring & Observability

There is nothing to monitor; the repository has no running code.

## Security

The repository holds no code and no secrets. `.gitignore` keeps `.env` and `secrets` out of commits.

## Troubleshooting

- `git diff main origin/develop` needs the remote `develop` branch. Run `git fetch origin` first if `origin/develop` is missing.

## Known Limitations

- This is a learning exercise. The files have no function beyond practice.
- The `develop` branch on the remote stops before the merge, so it differs from `main` in `conflict.txt` and `.gitignore`.

## Contributing

This is a personal course exercise. Open an issue to report a bug or suggest a change.

## Documentation

- `Day1_Note.md` / `Day1_Note.html`: Day 1 course notes (Thai).
- `Day1_GitCheatSheetThai.md` / `Day1_GitCheatSheetThai.html`: Git cheat sheet (Thai).

Portfolio: https://suphanut.pages.dev

## License & Ownership

This repository has no licence file, so default copyright applies.

Maintained by fluke-suphanut.
