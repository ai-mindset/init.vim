# init.vim

Neovim IDE for Odin, Python, Elixir, Markdown, and configuration files: LSP
completion and navigation, diagnostics, format on save, Tree-sitter, FZF, Git
tools, and the Modus theme. The entire configuration lives in a portable
`init.vim`.

## Setup

Expand your platform below and paste **one block** into your terminal. It
installs prerequisites, saves existing `init.vim` / `init.lua` in a `backup.*`
directory beside them, installs this configuration, and opens Neovim. A failed
configuration replacement restores the previous entry files. One paste starts
setup; downloads and parser builds may take a few minutes. Internet access is
required.

<details>
<summary><strong>Bash setup — Ubuntu, Debian or Pop!_OS (x86-64 / ARM64) — click to expand</strong></summary>

Run as your regular user; `sudo` installs system prerequisites. Neovim, native
Tree-sitter CLI, standalone Oxfmt and Node LTS go under `~/.local`.

```bash
export PATH="$HOME/.local/bin:$PATH"
bash <<'SETUP'
set -euo pipefail
case "$(uname -m)" in
  x86_64) arch=x86_64; nvim_arch=x86_64; ts_arch=x64; node_arch=x64 ;;
  aarch64|arm64) arch=aarch64; nvim_arch=arm64; ts_arch=arm64; node_arch=arm64 ;;
  *) echo 'Supported CPUs: x86_64 and arm64' >&2; exit 1 ;;
esac
command -v apt-get >/dev/null || { echo 'Requires Ubuntu/Debian/Pop!_OS' >&2; exit 1; }
sudo apt-get update
sudo apt-get install -y ca-certificates curl git tar gzip unzip build-essential \
  python3 python3-pip python3-venv ripgrep universal-ctags

work=$(mktemp -d)
new_config=''; backup_dir=''; config_installed=0
cleanup() {
  if [ "$config_installed" = 0 ] && [ -n "$backup_dir" ]; then
    for file in init.vim init.lua; do
      if [ -e "$backup_dir/$file" ] || [ -L "$backup_dir/$file" ]; then
        mv -- "$backup_dir/$file" "$config_dir/$file" || \
          printf 'Restore %s manually from %s\n' "$file" "$backup_dir" >&2
      fi
    done
    rmdir -- "$backup_dir" 2>/dev/null || :
  fi
  [ -z "$new_config" ] || rm -f -- "$new_config"
  rm -rf -- "$work"
}
trap cleanup EXIT
fetch() { curl -fsSL --retry 3 "$1" -o "$2"; }
bin="$HOME/.local/bin"
mkdir -p "$bin" "$HOME/.local/opt/nvim-0.13.0"
fetch "https://github.com/neovim/neovim/releases/download/v0.13.0/nvim-linux-$nvim_arch.tar.gz" "$work/nvim.tar.gz"
tar -xzf "$work/nvim.tar.gz" -C "$HOME/.local/opt/nvim-0.13.0" --strip-components=1
ln -sfn "$HOME/.local/opt/nvim-0.13.0/bin/nvim" "$bin/nvim"
fetch "https://github.com/tree-sitter/tree-sitter/releases/download/v0.27.2/tree-sitter-linux-$ts_arch.gz" "$work/tree-sitter.gz"
gzip -dc "$work/tree-sitter.gz" > "$work/tree-sitter"
install -m 755 "$work/tree-sitter" "$bin/tree-sitter"
fetch "https://github.com/oxc-project/oxc/releases/download/oxfmt_v0.82.0/oxfmt-$arch-unknown-linux-musl.tar.gz" "$work/oxfmt.tar.gz"
tar -xzf "$work/oxfmt.tar.gz" -C "$work"
install -m 755 "$work/oxfmt-$arch-unknown-linux-musl" "$bin/oxfmt"

# Use current Node LTS, including on distributions with an older system Node.
fetch https://nodejs.org/dist/index.json "$work/node-releases.json"
node_version=$(python3 -c \
  'import json,sys; print(next(r["version"] for r in json.load(sys.stdin) if r["lts"]))' < "$work/node-releases.json")
node_dir="$HOME/.local/opt/node-$node_version"
mkdir -p "$node_dir"
fetch "https://nodejs.org/dist/$node_version/node-$node_version-linux-$node_arch.tar.gz" "$work/node.tar.gz"
tar -xzf "$work/node.tar.gz" -C "$node_dir" --strip-components=1
for tool in node npm npx; do ln -sfn "$node_dir/bin/$tool" "$bin/$tool"; done
for tool in nvim tree-sitter oxfmt node; do "$bin/$tool" --version >/dev/null; done
for rc in "$HOME/.profile" "$HOME/.bashrc" "$HOME/.zshrc"; do
  [ "$rc" != "$HOME/.zshrc" ] || [ -f "$rc" ] || continue
  grep -qxF 'export PATH="$HOME/.local/bin:$PATH"' "$rc" 2>/dev/null || \
    printf '\nexport PATH="$HOME/.local/bin:$PATH"\n' >> "$rc"
done

config_dir="${XDG_CONFIG_HOME:-$HOME/.config}/${NVIM_APPNAME:-nvim}"
fetch https://raw.githubusercontent.com/ai-mindset/init.vim/main/init.vim "$work/init.vim"
test -s "$work/init.vim" || { echo 'Downloaded an empty configuration.' >&2; exit 1; }
mkdir -p "$config_dir"
new_config=$(mktemp "$config_dir/.init.vim.XXXXXX")
install -m 644 "$work/init.vim" "$new_config"
for file in init.vim init.lua; do
  if [ -e "$config_dir/$file" ] || [ -L "$config_dir/$file" ]; then
    [ -n "$backup_dir" ] || backup_dir=$(mktemp -d "$config_dir/backup.XXXXXX")
    mv -- "$config_dir/$file" "$backup_dir/$file"
  fi
done
mv -- "$new_config" "$config_dir/init.vim"
config_installed=1
cleanup
trap - EXIT
exec "$bin/nvim" </dev/tty
SETUP
```

</details>

<details>
<summary><strong>PowerShell setup — Windows 10/11 x64 — click to expand</strong></summary>

Run in a normal, 64-bit PowerShell window (5.1+). This installs
[Scoop](https://scoop.sh/) if needed and native Windows tools; approve the
Microsoft C++ runtime installer's elevation prompt. Execution policy changes
apply only to this PowerShell process. No WSL is required.

```powershell
& {
  $ErrorActionPreference = 'Stop'
  $ProgressPreference = 'SilentlyContinue'
  if ($env:OS -ne 'Windows_NT' -or $env:PROCESSOR_ARCHITECTURE -ne 'AMD64') {
    throw 'Use 64-bit PowerShell on Windows x64.'
  }
  Set-ExecutionPolicy Bypass -Scope Process -Force
  [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
  function Invoke-Checked {
    param([string] $Command, [Parameter(ValueFromRemainingArguments)] [string[]] $Arguments)
    $global:LASTEXITCODE = 0
    & $Command @Arguments
    if ($LASTEXITCODE -ne 0) { throw "$Command failed ($LASTEXITCODE)" }
  }
  $work = Join-Path ([IO.Path]::GetTempPath()) ([guid]::NewGuid().ToString('N'))
  New-Item -ItemType Directory -Path $work | Out-Null
  try {
    if (-not (Get-Command scoop -ErrorAction SilentlyContinue)) {
      Invoke-WebRequest -UseBasicParsing https://get.scoop.sh -OutFile "$work\scoop.ps1"
      Invoke-Checked "$work\scoop.ps1"
    }
    $scoopRoot = if ($env:SCOOP) { $env:SCOOP } else { Join-Path $env:USERPROFILE 'scoop' }
    Invoke-Checked scoop install git
    if (-not (Test-Path -LiteralPath "$scoopRoot\buckets\extras")) {
      Invoke-Checked scoop bucket add extras
    }
    $packages = 'curl', '7zip', 'gcc', 'nodejs-lts', 'python', 'neovim',
      'tree-sitter', 'ripgrep', 'extras/universal-ctags', 'extras/vcredist2022'
    Invoke-Checked scoop install @packages
    Invoke-Checked scoop update neovim tree-sitter

    $bin = Join-Path $env:LOCALAPPDATA 'Programs\init-vim\bin'
    New-Item -ItemType Directory -Force -Path $bin | Out-Null
    $userPath = [Environment]::GetEnvironmentVariable('Path', 'User')
    if (($userPath -split ';') -notcontains $bin) {
      $userPath = (@($bin) + ($userPath -split ';') | Where-Object { $_ }) -join ';'
      [Environment]::SetEnvironmentVariable('Path', $userPath, 'User')
    }
    $paths = @($bin, "$scoopRoot\shims") + ($userPath -split ';') + ($env:Path -split ';')
    $env:Path = ($paths | Where-Object { $_ } | Select-Object -Unique) -join ';'
    if (-not $env:CC) { $env:CC = 'gcc' }
    $url = 'https://github.com/oxc-project/oxc/releases/download/oxfmt_v0.82.0/oxfmt-x86_64-pc-windows-msvc.zip'
    Invoke-WebRequest -UseBasicParsing $url -OutFile "$work\oxfmt.zip"
    Expand-Archive -LiteralPath "$work\oxfmt.zip" -DestinationPath $work
    Copy-Item -LiteralPath "$work\oxfmt-x86_64-pc-windows-msvc.exe" -Destination "$bin\oxfmt.exe" -Force
    $nvim = Join-Path $scoopRoot 'apps\neovim\current\bin\nvim.exe'
    Invoke-Checked $nvim --version
    Invoke-Checked tree-sitter --version
    Invoke-Checked "$bin\oxfmt.exe" --version
    Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/ai-mindset/init.vim/main/init.vim -OutFile "$work\init.vim"
    if ((Get-Item -LiteralPath "$work\init.vim").Length -eq 0) { throw 'Downloaded an empty configuration.' }
    $configBase = if ($env:XDG_CONFIG_HOME) { $env:XDG_CONFIG_HOME } else { $env:LOCALAPPDATA }
    $appName = if ($env:NVIM_APPNAME) { $env:NVIM_APPNAME } else { 'nvim' }
    $configDir = Join-Path $configBase $appName
    New-Item -ItemType Directory -Force -Path $configDir | Out-Null
    $suffix = [guid]::NewGuid().ToString('N')
    $staged = Join-Path $configDir ".init.vim.$suffix"
    $backup = Join-Path $configDir "backup.$suffix"
    try {
      Copy-Item -LiteralPath "$work\init.vim" -Destination $staged
      foreach ($file in 'init.vim', 'init.lua') {
        $path = Join-Path $configDir $file
        if (Test-Path -LiteralPath $path) {
          New-Item -ItemType Directory -Force -Path $backup | Out-Null
          Move-Item -LiteralPath $path -Destination (Join-Path $backup $file)
        }
      }
      Move-Item -LiteralPath $staged -Destination "$configDir\init.vim"
    } catch {
      foreach ($file in 'init.vim', 'init.lua') {
        $saved = Join-Path $backup $file
        if (Test-Path -LiteralPath $saved) {
          Move-Item -LiteralPath $saved -Destination (Join-Path $configDir $file) -Force
        }
      }
      throw
    } finally {
      if (Test-Path -LiteralPath $staged) { Remove-Item -LiteralPath $staged -Force }
      if ((Test-Path -LiteralPath $backup) -and -not (Get-ChildItem -LiteralPath $backup -Force)) {
        Remove-Item -LiteralPath $backup
      }
    }
  } finally {
    Remove-Item -LiteralPath $work -Recurse -Force
  }
  Invoke-Checked $nvim
}
```

</details>

First launch installs plugins, Mason tools and Tree-sitter parsers
automatically. Keep Neovim open until installation finishes (`:Mason` shows tool
progress), then restart and open a source file. Check `:checkhealth` and
`:ConformInfo`. Odin needs its compiler plus
[OLS](https://github.com/DanielGavin/ols); Elixir needs Elixir/Erlang with Mix.
Install those runtimes only if you use them.

Only `init.vim` needs to remain in Neovim's configuration directory. To update,
rerun your block, or replace that file with the latest version; run
`:PlugUpdate` and restart. Retry failed plugins with `:PlugInstall`; inspect
failed tools with `:Mason` and `:MasonLog`. Minimum versions for manual
installations: [Neovim 0.12+](https://neovim.io/doc/install/) and
[tree-sitter-cli 0.26.1+](https://github.com/nvim-treesitter/nvim-treesitter#requirements).

## Daily use

`<leader>` is **Space**; `<localleader>` is **`,`**. Press Space and pause to
browse mappings. Supported files format on save; `:Format` formats manually.

| Keys                        | Action                                    |
| --------------------------- | ----------------------------------------- |
| `K`                         | Hover documentation; press again to focus |
| `gd` / `gr`                 | Definition / references                   |
| `<C-k>` in insert mode      | Signature help                            |
| `[d` / `]d`                 | Previous / next diagnostic                |
| `<leader>ca` / `<leader>rn` | Code action / rename                      |
| `<leader>==`                | Format file or selection                  |
| `<leader>f`                 | Find files                                |
| `<leader>l` / `<leader>g`   | Diagnostics / Git                         |
| `<leader>O`                 | Odin commands                             |
| `<leader>mr` / `<leader>mp` | Render Markdown / Marp preview            |
| `<F8>`                      | Toggle Tagbar                             |

GitHub Actions workflows use `actionlint` for diagnostics.

CSV/TSV buffers have a **Space → C** menu: `Ct` toggles the aligned table view
and `Ci` shows table information. While the view is enabled, **Tab / Shift-Tab**
move between fields in normal and visual modes; `if` / `af` select a field
without / with its delimiter (`cif` edits a field, `vif` selects it). Alignment
is visual and does not add spaces to the file.

## Python

Mason installs [ty](https://docs.astral.sh/ty/) and
[Ruff](https://docs.astral.sh/ruff/) automatically:

- **ty:** type checking, completion (including auto-imports), hover, signature
  help, navigation, references, and rename. Diagnostics cover open files only.
- **Ruff:** live lint diagnostics, syntax errors, and code actions.
- **Conform → Ruff:** organize imports, then format on save or with `:Format`.

Only ty and Ruff attach to Python buffers. Ruff's hover and LSP formatting, ty's
syntax diagnostics, and external Python lint runs are disabled to avoid
duplicate providers.

Project settings belong in `pyproject.toml` (`[tool.ty]` / `[tool.ruff]`),
`ty.toml`, or `ruff.toml` / `.ruff.toml`. Use a project `.venv`, or activate its
virtual environment before launching Neovim, so ty can resolve installed
dependencies. For uv projects, `uv sync` creates the project environment.

## Odin

OLS supplies language services and runs `odin check -vet` on save for compiler
errors, unused variables/imports, and shadowing. Tree-sitter supplies
highlighting, indentation, and folds.

Formatting uses `odinfmt`, with OLS as fallback. Build it with `./odinfmt.sh` in
the OLS repository; place it on PATH or beside `odin`. Settings come from the
nearest `odinfmt.json` above the file's directory.

Tools are discovered on PATH or beside the compiler under `~/.local/opt/odin*/`;
`ODIN_ROOT` also locates the compiler. Override paths before LSP setup with
`g:odin_executable`, `g:ols_executable`, or `g:odinfmt_executable`. Keep OLS's
bundled `builtin` folder beside it when provided.

| Command / keys                             | Action                                           |
| ------------------------------------------ | ------------------------------------------------ |
| `:OdinBuild` / `<leader>Ob`                | Build current package                            |
| `:OdinRun` / `<leader>Or`                  | Build and run                                    |
| `:OdinTest` / `<leader>Ot`                 | Run `@(test)` procedures                         |
| `:OdinCheck` / `<leader>Oc`                | Type-check, including packages without `main`    |
| `:OdinDebug` / `<leader>Od`                | Build with debug info; start / continue debugger |
| `<leader>Op` / `<leader>Oq`                | Toggle breakpoint / stop debugger                |
| `<leader>On` / `<leader>Oi` / `<leader>Oo` | Step over / into / out                           |
| `<leader>Ov` / `<leader>Oe`                | Inspect variables / toggle debug console         |
| `<leader>Os` / `<leader>Oh`                | Document symbols / toggle parameter hints        |
| `:OdinInfo` / `<leader>OI`                 | Tool paths, OLS attachment, parser status        |

Tasks save the current file and compile its **directory as a package**; save
other edited files first. Override the target with `:let b:odin_package = 'src'`
(project-relative or absolute). Working directory: nearest `ols.json` root,
otherwise Git root, otherwise file directory.

Commands accept compiler flags; run/test/debug accept program arguments after
`--`: `:OdinRun -collection:shared=./shared -- hello`.

Build/check errors go to quickfix (`:cnext` / `:cprevious`); run/test open a
terminal (`<C-\><C-n>` leaves terminal mode; Ctrl-C stops the program). Mason
installs CodeLLDB for debugging; debug builds use `-debug -o:none` in Neovim's
cache.

Configure collections, `checker_args`, and LSP profiles in
[`ols.json`](https://github.com/DanielGavin/ols#configuration), or editor
defaults via `g:odin_ols_options`. Compiler tasks take flags explicitly.

## Elixir

Install Elixir/Erlang and run `mix deps.get` in the project. Mason installs
ElixirLS for language services; `mix format` formats on save. Add Credo to the
project's development dependencies for linting on open/save. Space → e provides
compile, test, format and Credo commands.

## Markdown and configuration files

- **JSON/JSONC:** `jsonls` validates syntax and `$schema`, supplies completion,
  and formats through the existing server. Oxfmt handles a save made before the
  server has attached. Set the buffer filetype to `jsonc` for JSONC stored in
  `.json` files.
- **Markdown:** rumdl supplies live lint diagnostics and code actions; Markdown
  Oxide supplies navigation, completion and symbols; Oxfmt formats. rumdl's
  overlapping services and automatic rule fixes are disabled. rumdl discovers
  project configuration per file, including common Markdownlint configurations,
  or uses `[tool.rumdl]` in `pyproject.toml` / `.rumdl.toml`. JavaScript
  Markdownlint rules/plugins are unsupported.
- **Other formats:** Oxfmt formats JSON5, YAML, HTML and JS/TS (including
  JSX/TSX); Oxlint checks JS/TS, yamllint checks general YAML, and HTMLHint
  checks HTML after saving. GitHub Actions use actionlint instead of a second
  YAML lint run. JSON5 receives native Oxfmt syntax diagnostics; JSON/JSONC
  schema support remains with jsonls. Taplo supplies TOML validation and
  formatting.

Oxfmt reads project `.oxfmtrc.json` / `.oxfmtrc.jsonc` and `.editorconfig`
settings. Without an Oxfmt project config, the editor uses 80 columns and wraps
Markdown prose on save, matching rumdl's default line-length rule. An
EditorConfig `max_line_length` overrides that default. These defaults are
generated in Neovim's cache; no companion configuration file needs to be copied.
To make rumdl follow EditorConfig too, set `editorconfig = true` in the
project's `.rumdl.toml` (or `[tool.rumdl]` in `pyproject.toml`). Explicit lint
settings take precedence; keep formatter and linter widths aligned. For a
project Oxfmt config, use `"proseWrap": "always"` and keep `printWidth` aligned
with the project's lint rules. Migrate formatting options from Prettier into an
Oxfmt JSON config; the standalone binary does not support dynamic JS/TS
configuration or Prettier plugins. Override the binary with `g:oxfmt_executable`
if it is not on PATH. JSON/JSONC formatting uses buffer indentation settings.
Tree-sitter highlighting and folding cover HTML, JavaScript/JSX, and
TypeScript/TSX. JS/TS language servers and custom Tagbar settings are not
configured.

Formatting runs before the write; CLI linting runs asynchronously afterward. LSP
diagnostics update live and on save. Each language has one diagnostic provider
per responsibility; saving does not start duplicate Python or Markdown CLI lint
runs. Missing formatters are reported with a pointer to `:ConformInfo`.
Elixir/EEx/HEEx require their project dependencies and formatter plugins; Credo
runs when the project includes it.

## Optional tools

- **Notebooks:** IPython, tmux, Jupytext; Python cells use `# %%`. Notebook
  buffers use a virtual Python filename for ty/Ruff. Saving formats the Python
  cells and writes the original `.ipynb`, without creating a `.py` file.
- **Ollama:** `ollama pull mistral`; commands under `<leader>o`.
- **Marp:** Marp CLI for slide previews.
- **Speech:** Piper, an audio player, and `en_GB-alba-medium.onnx` in
  `~/.local/share/piper-voices/`; commands under `<leader>t`.
- **Utilities:** ripgrep for search/path completion, a Nerd Font for icons. The
  setup blocks install Universal Ctags for Tagbar; `ctags-universal` or `ctags`
  is discovered on PATH, or set `g:tagbar_ctags_bin` explicitly.

## Troubleshooting and checks

Open a source file and check `:checkhealth vim.lsp` and `:ConformInfo`:

| Filetype   | Attached servers          | Formatter                              |
| ---------- | ------------------------- | -------------------------------------- |
| Python     | `ty`, `ruff`              | `ruff_organize_imports`, `ruff_format` |
| Odin       | `ols`                     | `odinfmt`, with OLS fallback           |
| Elixir     | `elixirls`                | `mix`                                  |
| JSON/JSONC | `jsonls`                  | jsonls via LSP                         |
| Markdown   | `markdown_oxide`, `rumdl` | `oxfmt`                                |

For missing tools, inspect `:Mason` / `:MasonLog`, retry with
`:MasonInstall <package>`, then reopen the buffer. Use `:LspLog` for server
errors and `:OdinInfo` for Odin paths. Check `oxfmt --version` for standalone
Oxfmt. Native binaries must match your OS/CPU.

When upgrading, `:PlugUpdate nvim-lspconfig` adds newly supported servers.
Obsolete Mason packages can be removed with
`:MasonUninstall pyright jedi-language-server markdownlint-cli2 prettier`.

Tree-sitter supplies highlighting, indentation and folding for the supported
languages; files over 200 KiB are skipped. Folds start open: `zc` / `zo` close /
open one; `zM` / `zR` close / open all. For missing parsers, run
`:TSInstall <language>` (for example, `:TSInstall json`) and reopen the file.
Fold settings should be `foldmethod=expr` and
`foldexpr=v:lua.vim.treesitter.foldexpr()`.
