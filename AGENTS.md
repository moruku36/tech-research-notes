# Agent instructions

## GitHub commit attribution

When Codex materially contributes to a commit, preserve the primary author and any other co-authors. Add this exact trailer once, after a blank line at the end of the commit message:

```text
Co-authored-by: Codex <267193182+codex@users.noreply.github.com>
```

- Do not add this trailer for review, push, or merge alone. Do not add empty commits or rewrite published history for attribution.
- Check the actual message before pushing (`git show -s --format=%B <commit>`). In a squash merge, check the final commit message and remove any duplicate Codex trailer that GitHub adds; retain exactly one if Codex contributed to the squashed changes. For regular merges or rebases, preserve the trailers on the original change commits.
- After an authorized merge, verify that the change commit on the default branch links to `@codex`. These instructions do not authorize commits, pushes, or merges.
