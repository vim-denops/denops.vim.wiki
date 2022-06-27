# Linux

## From vim/neovim

```vim
let g:denops_server_addr = '127.0.0.1:32123'
let s:denops_path = 'DENOPS_DIR_PATH' " If you use dein, you can get via `dein#get('denops.vim').path`
if has('nvim')
    call jobstart(
    \	'deno run -A --no-check ' . dein#get('denops.vim').path . '/denops/@denops-private/cli.ts',
    \	{'detach': v:true}
    \)
endif
```

# Mac OS

# Windows