```
claude plugin validate .
claude plugin test .
node --import ./tests/git/loader.mjs --test 'tests/git/*.test.mjs'   # restore points against real git
python3 docs/demo_gif.py docs/demo.gif   # needs Pillow and FiraCode Nerd Font Mono
```

The hooks live in `hooks/`: `register.tsx` wires them, `data.ts` reads git and the disk, `actions.ts` is what a press does, `pages.tsx` builds each tab, `draw.tsx` draws the frames, `checkpoints.ts` keeps and restores restore points, `git.ts` and `icons.ts` are pure helpers with their own tests.

## Releasing

A release is a version bump in `.claude-plugin/plugin.json` pushed to `main`: the repository's `release` workflow then tags it `vX.Y.Z` and publishes a GitHub release whose notes are the commit's message (less its first line). A version tagged by hand is left alone.

1. Bump `version` in `.claude-plugin/plugin.json`; update the README when behaviour changed.
2. `claude plugin validate .` and `claude plugin test .`
3. Commit to `main` as `clawd-git X.Y.Z: <what changed>`, with the notes as bullets in the body, and push.

Installed copies pick it up with `claude plugin update clawd-git@itsomidho`.

## Source

[github.com/itsomidho/clawd-git](https://github.com/itsomidho/clawd-git) · [issues](https://github.com/itsomidho/clawd-git/issues) · MIT
