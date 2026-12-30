# nix-flakes-nixvim

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/Myxogastria0808/nix-flakes-nixvim)

A standalone Neovim distribution built entirely with [Nix Flakes](https://wiki.nixos.org/wiki/Flakes) and [NixVim](https://nix-community.github.io/nixvim/). All plugins, LSP servers, formatters, and keymaps are declared in Nix — no manual plugin manager or imperative configuration required.

![preview image](https://raw.githubusercontent.com/Myxogastria0808/nix-flakes-nixvim/refs/heads/main/assets/preview.png)

## Features

| Category           | Plugin                                                                                                                                                | Details                                                                                                                                                                                        |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Theme**          | [tokyonight.nvim](https://github.com/folke/tokyonight.nvim)                                                                                           | night style                                                                                                                                                                                    |
| **Dashboard**      | [alpha-nvim](https://github.com/goolord/alpha-nvim)                                                                                                   | Start screen with geometric ASCII art logo and Neovim version                                                                                                                                  |
| **File tree**      | [neo-tree.nvim](https://github.com/nvim-neo-tree/neo-tree.nvim)                                                                                       | Git status icons, auto-close on last window, follow current file; `open_files_do_not_replace_types` prevents neo-tree / quickfix / sagaoutline from being overwritten on file open             |
| **Icons**          | [nvim-web-devicons](https://github.com/nvim-tree/nvim-web-devicons)                                                                                   | Custom icons for `.lean` (∀), `lean-toolchain` (∃), `.typ` (𝐭), `.agda` (󱗆), `.mmd` (󰒪), `.dot` (󱁉), `.envrc/.bashrc/.zshrc` ($)                                                               |
| **Statusline**     | [lualine.nvim](https://github.com/nvim-lualine/lualine.nvim)                                                                                          | Components hidden when neo-tree is focused                                                                                                                                                     |
| **Buffer tabs**    | [bufferline.nvim](https://github.com/akinsho/bufferline.nvim)                                                                                         | Slant separator style with close icons                                                                                                                                                         |
| **Notifications**  | [nvim-notify](https://github.com/rcarriga/nvim-notify)                                                                                                | Fancy notification popups (ERROR / WARN / INFO) used as noice.nvim backend                                                                                                                     |
| **UI**             | [noice.nvim](https://github.com/folke/noice.nvim)                                                                                                     | Modern floating command line and notifications                                                                                                                                                 |
| **Indent**         | [indent-blankline.nvim](https://github.com/lukas-reineke/indent-blankline.nvim)                                                                       | Rainbow indent guide lines                                                                                                                                                                     |
| **Keybind help**   | [which-key.nvim](https://github.com/folke/which-key.nvim)                                                                                             | Keybinding popup on prefix key                                                                                                                                                                 |
| **Scrolling**      | [neoscroll.nvim](https://github.com/karb94/neoscroll.nvim)                                                                                            | Smooth scrolling for `C-u/d/f/b/e/y`, `zt/zz/zb`                                                                                                                                               |
| **Syntax**         | [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter)                                                                                 | 38-parser set — highlighting + indent                                                                                                                                                          |
| **LSP**            | nvim-lspconfig via NixVim                                                                                                                             | See [Language Support](#language-support)                                                                                                                                                      |
| **LSP UI**         | [lspsaga.nvim](https://github.com/nvimdev/lspsaga.nvim)                                                                                               | Rich float UI for hover, diagnostics, finder, rename, code action, outline, breadcrumbs, call hierarchy, float terminal                                                                        |
| **Completion**     | [nvim-cmp](https://github.com/hrsh7th/nvim-cmp)                                                                                                       | LSP, buffer word, and file path sources                                                                                                                                                        |
| **Formatting**     | [conform.nvim](https://github.com/stevearc/conform.nvim)                                                                                              | Format-on-save (2000 ms timeout); trailing newline enforced on every save — see [Language Support](#language-support)                                                                          |
| **Linting**        | [nvim-lint](https://github.com/mfussenegger/nvim-lint)                                                                                                | [actionlint](https://github.com/rhysd/actionlint) (GitHub Actions), [hadolint](https://github.com/hadolint/hadolint) (Dockerfile), [checkmake](https://github.com/mrtazz/checkmake) (Makefile) |
| **Git**            | [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim)                                                                                           | Added / modified / removed indicators in the sign column                                                                                                                                       |
| **AI**             | [copilot.lua](https://github.com/zbirenbaum/copilot.lua)                                                                                              | Auto-trigger inline suggestions                                                                                                                                                                |
| **Autopairs**      | [nvim-autopairs](https://github.com/windwp/nvim-autopairs)                                                                                            | Auto-close brackets and quotes                                                                                                                                                                 |
| **Emmet**          | [emmet-vim](https://github.com/mattn/emmet-vim)                                                                                                       | HTML/CSS abbreviation expansion (e.g. `!` → HTML boilerplate)                                                                                                                                  |
| **Comments**       | [Comment.nvim](https://github.com/numToStr/Comment.nvim) + [ts-context-commentstring](https://github.com/JoosepAlviste/nvim-ts-context-commentstring) | Context-aware commenting (JSX/TSX support)                                                                                                                                                     |
| **Terminal**       | [lspsaga.nvim](https://github.com/nvimdev/lspsaga.nvim) (`term_toggle`)                                                                               | Floating terminal toggle (via lspsaga)                                                                                                                                                         |
| **Preview**        | [markdown-preview.nvim](https://github.com/iamcco/markdown-preview.nvim), [typst-preview.nvim](https://github.com/chomosuke/typst-preview.nvim)       | Live Markdown + Mermaid preview in browser; live Typst preview in browser                                                                                                                      |
| **Image preview**  | [chafa](https://github.com/hpjansson/chafa) (`default` package) / [image.nvim](https://github.com/3rd/image.nvim) (`kitty` package)                   | `default`: AVIF/GIF/JPEG/JXL/PNG/QOI/SVG/TIFF/WebP/XWD images render as chafa character art in the buffer on open; `kitty`: real per-pixel previews via the Kitty Graphics Protocol — direct file opens plus inline images in Markdown/Typst/Neorg/AsciiDoc-reST/HTML/CSS documents |
| **Navigation**     | [jumpcursor.vim](https://github.com/skanehira/jumpcursor.vim)                                                                                         | Jump cursor to any location in the file                                                                                                                                                        |
| **Annotations**    | [todo-comments.nvim](https://github.com/folke/todo-comments.nvim)                                                                                     | Highlight `TODO`, `FIXME`, `HACK`, `WARN`, `NOTE`, `PERF`, `TEST` and aliases                                                                                                                  |
| **Undo history**   | [telescope-undo.nvim](https://github.com/debugloop/telescope-undo.nvim)                                                                               | Browse undo history in a floating window with live diff preview (`Alt+u`)                                                                                                                      |
| **Crash recovery** | Persistent undo (`undofile`)                                                                                                                          | Swap files disabled; undo history persists across sessions via `~/.local/state/nvim/undo/` — reopen a file and `:u` to restore previous states                                                 |

## Language Support

| Language            | LSP                             | Formatter                        | Treesitter | Notes                                                                                                                                                                                                                                                                            |
| ------------------- | ------------------------------- | -------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Nix                 | nil_ls                          | nixfmt                           | ✓          |                                                                                                                                                                                                                                                                                  |
| Markdown            | marksman                        | oxfmt                            | ✓          |                                                                                                                                                                                                                                                                                  |
| Shell (sh/bash/zsh) | bashls                          | shfmt                            | ✓          |                                                                                                                                                                                                                                                                                  |
| TypeScript          | ts_ls                           | oxfmt                            | ✓          |                                                                                                                                                                                                                                                                                  |
| JavaScript          | ts_ls                           | oxfmt                            | ✓          |                                                                                                                                                                                                                                                                                  |
| TSX / JSX           | ts_ls                           | oxfmt                            | ✓          | Context-aware commenting via ts-context-commentstring                                                                                                                                                                                                                            |
| Rust                | rust_analyzer                   | rustfmt                          | ✓          | cargo and rustc installed automatically by NixVim                                                                                                                                                                                                                                |
| Python              | basedpyright                    | ruff_format                      | ✓          |                                                                                                                                                                                                                                                                                  |
| Go                  | gopls                           | gofumpt                          | ✓          |                                                                                                                                                                                                                                                                                  |
| C                   | clangd                          | clang_format                     | ✓          |                                                                                                                                                                                                                                                                                  |
| Java                | jdtls                           | google-java-format               | ✓          |                                                                                                                                                                                                                                                                                  |
| Haskell             | hls                             | fourmolu                         | ✓          | GHC installed automatically by NixVim                                                                                                                                                                                                                                            |
| OCaml               | ocamllsp                        | ocamlformat                      | ✓          | Requires `.ocamlformat` file in project root (empty file is fine)                                                                                                                                                                                                                |
| Typst               | tinymist                        | typstyle                         | ✓          | Live browser preview via [typst-preview.nvim](https://github.com/chomosuke/typst-preview.nvim)                                                                                                                                                                                   |
| HTML                | html                            | oxfmt                            | ✓          |                                                                                                                                                                                                                                                                                  |
| CSS                 | cssls                           | oxfmt                            | ✓          |                                                                                                                                                                                                                                                                                  |
| JSON                | jsonls                          | oxfmt                            | ✓          |                                                                                                                                                                                                                                                                                  |
| YAML                | yamlls                          | oxfmt                            | ✓          | GitHub Actions schema auto-applied to `.github/workflows/*.yml`                                                                                                                                                                                                                  |
| TOML                | taplo                           | taplo                            | ✓          |                                                                                                                                                                                                                                                                                  |
| Elm                 | elmls                           | elm_format                       | ✓          |                                                                                                                                                                                                                                                                                  |
| R                   | r_language_server               | air                              | ✓          | **External dependency**: requires R with `languageserver` installed in the project flake                                                                                                                                                                                         |
| Julia               | julials                         | LSP fallback                     | ✓          | **External dependency**: requires Julia with `LanguageServer.jl` installed in the Julia environment                                                                                                                                                                              |
| GitHub Actions      | yamlls (schema)                 | oxfmt                            | —          | [actionlint](https://github.com/rhysd/actionlint) linter enabled for `.github/workflows/`                                                                                                                                                                                        |
| Lean 4              | lean.nvim                       | —                                | —          | Dedicated plugin with interactive infoview panel; nvim-treesitter has no Lean grammar (lean.nvim handles its own syntax support)                                                                                                                                                 |
| MDX                 | mdx_analyzer                    | oxfmt                            | ✓          | Custom-built LSP from npm tarball ([mdx-analyzer](https://github.com/mdx-js/mdx-analyzer)); custom-built treesitter grammar from [srazzak/tree-sitter-mdx](https://github.com/srazzak/tree-sitter-mdx)                                                                           |
| LaTeX               | texlab                          | latexindent                      | ✓          | Full TeX Live distribution (`texliveFull`); build to PDF via `Space b` (`latexmk -lualatex`, Japanese support)                                                                                                                                                                   |
| Astro               | astro                           | prettier                         | ✓          |                                                                                                                                                                                                                                                                                  |
| Dockerfile          | dockerls                        | dockerls (LSP fallback, limited) | ✓          | conform has no Dockerfile formatter; `lsp_format = "fallback"` delegates to dockerls's built-in formatting (limited capability). [hadolint](https://github.com/hadolint/hadolint) linter enabled                                                                                 |
| Docker Compose      | docker_compose_language_service | oxfmt                            | ✓          | `docker-compose.yml` is detected as `yaml` filetype; Treesitter `yaml` grammar applies (no dedicated docker-compose grammar). conform's `yaml = ["oxfmt"]` applies for formatting                                                                                                |
| Makefile            | autotools_ls                    | bake (mbake)                     | ✓          | [checkmake](https://github.com/mrtazz/checkmake) linter enabled                                                                                                                                                                                                                  |
| Agda                | cornelis                        | —                                | ✓          | Interactive development via [cornelis](https://github.com/isovector/cornelis); no LSP — communicates with Agda directly. Keymaps use `a` prefix (see [Agda keybindings](#agda-cornelis))                                                                                         |
| Mermaid             | —                               | mermaidfmt                       | ✓          | `.mmd` filetype registered; no Mermaid LSP exists. [mermaid-formatter](https://github.com/chenyanchen/mermaid-formatter) built from npm tarball via `stdenv.mkDerivation`                                                                                                        |
| Graphviz DOT        | dotls                           | dot_canon (graphviz)             | ✓          | `.dot` filetype; `dot -Tcanon` reformats to canonical DOT syntax. [dot-language-server](https://github.com/nikeee/dot-language-server) for diagnostics and completions.                                                                                                          |
| Assembly (GAS/NASM) | asm_lsp                         | —                                | ✓          | `asm` + `nasm` grammars. No formatter: [klauspost/asmfmt](https://github.com/klauspost/asmfmt) is Go Assembly only; [HSMF/asmfmt](https://github.com/HSMF/asmfmt) is NASM only and not registered in conform.nvim. No general-purpose GAS/NASM formatter exists in conform.nvim. |

> [!NOTE]
> **Trailing newline enforcement** — On every save, a `BufWritePre` autocmd (registered in `config/libs/language/format.nix`) runs after conform.nvim and ensures the buffer ends with exactly one newline:
>
> 1. Any consecutive blank lines at the end of the file are collapsed down to one.
> 2. If the last line is non-empty, a blank line is appended so the file always terminates with `\n`.
>
> This applies to every filetype, regardless of whether a formatter is configured.

## Key Bindings

> [!NOTE]
> `<leader>` and `<LocalLeader>` are both set to `Space`.

### General

| Key               | Mode                                | Action                                         |
| ----------------- | ----------------------------------- | ---------------------------------------------- |
| `u`               | Normal                              | Undo (persists across sessions via `undofile`) |
| `Ctrl+R`          | Normal                              | Redo (persists across sessions via `undofile`) |
| `Alt+u`           | Normal                              | Open undo history (telescope floating window)  |
| `Ctrl+S`          | Normal / Insert / Visual            | Save file                                      |
| `Alt+L`           | Normal / Insert / Visual            | Toggle line wrap                               |
| `Alt+W`           | Normal / Insert / Visual            | Show word/char count popup                     |
| `gx`              | Normal                              | Open URL under cursor in browser               |
| `Ctrl+Left Click` | Normal / Insert / Visual / Terminal | Open URL under cursor in browser               |

> [!NOTE]
> `clipboard = "unnamedplus"` is set, so yank (`y`), delete (`d`), change (`c`), cut (`x`), and substitute (`s`) operations are automatically synced to the system clipboard.

> [!NOTE]
> ctags is explicitly disabled (`tags = ""`).

> [!NOTE]
> Mouse support is enabled for all modes (`mouse = "a"`).

### Undo History (telescope-undo.nvim)

Press `Alt+u` to open the undo history browser. The right pane shows a diff preview of each state.

#### Inside the telescope window (Insert mode)

| Key                      | Action                             |
| ------------------------ | ---------------------------------- |
| `Ctrl+N` / `Ctrl+P`      | Navigate undo states up / down     |
| `Enter`                  | Yank additions from selected state |
| `Shift+Enter` / `Ctrl+Y` | Yank deletions from selected state |
| `Ctrl+Enter` / `Ctrl+R`  | Restore buffer to selected state   |
| `Esc`                    | Close the window                   |

#### Inside the telescope window (Normal mode)

| Key       | Action                             |
| --------- | ---------------------------------- |
| `j` / `k` | Navigate undo states up / down     |
| `y`       | Yank additions from selected state |
| `Y`       | Yank deletions from selected state |
| `u`       | Restore buffer to selected state   |
| `Esc`     | Close the window                   |

### Notifications (nvim-notify)

| Key     | Mode                                          | Action                            |
| ------- | --------------------------------------------- | --------------------------------- |
| `Alt+Q` | Normal / Insert / Visual / Terminal / Command | Dismiss all visible notifications |

### File Tree (neo-tree)

| Key       | Mode   | Action          |
| --------- | ------ | --------------- |
| `Space e` | Normal | Toggle neo-tree |

> [!NOTE]
> **`nvim .` — how "Press any key to continue" is suppressed**
>
> Running `nvim <directory>` without netrw would normally trigger a hit-enter prompt:
>
> 1. **netrw disabled** (`loaded_netrw = 1`): without this, netrw itself produces the prompt when it opens a directory buffer. Disabling it removes netrw's interference.
> 2. **Without netrw**, Neovim has no directory handler. It falls back to reading the directory path as a regular file, which generates error messages. In Neovim ≥ 0.12.2 the `msg_show.return_prompt` UI event was removed, so noice can no longer auto-dismiss the resulting hit-enter prompt.
> 3. **Two-phase guard** (`config/libs/ui/tree.nix`): `argv()` is scanned for directory arguments at `init.lua` time (Phase 1), and each pre-created buffer is immediately marked `buftype=nofile` to block the file-read that generates the error messages. `:argdelete` is intentionally deferred to a `VimEnter` autocmd (Phase 2) so that alpha-nvim's earlier `VimEnter` still sees `argc() > 0` and skips the startup dashboard — preventing a brief flash of the dashboard before neo-tree opens. Once the deferred `VimEnter` fires, `:argdelete` is called for each directory, and if all arguments were directories Neovim `cd`s into the first one and opens neo-tree.
>
> The guard also fixed a secondary bug: `pkgs.vimPlugins.cornelis` ships no Lua module, so `require("cornelis")` in `config/libs/language/lsp.nix` was an uncaught error that terminated `init.lua` before the guard code could run. Wrapping it in `pcall` ensures `init.lua` always executes completely.

### Buffer (bufferline.nvim)

| Key     | Mode                     | Action                |
| ------- | ------------------------ | --------------------- |
| `Alt+]` | Normal / Insert / Visual | Next buffer           |
| `Alt+[` | Normal / Insert / Visual | Previous buffer       |
| `Alt+d` | Normal                   | Close (delete) buffer |

### Completion (nvim-cmp)

| Key      | Mode   | Action                                         |
| -------- | ------ | ---------------------------------------------- |
| `Ctrl+n` | Insert | Select next completion item                    |
| `Ctrl+p` | Insert | Select previous completion item                |
| `Enter`  | Insert | Confirm selected item (no-op if none selected) |

### Comment (Comment.nvim)

| Key      | Mode            | Action                              |
| -------- | --------------- | ----------------------------------- |
| `Ctrl+/` | Normal / Insert | Toggle line comment on current line |
| `Ctrl+/` | Visual          | Toggle line comment on selection    |

### Copilot

| Key               | Mode   | Action                                           |
| ----------------- | ------ | ------------------------------------------------ |
| `Tab`             | Insert | Accept Copilot suggestion (fallback: insert tab) |
| `Alt+]` / `Alt+[` | Insert | Next / Previous suggestion                       |
| `Ctrl+]`          | Insert | Dismiss suggestion                               |

### Emmet (emmet-vim)

| Key     | Mode   | Action                    |
| ------- | ------ | ------------------------- |
| `Alt+z` | Insert | Expand Emmet abbreviation |

#### Usage

Type an abbreviation in insert mode, then press `Alt+z` to expand it.

**Custom snippet — HTML boilerplate (`!`)**

```
! → Alt+z
```

Expands to:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
    |
  </body>
</html>
```

(`|` is the cursor position after expansion.)

**Standard Emmet abbreviations**

| Abbreviation      | Expands to                             |
| ----------------- | -------------------------------------- |
| `div`             | `<div></div>`                          |
| `div.container`   | `<div class="container"></div>`        |
| `div#app`         | `<div id="app"></div>`                 |
| `ul>li*3`         | `<ul>` with three `<li></li>` children |
| `a[href="#"]`     | `<a href="#"></a>`                     |
| `p>{Hello }+span` | `<p>Hello <span></span></p>`           |
| `input:text`      | `<input type="text">`                  |

#### Configuration notes (why it works this way)

emmet-vim's default design uses a **leader key** (e.g. `Ctrl+Y`) followed by a suffix (`,` to expand, `;` for word-expand, `u` to update tag, etc.), creating a family of insert-mode mappings all starting with that prefix.

This causes a problem: as soon as any key is bound as a leader, Neovim enters "wait for the next key" state whenever that leader is pressed in insert mode — even if you only want to use the key for something else. Setting `Ctrl+Y` as the leader, for example, would block neoscroll from using it.

To avoid this, the leader key is set to `<Plug>(emmet-leader)`. `<Plug>` sequences cannot be triggered directly from the keyboard, so all of emmet's built-in leader-based mappings become unreachable. A single explicit keymap (`Alt+z` → `<Plug>(emmet-expand-abbr)`) is then added to expose only the abbreviation expansion action.

Additionally, the bundled `emmet_utils.lua` requires `nvim-treesitter.ts_utils`, a module removed in nvim-treesitter v1. This is patched at startup by overriding `package.loaded["emmet_utils"]` with an equivalent implementation using the current `vim.treesitter.get_node()` API.

### Navigation

| Key     | Mode   | Action                      |
| ------- | ------ | --------------------------- |
| `Alt+j` | Normal | Jump cursor to any location |

### LSP UI (lspsaga.nvim)

| Key     | Mode              | Action                                              |
| ------- | ----------------- | --------------------------------------------------- |
| `K`     | Normal            | Hover documentation (press `K` again to scroll)     |
| `Alt+f` | Normal            | Finder — references / definitions / implementations |
| `gp`    | Normal            | Peek definition (float, no jump)                    |
| `gd`    | Normal            | Go to definition                                    |
| `gP`    | Normal            | Peek type definition (float, no jump)               |
| `gT`    | Normal            | Go to type definition                               |
| `Alt+r` | Normal            | Rename symbol project-wide                          |
| `Alt+a` | Normal / Visual   | Code action with live preview                       |
| `Alt+e` | Normal            | Show line diagnostics                               |
| `Alt+E` | Normal            | Show cursor diagnostics                             |
| `]d`    | Normal            | Jump to next diagnostic                             |
| `[d`    | Normal            | Jump to previous diagnostic                         |
| `Alt+O` | Normal            | Toggle symbol outline panel                         |
| `Alt+i` | Normal            | Show incoming call hierarchy                        |
| `Alt+o` | Normal            | Show outgoing call hierarchy                        |
| `gi`    | Normal            | Show implementations                                |
| `Alt+t` | Normal / Terminal | Toggle floating terminal                            |

> [!NOTE]
> Inside any lspsaga float window: `Ctrl+f` / `Ctrl+b` to scroll down / up.

### Terminal (lspsaga.nvim)

| Key     | Mode              | Action                   |
| ------- | ----------------- | ------------------------ |
| `Alt+t` | Normal / Terminal | Toggle floating terminal |

### Preview (markdown-preview.nvim / typst-preview.nvim)

| Key     | Mode   | Action                             |
| ------- | ------ | ---------------------------------- |
| `Alt+m` | Normal | Toggle Markdown preview in browser |
| `Alt+p` | Normal | Toggle Typst preview in browser    |

### LaTeX

| Key       | Mode   | Action                                   |
| --------- | ------ | ---------------------------------------- |
| `Space b` | Normal | Build LaTeX to PDF (`latexmk -lualatex`) |

### Lean (active in `.lean` buffers, `Space` = LocalLeader)

| Key         | Mode   | Action                                    |
| ----------- | ------ | ----------------------------------------- |
| `Space i`   | Normal | Toggle infoview                           |
| `Space p`   | Normal | Pause infoview                            |
| `Space r`   | Normal | Restart Lean server                       |
| `Space v`   | Normal | Configure infoview options                |
| `Space x`   | Normal | Place infoview pin                        |
| `Space c`   | Normal | Clear all infoview pins                   |
| `Space dx`  | Normal | Place infoview diff pin                   |
| `Space dc`  | Normal | Clear infoview diff pin                   |
| `Space dd`  | Normal | Toggle auto diff pin mode                 |
| `Space dt`  | Normal | Toggle auto diff pin (keep diff pin)      |
| `Space Tab` | Normal | Jump between lean file and infoview       |
| `Space \`   | Normal | Show abbreviation for symbol under cursor |

### Lean Infoview

| Key           | Action                             |
| ------------- | ---------------------------------- |
| `Enter` / `K` | Click a widget or interactive area |
| `gK`          | Select a widget (shift+click)      |
| `Tab` / `J`   | Jump into a tooltip                |
| `Shift+Tab`   | Jump out of a tooltip              |
| `Esc` / `C`   | Clear all open tooltips            |
| `gd`          | Go to definition                   |
| `gD`          | Go to declaration                  |
| `gy`          | Go to type                         |

### Agda (cornelis)

Active in `.agda` buffers. Keymaps use `a` prefix: `a` + lspsaga-style key for LSP-equivalent features, `a` + mnemonic for cornelis-specific features.

| Key   | Mode   | Action                                 |
| ----- | ------ | -------------------------------------- |
| `aK`  | Normal | Show type context (≈ lspsaga `K`)      |
| `agd` | Normal | Go to definition (≈ lspsaga `gd`)      |
| `a]d` | Normal | Jump to next goal (≈ lspsaga `]d`)     |
| `a[d` | Normal | Jump to previous goal (≈ lspsaga `[d`) |
| `al`  | Normal | Load / type-check file                 |
| `ar`  | Normal | Refine hole                            |
| `ac`  | Normal | Case split                             |
| `aa`  | Normal | Auto-solve hole                        |
| `aG`  | Normal | Give solution to hole                  |
| `a.`  | Normal | Infer type                             |
| `an`  | Normal | Normalize expression                   |

## Neo-tree Git Status Symbols

| Symbol | Meaning   |
| ------ | --------- |
| `+`    | Added     |
| `~`    | Modified  |
| `✘`    | Deleted   |
| `»`    | Renamed   |
| `?`    | Untracked |
| `◌`    | Ignored   |
| `-`    | Unstaged  |
| `✓`    | Staged    |
| `!`    | Conflict  |
| `⇡`    | Ahead     |
| `⇣`    | Behind    |
| `⇕`    | Diverged  |
| `$`    | Stashed   |

## Prerequisites

- [Nix](https://nixos.org/download/) with [flakes enabled](https://wiki.nixos.org/wiki/Flakes#Enable_flakes_permanently)
- Supported platforms: `x86_64-linux` (manually verified), `aarch64-darwin` / `x86_64-darwin` (declared but unverified — no macOS machine available for testing)
- A **Nerd Font** installed and set as your terminal emulator's font (e.g. [JetBrains Mono Nerd Font](https://www.nerdfonts.com/))
  - Required for icons in the statusline (lualine), file tree (neo-tree), diagnostics, and other UI components
  - Without a Nerd Font, those glyphs will render as broken or missing characters
  - Install via NixOS: `fonts.packages = [ pkgs.nerd-fonts.jetbrains-mono ];`
  - Install via Home Manager: `home.packages = [ pkgs.nerd-fonts.jetbrains-mono ];`

## Setup

### Standalone usage

```bash
# Build the package
nix build github:Myxogastria0808/nix-flakes-nixvim#default

# Or run directly without installing
nix run github:Myxogastria0808/nix-flakes-nixvim#default
```

> [!NOTE]
> Two package variants are published: `default` (works in any terminal; image
> files preview as `chafa` character art) and `kitty` (for terminals that
> speak the Kitty Graphics Protocol — kitty, WezTerm, ghostty — where image
> files, and images referenced from Markdown/Typst/Neorg/AsciiDoc-reST/HTML/CSS,
> preview as real pixel graphics instead). Swap `#default` for `#kitty` above
> to use it.

### Local development

```bash
git clone https://github.com/Myxogastria0808/nix-flakes-nixvim.git
cd nix-flakes-nixvim

# Build and run
nix run .#default   # or .#kitty, see the note above

# Or enter a dev shell that includes the built Neovim
nix develop          # or `nix develop .#kitty`
```

If you have [direnv](https://direnv.net/) installed, simply run `direnv allow` and the dev shell will be loaded automatically.

### Using this config from another flake

You can consume this Neovim package as an input in your own `flake.nix`.
There are three typical patterns depending on how you manage your system.

#### Choosing a package variant

Every pattern below references `nixvim-config.packages.${system}.default`.
Swap `.default` for `.kitty` to get the other variant instead — both are
plain flake output attributes, selected the same way you'd select any other
package:

```nix
# default — works in any terminal; images preview as chafa character art
nixvim-config.packages.${system}.default

# kitty — for terminals that speak the Kitty Graphics Protocol
# (kitty, WezTerm, ghostty); images preview as real per-pixel graphics
nixvim-config.packages.${system}.kitty
```

> [!IMPORTANT]
> A Nerd Font must be installed separately on each host that uses this config.
> The Neovim package itself does not carry fonts.

#### Standalone devShell

Add the Neovim package to a development shell.
Useful for per-project environments or quick experimentation.

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    nixvim-config.url = "github:Myxogastria0808/nix-flakes-nixvim";
  };

  outputs =
    { nixpkgs, nixvim-config, ... }:
    let
      system = "x86_64-linux";
      pkgs = nixpkgs.legacyPackages.${system};
    in
    {
      devShells.${system}.default = pkgs.mkShell {
        packages = [
          nixvim-config.packages.${system}.default
          # or nixvim-config.packages.${system}.kitty — see "Choosing a package variant" above
        ];
      };
    };
}
```

Install the Nerd Font on your NixOS host separately:

```nix
# In your NixOS configuration.nix (or equivalent module)
fonts.packages = [ pkgs.nerd-fonts.jetbrains-mono ];
```

#### Home Manager

Add the Neovim package and Nerd Font to your Home Manager configuration.

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    home-manager = {
      url = "github:nix-community/home-manager";
      inputs.nixpkgs.follows = "nixpkgs";
    };
    nixvim-config.url = "github:Myxogastria0808/nix-flakes-nixvim";
  };

  outputs =
    { nixpkgs, home-manager, nixvim-config, ... }:
    {
      homeConfigurations."your-username" = home-manager.lib.homeManagerConfiguration {
        pkgs = nixpkgs.legacyPackages."x86_64-linux";
        modules = [
          (
            { pkgs, ... }:
            {
              home.packages = [
                nixvim-config.packages."x86_64-linux".default
                # or nixvim-config.packages."x86_64-linux".kitty — see "Choosing a package variant" above
                pkgs.nerd-fonts.jetbrains-mono # required for icons
              ];
              # Required to make user-installed fonts discoverable
              fonts.fontconfig.enable = true;
            }
          )
        ];
      };
    };
}
```

#### NixOS Module

Add the Neovim package to `environment.systemPackages` and the Nerd Font to `fonts.packages` in your NixOS configuration.

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    nixvim-config.url = "github:Myxogastria0808/nix-flakes-nixvim";
  };

  outputs =
    { nixpkgs, nixvim-config, ... }:
    {
      nixosConfigurations.your-hostname = nixpkgs.lib.nixosSystem {
        system = "x86_64-linux";
        modules = [
          (
            { pkgs, ... }:
            {
              environment.systemPackages = [
                nixvim-config.packages."x86_64-linux".default
                # or nixvim-config.packages."x86_64-linux".kitty — see "Choosing a package variant" above
              ];
              fonts.packages = [
                pkgs.nerd-fonts.jetbrains-mono # required for icons
              ];
            }
          )
          # ... your other modules (hardware-configuration.nix, etc.)
        ];
      };
    };
}
```

### Copilot authentication

If you want to use GitHub Copilot, run `:Copilot auth` inside Neovim after the first launch.

## Project Structure

```
.
├── flake.nix                        # Flake definition (packages & devShell)
├── flake.lock
├── config/
│   ├── base.nix                     # Shared root module — imports all modules below except image preview
│   ├── default.nix                  # Root module for the `default` package — base.nix + image-chafa.nix
│   ├── kitty.nix                    # Root module for the `kitty` package — base.nix + image-kitty.nix
│   └── libs/
│       ├── ui/
│       │   ├── theme.nix            # Colorscheme (tokyonight)
│       │   ├── dashboard.nix        # Start screen (alpha-nvim)
│       │   ├── tree.nix             # Neo-tree + web-devicons
│       │   ├── status-bar.nix       # Statusline (lualine)
│       │   ├── tab.nix              # Buffer tabs (bufferline)
│       │   ├── gitsigns.nix         # Git gutter signs
│       │   ├── notify.nix           # nvim-notify + noice.nvim (notification routing)
│       │   ├── utils.nix            # swapfile off + undofile on / telescope + telescope-undo / indent-blankline / which-key / neoscroll / todo-comments
│       │   ├── image-chafa.nix      # Image preview via chafa character art (`default` package)
│       │   └── image-kitty.nix      # Image preview via Kitty Graphics Protocol (`kitty` package)
│       ├── language/
│       │   ├── lsp.nix              # LSP servers (28 languages) + lean.nvim + cornelis (Agda)
│       │   ├── lspsaga.nix          # lspsaga.nvim (rich LSP UI + float terminal)
│       │   ├── format.nix           # conform.nvim (format-on-save) + nvim-lint + mermaid-formatter
│       │   └── treesitter.nix       # Syntax highlighting (nvim-treesitter, 38 parsers)
│       └── action/
│           ├── copilot.nix          # GitHub Copilot
│           ├── completion.nix       # nvim-cmp + LSP / buffer / path sources
│           ├── commentout.nix       # Comment.nvim + ts-context-commentstring
│           ├── emmet.nix            # Emmet abbreviation expansion (emmet-vim)
│           ├── utils.nix            # autopairs / jumpcursor / markdown-preview / typst-preview / LaTeX build
│           └── keymaps.nix          # Global keymaps and leader key
├── .envrc                           # direnv integration
└── .gitignore
```

## References

- [NixVim Documentation](https://nix-community.github.io/nixvim/)
- [NixVim GitHub Repository](https://github.com/nix-community/nixvim)
- [NixVim Standalone Installation Guide](https://nix-community.github.io/nixvim/user-guide/install.html#standalone-usage)
- [Nix Flakes - NixOS Wiki](https://wiki.nixos.org/wiki/Flakes)

## DeepWiki

> [!WARNING]
> The accuracy of the contents of generated deepwiki has not been verified by me.
>
> I recommend that you look at this [README](https://github.com/Myxogastria0808/nix-flakes-nixvim/blob/main/README.md).

https://deepwiki.com/Myxogastria0808/nix-flakes-nixvim/
