---
name: install-ecc-rules
description: Install ECC's always-follow rules (rules/common plus the matching language/framework rule sets) into the ~/.claude/rules/ecc namespace so Claude Code applies them in every project. Detects the project's stack, previews the copy, confirms once, copies whole directories, and verifies. Use when starting work on a new or existing project, when the user asks to add or refresh ECC rules, or when rules for the current stack are missing.
metadata:
  origin: ECC
---

# Install ECC Rules

Install the ECC rule layer for the user's stack into the ECC-owned namespace
`~/.claude/rules/ecc/`. Claude Code loads every Markdown file under
`~/.claude/rules/` at session start, so once installed the rules apply to all
builds and existing projects, not only this repository.

The canonical manual install is:

```bash
git clone https://github.com/affaan-m/ECC.git
cd ECC
mkdir -p ~/.claude/rules/ecc
cp -R rules/common ~/.claude/rules/ecc/
cp -R rules/typescript ~/.claude/rules/ecc/  # replace with your stack
```

This skill runs that flow safely: detect the stack instead of guessing,
reuse an existing checkout instead of cloning into the user's project, and
preview before writing.

## When to Use

- Starting work on any new build or opening an existing project, and
  `~/.claude/rules/ecc/common` is missing.
- The project uses a stack whose rule set is not yet installed (for example
  `~/.claude/rules/ecc/python` is missing in a Python repo).
- The user asks to "install", "add", "update" or "refresh" ECC rules.
- After pulling a newer ECC version, to refresh the installed copies.

Do not use it to change hook profiles or plugin scope; that is
`configure-ecc`. Do not use it to edit rule content; edit `rules/` in the ECC
repository instead.

## How It Works

### 1. Inventory without changing anything

```bash
ls -1 ~/.claude/rules/ecc 2>/dev/null || echo "no ECC rules installed"
```

Report which rule sets are already installed.

### 2. Detect the project's stack

Inspect the current project root (read-only) and map what you find to rule
directories. `common` is always included.

| Evidence in the project | Rule directories |
|-------------------------|------------------|
| `tsconfig.json`, or `package.json` with `typescript` | `typescript` |
| `package.json` with `react` / `next` | `typescript`, `react`, `web` |
| `package.json` with `react-native` / `expo` | `typescript`, `react-native` |
| `package.json` with `vue` | `typescript`, `vue`, `web` |
| `nuxt.config.*` | `typescript`, `vue`, `nuxt`, `web` |
| `angular.json` | `typescript`, `angular`, `web` |
| Plain HTML/CSS/JS front end | `web` |
| `pyproject.toml`, `requirements*.txt`, `setup.py` | `python` |
| `go.mod` | `golang` |
| `Cargo.toml` | `rust` |
| `pom.xml`, `build.gradle` (Java sources) | `java` |
| `build.gradle.kts`, `*.kt` | `kotlin` |
| `Package.swift`, `*.xcodeproj` | `swift` |
| `composer.json` | `php` |
| `Gemfile` | `ruby` |
| `*.csproj`, `*.sln` | `csharp` |
| `*.fsproj` | `fsharp` |
| `pubspec.yaml` | `dart` |
| `CMakeLists.txt`, `*.cpp` | `cpp` |
| `*.pl`, `cpanfile` | `perl` |
| `oh-package.json5`, `*.ets` | `arkts` |

Only offer directories that exist in the ECC checkout's `rules/` folder. If
nothing matches, install `common` only and say so. If the user names a stack
explicitly, use that instead of detection.

### 3. Locate the ECC source

Prefer, in order:

1. The current repository, if it is ECC itself (has `rules/common/` and
   `skills/install-ecc-rules/`).
2. An existing checkout the user points to.
3. A shallow clone into a cache directory, never into the user's project:

```bash
ECC_SRC="${XDG_CACHE_HOME:-$HOME/.cache}/ecc"
if [ -d "$ECC_SRC/.git" ]; then
  git -C "$ECC_SRC" pull --ff-only
else
  git clone --depth 1 https://github.com/affaan-m/ECC.git "$ECC_SRC"
fi
```

### 4. Preview and confirm once

Show the user the exact plan before writing:

- source path
- target: `~/.claude/rules/ecc/` (user level, all projects), or
  `.claude/rules/ecc/` if they asked for project-local rules only
- directories to copy, and which of them already exist and will be
  overwritten

Ask one confirmation question, then proceed without further prompts.

### 5. Apply

Copy whole directories. Never flatten with `rules/<lang>/*`: common and
language directories share file names, and language files link to
`../common/`.

```bash
TARGET="$HOME/.claude/rules/ecc"
mkdir -p "$TARGET"
for dir in common typescript; do   # replace with the detected list
  rm -rf "$TARGET/$dir"            # refresh cleanly; only ECC-owned dirs
  cp -R "$ECC_SRC/rules/$dir" "$TARGET/"
done
```

Only remove directories inside `~/.claude/rules/ecc/` that you are about to
replace. Never touch other files under `~/.claude/rules/`.

### 6. Verify

```bash
ls -1 ~/.claude/rules/ecc
find ~/.claude/rules/ecc -name '*.md' | wc -l
test -f ~/.claude/rules/ecc/common/coding-style.md && echo "common OK"
```

Report the installed rule sets and tell the user the rules take effect in
new Claude Code sessions (or after `/clear` in the current one).

## Examples

### TypeScript + React project

Project has `tsconfig.json` and `package.json` with `react`.

```bash
mkdir -p ~/.claude/rules/ecc
cp -R "$ECC_SRC/rules/common" ~/.claude/rules/ecc/
cp -R "$ECC_SRC/rules/typescript" ~/.claude/rules/ecc/
cp -R "$ECC_SRC/rules/react" ~/.claude/rules/ecc/
cp -R "$ECC_SRC/rules/web" ~/.claude/rules/ecc/
```

### Python API

Project has `pyproject.toml` only.

```bash
mkdir -p ~/.claude/rules/ecc
cp -R "$ECC_SRC/rules/common" ~/.claude/rules/ecc/
cp -R "$ECC_SRC/rules/python" ~/.claude/rules/ecc/
```

### Script alternative

From an ECC checkout, the bundled installer does the same for named stacks:

```bash
./install.sh typescript python
```

## Related

- `configure-ecc` for plugin scope and hook profiles
- `rules/README.md` for rule layering and precedence
- `rules-distill` for extracting new rules from skills
