# init.vim

Neovim IDE for Odin, Python, Elixir, Markdown, and configuration files:
LSP completion and navigation, diagnostics, format on save, Tree-sitter, FZF,
Git tools, and the Modus theme. The entire configuration lives in a portable
`init.vim`.

## Setup

Requires **Neovim 0.12+**, Git, curl, a C compiler, `tree-sitter-cli` 0.26.1+,
Node.js, and Python 3. Install the runtimes for the languages you use; Odin also
needs [OLS](https://github.com/DanielGavin/ols). Node.js runs Pyright and the
JSON/Markdown tools.

```sh
git clone https://github.com/ai-mindset/init.vim
cd init.vim
config_dir="${XDG_CONFIG_HOME:-$HOME/.config}/nvim"
mkdir -p "$config_dir"
[ ! -e "$config_dir/init.vim" ] || cp "$config_dir/init.vim" "$config_dir/init.vim.backup"
cp init.vim "$config_dir/init.vim"
nvim
```

Only `init.vim` needs to be copied; no installer or companion files are required.
To update, copy the latest `init.vim` to the same location and restart Neovim.
Plugins and Mason tools install automatically.
Retry plugins with `:PlugInstall`; inspect tools with `:Mason`.

## Daily use

`<leader>` is **Space**; `<localleader>` is **`,`**. Press Space and pause to
browse mappings. Supported files format on save; `:Format` formats manually.

| Keys | Action |
| ---- | ------ |
| `K` | Hover documentation; press again to focus |
| `gd` / `gr` | Definition / references |
| `<C-k>` in insert mode | Signature help |
| `[d` / `]d` | Previous / next diagnostic |
| `<leader>ca` / `<leader>rn` | Code action / rename |
| `<leader>==` | Format file or selection |
| `<leader>f` | Find files |
| `<leader>l` / `<leader>g` | Diagnostics / Git |
| `<leader>O` | Odin commands |
| `<leader>mr` / `<leader>mp` | Render Markdown / Marp preview |
| `<F8>` | Toggle Tagbar |

Python uses Ruff for linting/formatting; Elixir formats with `mix format`.
GitHub Actions workflows use `actionlint`.

CSV/TSV buffers have a **Space → C** menu: `Ct` toggles the aligned table view
and `Ci` shows table information. While the view is enabled, **Tab / Shift-Tab**
move between fields in normal and visual modes; `if` / `af` select a field
without / with its delimiter (`cif` edits a field, `vif` selects it).
Alignment is visual and does not add spaces to the file.

## Odin

OLS supplies language services and runs `odin check -vet` on save for compiler
errors, unused variables/imports, and shadowing. Tree-sitter supplies highlighting,
indentation, and folds.

Formatting uses `odinfmt`, with OLS as fallback. Build it with `./odinfmt.sh` in
the OLS repository; place it on PATH or beside `odin`. Settings come from the
nearest `odinfmt.json` above the file's directory.

Tools are discovered on PATH or beside the compiler under `~/.local/opt/odin*/`;
`ODIN_ROOT` also locates the compiler. Override paths before LSP setup with
`g:odin_executable`, `g:ols_executable`, or `g:odinfmt_executable`. Keep OLS's
bundled `builtin` folder beside it when provided.

`K` (Shift+K) requests OLS hover documentation. If OLS has not attached, it
reports that hover is unavailable. Check `:OdinInfo` for attachment and hover
support, then `:LspLog` for startup errors. An executable permission bit alone
does not mean a tool can run: `file /path/to/ols /path/to/odinfmt` should show
the architecture reported by `uname -m` (for example, x86-64 on x86_64 Linux).
If the tools are ARM aarch64 on an x86-64 machine, replace both with Linux
x86-64 builds, or build them using `./build.sh` and `./odinfmt.sh` in the
[OLS repository](https://github.com/DanielGavin/ols). Keep its `builtin` folder
with OLS, then restart Neovim. Hover shows signatures/types and available source
comments; symbols without documentation comments may only show a signature/type.

| Command / keys | Action |
| -------------- | ------ |
| `:OdinBuild` / `<leader>Ob` | Build current package |
| `:OdinRun` / `<leader>Or` | Build and run |
| `:OdinTest` / `<leader>Ot` | Run `@(test)` procedures |
| `:OdinCheck` / `<leader>Oc` | Type-check, including packages without `main` |
| `:OdinDebug` / `<leader>Od` | Build with debug info; start / continue debugger |
| `<leader>Op` / `<leader>Oq` | Toggle breakpoint / stop debugger |
| `<leader>On` / `<leader>Oi` / `<leader>Oo` | Step over / into / out |
| `<leader>Ov` / `<leader>Oe` | Inspect variables / toggle debug console |
| `<leader>Os` / `<leader>Oh` | Document symbols / toggle parameter hints |
| `:OdinInfo` / `<leader>OI` | Tool paths, OLS attachment, parser status |

Tasks save the current file and compile its **directory as a package**; save
other edited files first. Override the target with `:let b:odin_package = 'src'`
(project-relative or absolute). Working directory: nearest `ols.json` root,
otherwise Git root, otherwise file directory.

Commands accept compiler flags; run/test/debug accept program arguments after
`--`: `:OdinRun -collection:shared=./shared -- hello`.

Build/check errors go to quickfix (`:cnext` / `:cprevious`); run/test open a
terminal (`<C-\><C-n>` leaves terminal mode; Ctrl-C stops the program).
Mason installs CodeLLDB; retry with `:MasonInstall codelldb`. Debug builds use
`-debug -o:none` in Neovim's cache.

Configure collections, `checker_args`, and LSP profiles in
[`ols.json`](https://github.com/DanielGavin/ols#configuration), or editor defaults
via `g:odin_ols_options`. Compiler tasks take flags explicitly.

## Markdown and configuration files

Mason installs the tools automatically; Node.js must be available.

- **JSON/JSONC:** `jsonls` validates syntax and `$schema`; Prettier formats.
  The buffer filetype selects the parser, including JSONC stored in `.json` files.
- **Markdown:** `markdownlint-cli2` lints on open/save; Prettier formats;
  Markdown Oxide supplies language services. The nearest Markdown lint
  configuration above the file is used, even outside Neovim's working directory.
- **Other formats:** Prettier formats JSON5, YAML, and HTML; Taplo formats TOML.
  JSON5 has formatting only, without JSON/JSONC schema validation.

Formatting respects project Prettier settings and `.editorconfig`.
Tree-sitter highlighting and folding cover HTML, JavaScript/JSX, and TypeScript/TSX.
JS/TS language servers, linting, formatting, and custom Tagbar settings are
not configured.

## Optional tools

- **Notebooks:** IPython, tmux, Jupytext; Python cells use `# %%`.
- **Ollama:** `ollama pull mistral`; commands under `<leader>o`.
- **Marp:** Marp CLI for slide previews.
- **Speech:** Piper, an audio player, and `en_GB-alba-medium.onnx` in
  `~/.local/share/piper-voices/`; commands under `<leader>t`.
- **Utilities:** ripgrep, Universal Ctags, a Nerd Font.

## Troubleshooting and checks

Use `:checkhealth`, `:Mason`, `:ConformInfo`, or `:OdinInfo`.
For JSON/JSONC, `:checkhealth vim.lsp` should show `jsonls`, and
`:ConformInfo` should show Prettier. For Markdown, save a file to run
`markdownlint-cli2`; use a local `.markdownlint.json` to adjust its rules.

Tree-sitter folding supports Odin, TOML, Python, Elixir/EEx/HEEx, Markdown,
HTML, JavaScript/JSX, TypeScript/TSX, JSON/JSONC, YAML, and Vimscript. Files
larger than 200 KiB are skipped, and the relevant parser must be installed.
Folds start open: `zc` / `zo` close / open at the cursor;
`zM` / `zR` close / open all folds. For missing JSON folds, check
`:verbose setlocal foldmethod? foldexpr?`; these should show `expr` and
`v:lua.vim.treesitter.foldexpr()`. If the parser is missing, run `:TSInstall json`
and reopen the buffer after installation finishes.
