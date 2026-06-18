My config: https://github.com/AllexVeldman/.workshop/tree/main/nvim/.config/nvim

# pretty-print a table
`:vim.pretty_print(<>)`

# Diff two files
open both files side-by-side (`C-w v`)
`:windo diffthis`

## 3-way merge
From cli:
- `git mergetool --tool nvimdiff`.
- `]c` to go to hunk.
- in the bottom window: `:diffget <buffer>` to apply one of the change, use tab to select one.
- `:wq` to write and exit, marks file as merged.
- `:cq` to abort merge tool.


# wrap/unwrap lines
`:set nowrap`

# refine search in telescope live_grep
When `live_grep`ing, `<C-space>` to fuzzy refine the results list.
This allows filtering down to specific files without figuring out how to pass `--glob` to ripgrep.

# plugin changed setting
To find what is changing a setting, run `:verbose set <setting>`.
This will show what last set the value, for example:

```
:verbose set conceallevel
conceallevel=2
      Last set from /usr/share/nvim/runtime/ftplugin/help.vim line 18
```

# Pass buffer to `jq` and replace with output
`:%! jq .`

# Pass selection to `jq` and show output
If the selection has surrounding content on the same line this seems to not work, in that case copy the content to a new line.
`:'<,'>w !jq '.'`

# Edit command (with keymaps) before executing
When running a command (`:` or `/`), you normally can't use regular keymaps.
To switch to a edit mode where you can, press `C-f`.

# Find and replace one-by-one
- Search as normal (`/`, `n`)
- when on the instance you want to replace, 'cgn' to change the search result in visual mode.
- 'n' to go to the next hit
- '.' to repeat the edit

## replace all
`:%s/pattern/replace/g`

### Make regex regex again
When searching, start the search with `\v` to use "very magic" mode.
https://neovim.io/doc/user/pattern.html#%2Fmagic

### Match `*` non-greedy
use `{-}` instead of `*` when using `\v`

# replace selection with evaluated result
This executes the selected text as lua and replaces it with the result
`c<C-r>=eval(@")<CR>`

# Macros
Macros start recording using `q<register>` and stop with another `q`.
To execute: `@<register>`, to repeat the last macro: `@@`.

## Surround visual selected text
- Select text to surround
- `qa` start recording macro `a`
- `c<prefix><C-R>"<suffix><Esc>`
- `q` stop recording

For example, to wrap selection in `$``$` when working on LaTex in github markdown:
```q1c$`<C-R>"`$<Esc>q```

### Same thing, as a keymap
This tends to work a little more stable than the macro version.

```vim.keymap.set('v', '4', 'c$`<C-r>"`$<Esc>', { desc = 'Wrap selection with $``$' })```

## Do math on a number
`qa"xywciw<C-R>=@x*0.8<CR><ESC>q`
- `qa` (optional) start recording macro `a`
- `"xyw` yank word into buffer `x`
- `ciw` change inner word
- `<C-R>=` Insert contents of register =, but the expression register is special in that you'll get prompted for an expression to insert.
- `@x*0.8<CR>` multiply buffer `x` by 0.8
- `<ESC>` exit insert mode
- `q` (optional) end macro

## Execute macro on multiple lines
https://stackoverflow.com/questions/390174/in-vim-how-do-i-apply-a-macro-to-a-set-of-lines

`:'<,'>norm! @a` Visual select lines, then `:norm! @a` to run macro in register `a` on all selected lines

# Edit macro
Macros are stored in registries, just like yanks.
So to edit one:
- open a temp buffer: `:enew`
- paste the macro in register `a`: `"ap`
- edit the macro
- yank the macro back into register `a`: `"ayy`

# Copy one register to another
`:let @a=@b`

# LSP

## Show current LSP capabilities
`:lua =vim.lsp.get_active_clients()[1].server_capabilities`

## C++
To make the [clangd](https://clangd.llvm.org/) LSP work I need to have the `compile_commands.json`.
In CMake this can be done as `cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=1`.

If the build dir is not `$SRC` or `$SRC/build`, symlink the output file to `$SRC`.

# Per-project settings
Neovim allows executing files in the cwd named `.nvim.lua` on startup.
This will run after normal init.

`vim.o.exrc = true`

Disable all-targets for rust-analyzer, for example when working on embedded projects.
```lua
local lspconfig = require('lspconfig')

local capabilities = lspconfig.rust_analyzer.manager.config.capabilities
-- Could be used to change existing settings instead of redefining them all like we do here
-- local existing_settings = lspconfig.rust_analyzer.manager.config.settings
local on_attach = lspconfig.rust_analyzer.manager.config.on_attach

-- Overrides any existing setup of rust-analyzer
lspconfig.rust_analyzer.setup {
  capabilities = capabilities,
  on_attach = on_attach,
  settings = {
    ["rust-analyzer"] = {
      cargo = {
        allTargets = false,
      }
    },
  }
}
```
Configure neotest-jest to match on a specific pattern
```lua
-- Configure neotest-jest to match on test.ts(x)
require("neotest").setup({
  adapters = {
    require('neotest-jest')({
      isTestFile = function(file_path)
        if not file_path then
          return false
        end
        -- The default only matches on files with extension, not "test.ts"
        if file_path:match("test.[jt]sx?$") then
          return true
        end
        if require("neotest-jest.jest-util").defaultIsTestFile(file_path) then
          return true
        end
        return false
      end
    }),
  },
})
```

# Show whitespace characters
- `:set list` enable list mode
- `:set listchars ` to change what to show, see `:h listchars`

# DAP
## Per-project debug configurations
nvim-dap loads configurations from `./.vscode/launch.json` when invoked with `dap.continue()`.
Format of this file and more info: `:help dap-configuration`

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "python",
      "name": "foo",
      "request": "launch",
      "args": [
        "--help"
      ],
      "justMyCode": false,
      "cwd": "${workspaceFolder}",
      "console": "integratedTerminal",
      "program": "foo.py"
    }
  ]
}
```

# Tree-sitter
ref: https://tree-sitter.github.io/tree-sitter/index.html

## Parsers
Neovim looks for parsers in [runtimepath](https://neovim.io/doc/user/options/#'runtimepath')`/parser/` for parser `.so` files.
generally on linux this would be `~/.local/share/nvim/site/parser/`, this is also where `nvim-treesitter` used to write the compiled parsers to, or `~/.config/nvim/parser/` if you have pre-compiled parsers.

Install 3rd-party parsers:
- git checkout parser repo in cache dir 
  `git clone --depth 1 --branch v0.24.2 https://github.com/tree-sitter/tree-sitter-rust.git`
- `tree-sitter build` into `parser/` directory `tree-sitter build -o "${XDG_DATA_HOME:-"$HOME/.local/share"}/nvim/site/parser/rust.so" tree-sitter-rust/`
- clean cache

## Queries
To use highlights from tree-sitter you'll need a `<config>/queries/<lang>/highlights.scm`.

To see what highlighting is applied: `:Inspect`, or `Inspect!` for more details.

To see the parsed tree: `InspectTree`.

# Telescope
pickers/fuzzy finders/preview

## List all available pickers
`:lua require('telescope.builtin').builtin()`