# Working rules

Two people build this game together, each with their own AI assistant (Codex and Claude). These rules apply to both people and both assistants. Codex reads this file directly, and `CLAUDE.md` imports it, so change the rules here only.

## Before you start a task

1. Check what the other person is working on: look at the open pull requests, and ask if it isn't clear.
2. Start from the latest `main`:

   ```
   git switch main
   git pull
   git switch -c player-movement
   ```

Use one branch per task, named after the task (`player-movement`, `fix-jump-height`), not after a person. If a tool assigns its own branch name, that is fine.

## While you work

- Never commit or push directly to `main`.
- Keep to the task. Put unrelated fixes on their own branch.
- Make small commits that each leave the game working, with a message that says what changed (`Add player movement`).
- Check `git status` before committing. Don't commit passwords, API keys or build output. This repository is public.
- Don't edit a scene or level file that the other person is editing. Those files are hard to merge. Agree who has it first, and merge that work before the other person starts.

## If `main` changes while you work

Commit your work, then bring `main` into your branch and fix any conflicts there:

```
git fetch origin
git merge origin/main
```

If you can't tell which side of a conflict is right, ask. Don't discard the other person's work. Never force-push a branch someone else is using.

## Finishing a task

1. Push the branch: `git push -u origin HEAD`
2. Open a pull request into `main`. Say what changed and how to test it.
3. The other person looks at it and tries it. Assistants don't merge unless a person tells them to.
4. Merge on GitHub and delete the branch.
5. Both people pull `main` before starting anything else.
