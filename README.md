# ignore

Add things to your `.gitignore` without opening an editor.

```bash
ignore node_modules '*.log' .env
```

That's it. If a `.gitignore` doesn't exist, it creates one — always at the repo root, no matter where you run it from. Duplicates are skipped, and directories automatically get a trailing `/`.

## Usage

```
ignore <pattern>...                  add patterns to .gitignore
ignore -l, --list                    list current .gitignore
ignore -r, --remove <pattern>...     remove patterns from .gitignore
ignore -u, --untrack <pattern>...    add patterns AND untrack them (git rm -r --cached)
ignore -g, --global <pattern>...     add to your global gitignore instead
ignore -c, --comment "msg" <pat>...  add a comment line above the new entries
ignore -t, --template <name>         append a github/gitignore template (e.g. node, python, go)
ignore -n, --dry-run <pattern>...    dry run — show what would change
ignore -e, --edit                    open .gitignore in $EDITOR
ignore -h, --help                    show this help
```

### Examples

```bash
# start a new project with a template plus your own entries
ignore -t python .env scratch/

# ignore a file that's already committed (adds + untracks it)
ignore -u secrets.json

# stop ignoring .DS_Store per-repo, do it once globally
ignore -g .DS_Store

# group entries under a comment
ignore -c "build artifacts" dist/ out/
```

Templates are fetched from [github/gitignore](https://github.com/github/gitignore) and matched case-insensitively (`ignore -t macos` finds `Global/macOS.gitignore`).

## Installation

Requires `bash`, `git`, and `curl` (only for `--template`). No other dependencies.

### macOS / Linux

```bash
curl -fsSLo /usr/local/bin/ignore https://raw.githubusercontent.com/jolleyDesign/ignore/main/ignore
chmod +x /usr/local/bin/ignore
```

Or clone and symlink:

```bash
git clone https://github.com/jolleyDesign/ignore.git
ln -s "$PWD/ignore/ignore" /usr/local/bin/ignore
```

If `/usr/local/bin` isn't writable, use `~/.local/bin` (make sure it's on your `PATH`).

### Windows

Works in **Git Bash** (bundled with [Git for Windows](https://gitforwindows.org/)) and **WSL**:

```bash
mkdir -p ~/bin
curl -fsSLo ~/bin/ignore https://raw.githubusercontent.com/jolleyDesign/ignore/main/ignore
chmod +x ~/bin/ignore
```

Git Bash includes `~/bin` on your `PATH` by default; in WSL, follow the Linux instructions above.

## License

MIT
