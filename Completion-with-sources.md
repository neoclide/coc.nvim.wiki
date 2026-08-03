## Highlights of coc.nvim's completion

* **Full LSP completion support**, especially snippet and `additionalTextEdit` features.
* **Completion resolving on completion item change**: completion items are resolved asynchronously as they change, and the detail and documentation are shown in a float window when possible.
* **Asynchronous and parallel completion requests**: unless you use vim sources, vim will never be blocked.
* **Incomplete and cancellation request support**: only incomplete completion requests are triggered when filtering completion items, and cancellation requests are sent to servers only when necessary.
* **Real-time buffer keywords**: buffer keywords are generated from only the changed lines on buffer change. In addition, the [Locality bonus](https://code.visualstudio.com/docs/editor/intellisense#_locality-bonus) feature from VSCode is enabled by default.
* **Filter completion items when possible**: when you fuzzy-filter completion items, coc.nvim filters them when possible, which makes it much faster.

## Trigger mode of completion

There are 3 different trigger modes:

* `always` (the default): triggers completion when a letter is inserted or when `triggerCharacters` (or a trigger pattern match) defined by the currently activated sources is found.
* `trigger`: only triggers completion when you type `triggerCharacters` (or a trigger pattern match) defined by the completion sources.
* `none`: disables automatic completion triggering; you will have to trigger completion manually.

Much of the completion behavior can be changed via [the configuration file](https://github.com/neoclide/coc.nvim/wiki/Using-the-configuration-file); check out `:h coc-config-suggest` for details.

## Limitation of coc.nvim's completion

There's no coc.nvim function that can be used as `omnifunc`, because it's not possible to support all LSP completion features with `omnifunc`.

For LSP features like `textEdit` and `additionalTextEdits` (mostly used by the automatic import feature) to work, you **have to** confirm the completion with `coc#pum#confirm()`.

Indenting with indent keys is blocked during completion to avoid unexpected indentation when selecting a completion item. To indent, use `coc#pum#confirm()` or `coc#pum#insert()` to finish the completion.

## Use `<cr>` to confirm completion

You have to remap `<cr>` to make it confirm completion.

``` vim
inoremap <expr> <cr> coc#pum#visible() ? coc#pum#confirm() : "\<CR>"
```

To make `<cr>` select the first completion item and confirm the completion when no item has been selected:

``` vim
inoremap <silent><expr> <cr> coc#pum#visible() ? coc#_select_confirm() : "\<C-g>u\<CR>"
```

**Note:** `\<C-g>u` is used to break the undo sequence.
   
To make coc.nvim format your code on `<cr>`:

``` vim
inoremap <silent><expr> <cr> coc#pum#visible() ? coc#_select_confirm() : "\<C-g>u\<CR>\<c-r>=coc#on_enter()\<CR>"
```

To confirm completion only when a completion item is selected, use `coc#pum#info()`:

```vim
inoremap <silent><expr> <cr> coc#pum#visible() && coc#pum#info()['index'] != -1 ? coc#pum#confirm() : "\<C-g>u\<CR>"
```

## Use `<Tab>` or a custom key to trigger completion

You can use `coc#refresh()` to trigger completion like this:

``` vim
" use <tab> to trigger completion and navigate to the next complete item
function! CheckBackspace() abort
  let col = col('.') - 1
  return !col || getline('.')[col - 1]  =~# '\s'
endfunction

inoremap <silent><expr> <Tab>
      \ coc#pum#visible() ? coc#pum#next(1) :
      \ CheckBackspace() ? "\<Tab>" :
      \ coc#refresh()
```

**Note:** `<tab>` could be remapped by another plugin. Use `:verbose imap <tab>` to check whether it's mapped as expected.

``` vim
" use <c-space> for trigger completion
inoremap <silent><expr> <c-space> coc#refresh()
" Use <C-@> on vim
inoremap <silent><expr> <c-@> coc#refresh()
```

## Use `<Tab>` and `<S-Tab>` to navigate the completion list

``` vim
inoremap <expr> <Tab> coc#pum#visible() ? coc#pum#next(1) : "\<Tab>"
inoremap <expr> <S-Tab> coc#pum#visible() ? coc#pum#prev(1) : "\<S-Tab>"
```

## Completion sources

Use the `:CocList sources` command to get the current completion source list.

### Bundled sources

Name         |Shortcut| Description                                             
------------ |--------| -------------                                           
`around`     |[A]     |Words of the current buffer.                                
`buffer`     |[B]     |Words of other open buffers.                           
`file`       |[F]     |Filename completion, auto-detected.  

### Configuring sources

You can configure completion sources with `coc-settings.json`:

* `"coc.source.{name}.enable"`: controls whether the source is enabled.
* `"coc.source.{name}.shortcut"`: the shortcut shown in the completion menu.
* `"coc.source.{name}.priority"`: priority of the source; lower-priority sources are sorted after higher-priority sources when they have the same score.
* `"coc.source.{name}.disableSyntaxes"`: syntax names used to disable the source for completion, e.g. `["comment", "string"]`.
* `"coc.source.around.firstMatch"`: filter completion items by strict first-letter match; defaults to `true`.
* `"coc.source.buffer.firstMatch"`: filter completion items by strict first-letter match; defaults to `true`.
* `"coc.source.buffer.ignoreGitignore"`: ignore git-ignored files for buffer words; defaults to `true`.
* `"coc.source.file.trimSameExts"`: filename extensions whose names are trimmed in file completion; defaults to `[".ts", ".js"]`.
* `"coc.source.file.ignoreHidden"`: ignore hidden files in completion; defaults to `true`.
* `coc.source.file.ignorePatterns`: patterns ignored by the matcher module; defaults to `[]`.


### More sources

- [coc-sources](https://github.com/neoclide/coc-sources): includes some common
  completion source extensions.
- [coc-neco](https://github.com/neoclide/coc-neco): viml completion support.
- [coc-snippets](https://github.com/neoclide/coc-snippets): snippet solution for coc.nvim.
- [coc-vimtex](https://github.com/neoclide/coc-vimtex): vimtex integration.
- [coc-neoinclude](https://github.com/jsfaint/coc-neoinclude): neoinclude
  integration.
- [coc-lbdbq](https://github.com/zidhuss/coc-lbdbq): email address completion.
- [coc-browser](https://github.com/voldikss/coc-browser): web browser word completion.
- [coc-github-users](https://github.com/cb372/coc-github-users): GitHub username completion.
- [coc-db](https://github.com/kristijanhusak/coc-db): Database completion.
- [sphinx.nvim](https://github.com/stsewd/sphinx.nvim): Source for Sphinx's cross-referencing roles.
