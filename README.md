# Neovim Configuration

A modular **Neovim** configuration built with [lazy.nvim](https://github.com/folke/lazy.nvim).

## Requirements

- Neovim (recent build, this config uses `vim.uv` / `vim.loop`)
- Git

## Installation

Clone the repository into your Neovim config directory:

```sh
# On Unix/macOS
git clone <repo-url> ~/.config/nvim

# On Windows (PowerShell)
git clone <repo-url> $env:LOCALAPPDATA/nvim
```

Then open Neovim. [lazy.nvim](https://github.com/folke/lazy.nvim) bootstraps itself on the first run and installs all configured plugins.

## Structure

```
.
├── init.lua                  # Entry point
├── lazy-lock.json            # Pinned plugin versions (lazy.nvim lockfile)
└── lua/
    ├── config/
    │   └── lazy.lua          # lazy.nvim bootstrap & plugin import
    ├── plugins/              # One file per plugin/group of plugins
    │   ├── autopair.lua
    │   ├── fugitive.lua
    │   ├── harpoon.lua
    │   ├── lsp.lua
    │   ├── mason.lua
    │   ├── rose-pine.lua
    │   ├── telescope.lua
    │   ├── treesitter.lua
    │   └── undotree.lua
    └── taha/                 # Personal settings
        ├── init.lua          # Requires settings & keymaps
        ├── remap.lua         # Custom keymappings
        └── set.lua           # Vim options
```

## Colorscheme

- [rose-pine/neovim](https://github.com/rose-pine/neovim), using the `moon` variant.

## Leader Keys

- **Leader:** `Space`
- **Local leader:** `\`

These are set in `lua/config/lazy.lua` **before** lazy.nvim is loaded so mappings are correct, and also set in `lua/taha/remap.lua`.

## Key Mappings

### General

| Key          | Action                                              |
| ------------ | --------------------------------------------------- |
| `<leader>pv` | Open file explorer (`:Ex`)                          |
| `<leader>u`  | Toggle undotree                                     |
| `<leader>gs` | Open Git status (`:Git`) via vim-fugitive           |

### Telescope

| Key          | Action                                    |
| ------------ | ----------------------------------------- |
| `<leader>ff` | Find files                                |
| `<C-p>`      | Find Git files (`git_files`)              |
| `<leader>pws`| Grep word under cursor (`<cword>`)        |
| `<leader>pWs`| Grep WORD under cursor (`<cWORD>`)        |
| `<leader>fw` | Grep with prompt input                     |
| `<leader>vh` | Help tags                                  |

### Harpoon (v2)

| Key         | Action                    |
| ----------- | ------------------------- |
| `<leader>a` | Add file to list          |
| `<C-e>`     | Toggle quick menu         |
| `<C-h>`     | Select file 1             |
| `<C-t>`     | Select file 2             |
| `<C-n>`     | Select file 3             |
| `<C-s>`     | Select file 4             |

### Git (vim-fugitive)

| Key             | Action                                                |
| --------------- | ----------------------------------------------------- |
| `<leader>gs`    | Git status                                            |
| `gu`            | `diffget //2`                                         |
| `gh`            | `diffget //3`                                         |
| `<leader>p`     | `:Git push` (in fugitive buffers)                     |
| `<leader>P`     | `:Git pull --rebase` (in fugitive buffers)            |
| `<leader>t`     | `:Git push -u origin ` (in fugitive buffers)          |

### Completion (nvim-cmp)

| Key         | Action                |
| ----------- | --------------------- |
| `<C-p>`     | Select previous item  |
| `<C-n>`     | Select next item      |
| `<C-y>`     | Confirm selection     |
| `<C-Space>` | Trigger completion    |

### Tree-sitter Textobjects

| Key | Action                  |
| --- | ----------------------- |
| `af`| Select function (outer) |
| `if`| Select function (inner) |

## Vim Options

Configured in `lua/taha/set.lua`:

- `guicursor = ""` — use the default/terminal block cursor
- `number` and `relativenumber` — hybrid line numbers
- `tabstop`, `softtabstop`, `shiftwidth` = `4`, `expandtab` — spaces instead of tabs
- `smartindent`
- `wrap = false` — no line wrapping
- `swapfile = false`, `backup = false`
- `undofile = true` with `undodir = ~/.vim/undodir` — persistent undo
- `hlsearch = false`, `incsearch = true`
- `termguicolors`
- `scrolloff = 8`
- `signcolumn = "yes"`
- `isfname:append("@-@")` — allow `@` in file names
- `updatetime = 50` — faster swap/update triggers
- `colorcolumn = "80"`

## Plugins

| Plugin / Group         | Source                                                        | Notes                                                            |
| ---------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------- |
| Package manager        | [lazy.nvim](https://github.com/folke/lazy.nvim)               | Bootstraps itself in `lua/config/lazy.lua`                        |
| Colorscheme            | [rose-pine/neovim](https://github.com/rose-pine/neovim)       | `moon` variant                                                   |
| Fuzzy finder           | [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) | Pinned to tag `0.1.5`, custom tree-sitter preview highlighter |
| Syntax parsing         | [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) | Auto-installs a set of parsers, `:TSUpdate` build step    |
| Text objects           | [nvim-treesitter-textobjects](https://github.com/nvim-treesitter/nvim-treesitter-textobjects) | Function text objects `af`/`if`                    |
| File marking           | [harpoon](https://github.com/ThePrimeagen/harpoon)            | Uses the `harpoon2` branch                                       |
| Git integration        | [vim-fugitive](https://github.com/tpope/vim-fugitive)         | Git commands and buffer-local push/pull mappings                 |
| Undo tree              | [undotree](https://github.com/mbbill/undotree)                | Toggle with `<leader>u`                                          |
| Auto pairs             | [nvim-autopairs](https://github.com/windwp/nvim-autopairs)    | Integrates with nvim-cmp via `confirm_done`                      |
| LSP bootstrap          | [mason.nvim](https://github.com/williamboman/mason.nvim)      | Also declared in `lua/plugins/mason.lua`                         |
| LSP configuration      | [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)    | Sets up servers via mason-lspconfig handlers                    |
| LSP server mapping     | [mason-lspconfig.nvim](https://github.com/williamboman/mason-lspconfig.nvim) | Ensures and configures language servers                |
| Formatting             | [conform.nvim](https://github.com/stevearc/conform.nvim)      | Currently set up with empty `formatters_by_ft`                   |
| Completion             | [nvim-cmp](https://github.com/hrsh7th/nvim-cmp)               | Sources: nvim_lsp, luasnip, buffer, copilot (if available)      |
| CMP LSP source         | [cmp-nvim-lsp](https://github.com/hrsh7th/cmp-nvim-lsp)       |                                                                |
| CMP buffer source      | [cmp-buffer](https://github.com/hrsh7th/cmp-buffer)           |                                                                |
| CMP path source        | [cmp-path](https://github.com/hrsh7th/cmp-path)               |                                                                |
| CMP cmdline source     | [cmp-cmdline](https://github.com/hrsh7th/cmp-cmdline)         |                                                                |
| Snippets               | [LuaSnip](https://github.com/L3MON4D3/LuaSnip)                |                                                            |
| CMP LuaSnip source     | [cmp_luasnip](https://github.com/saadparwaiz1/cmp_luasnip)    |                                                            |
| LSP status             | [fidget.nvim](https://github.com/j-hui/fidget.nvim)           | LSP progress UI                                                 |

## Language Servers

Configured via `mason-lspconfig` in `lua/plugins/lsp.lua`.

**Ensured installed by default:**

- `lua_ls`
- `rust_analyzer`
- `vtsls`
- `tailwindcss`

**Special configurations:**

- **Zig (`zls`)**: custom root directory detection (`build.zig`, `zls.json`, `.git`) and Zig-specific settings such as inlay hints and snippets. `zig_fmt_parse_errors` and `zig_fmt_autosave` are both set to `0`.
- **lua_ls**: uses LuaJIT runtime, `vim` as a global, Neovim runtime files as the workspace library, and 2-space formatting.
- **tailwindcss**: overrides supported file types (HTML, CSS, SCSS, JavaScript/React, TypeScript/React, Vue, Svelte, Heex).

A default handler applies the shared LSP capabilities to all other servers.

## Diagnostics

Floating diagnostic windows are configured in `lua/plugins/lsp.lua` to be non-focusable, minimal, rounded, and always show the source.