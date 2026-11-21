# todo/

The studio's plan of what to make next.

| File | What it holds | In git |
|---|---|---|
| `README.md` | This note: what the folder is and how it works | Yes |
| `todo.md` | The order: a table of every planned video (score, status, file) plus series notes | No: private, git-ignored |
| `NN-<slug>.md` | One idea per file: premise, beats, look, facts and sources | No: private, git-ignored |

## How it works

1. New ideas get scored with `/film-idea-score`, then written to a new `NN-<slug>.md` and added as a row in the `todo.md` table.
2. To make one, take the top row that isn't done: `bin/new-project.sh <slug>`, then `/film-studio` pointed at its file.
3. After posting, mark the row done and add the 7-day result to the channel's `ideas.md`.

Idea text never goes into tracked files (this README, `CLAUDE.md`, commit messages).
