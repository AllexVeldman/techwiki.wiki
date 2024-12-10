# pretty-print a table
`:vim.pretty_print(<>)`

# Diff two files
open both files side-by-side (`C-w v`)
`:windo diffthis`

## 3-way merge
- `:Git` to open the git status.
- on the conflicted file, `dv` to open 3-way vertical diff.
- `]c` to jump through the changes
- on a conflict `d2o` to pick the left, `d3o` to pick th right.
- `Ctrl-w o` to close all other windows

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

# Find and replace one-by-one
- Search as normal (`/`, `n`)
- when on the instance you want to replace, 'cgn' to change the search result in visual mode.
- 'n' to go to the next hit
- '.' to repeat the edit

# Show current LSP capabilities
`:lua =vim.lsp.get_active_clients()[1].server_capabilities`

# Do math on a number
`qa"xywciw<C-R>=@x*0.8<CR><ESC>q`
- `qa` (optional) start recording macro `a`
- `"xyw` yank word into buffer `x`
- `ciw` change inner word
- `<C-R>=` Insert contents of register =, but the expression register is special in that you'll get prompted for an expression to insert.
- `@x*0.8<CR>` multiply buffer `x` by 0.8
- `<ESC>` exit insert mode
- `q` (optional) end macro

# Execute macro on multiple lines
https://stackoverflow.com/questions/390174/in-vim-how-do-i-apply-a-macro-to-a-set-of-lines

`:'<,'>norm! @a` Visual select lines, then `:norm! @a` to run macro in register `a` on all selected lines

# [LSP] C++
To make the [clangd](https://clangd.llvm.org/) LSP work I need to have the `compile_commands.json`.
In CMake this can be done as `cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=1`.

If the build dir is not `$SRC` or `$SRC/build`, symlink the output file to `$SRC`.
