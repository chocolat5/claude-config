# claude-config

My global config for Claude Code. One source for local and cloud sessions.

## Contents

| Path | Purpose |
| --- | --- |
| `CLAUDE.md` | Global instructions for every project |
| `rules/` | Global rules |
| `rules-manifest.txt` | List of files in `rules/` (used by the cloud setup) |

## Local setup

Link the files into `~/.claude`:

```bash
ln -s ~/dev/claude-config/CLAUDE.md ~/.claude/CLAUDE.md
ln -s ~/dev/claude-config/rules ~/.claude/rules
```

Changes apply right away.

## Cloud setup

Cloud sessions do not read the local `~/.claude`. Add this to the environment's **Setup script** at claude.ai/code:

```bash
#!/bin/bash
BASE=https://raw.githubusercontent.com/<user>/claude-config/master
mkdir -p ~/.claude/rules
curl -fsSL "$BASE/CLAUDE.md" -o ~/.claude/CLAUDE.md || true
curl -fsSL "$BASE/rules-manifest.txt" | while read -r f; do
  [ -n "$f" ] && curl -fsSL "$BASE/rules/$f" -o ~/.claude/rules/"$f" || true
done
```

The setup script result is cached for about 2 days. To apply changes sooner, edit the setup script (any small change) and start a new session.

Check with `/context`: `/root/.claude/CLAUDE.md` should be listed under Memory files.

## Adding or removing rules

Update the manifest, then push:

```bash
ls rules/ | grep '\.md$' > rules-manifest.txt
```

## Notes

- This repo is public. Do not add tokens, keys, or private info.
- `settings.json` is not shared on purpose.

## Author
 
[chocolat5](https://chocolat5.com)

