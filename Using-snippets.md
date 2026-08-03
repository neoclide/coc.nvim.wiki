## Snippet support

The `snippets` module of coc.nvim can parse [VS Code snippets](https://code.visualstudio.com/docs/editor/userdefinedsnippets#_snippet-syntax) and [UltiSnips snippets](https://github.com/SirVer/ultisnips/blob/master/doc/UltiSnips.txt).

Most UltiSnips snippet features should work, except for `UltiSnips-snippet-actions` and some regex patterns that are not supported by JavaScript (including `(?x)`, `(?s)`, `\Z`, and `(?(id/name)yes-pattern|no-pattern)`, which are rarely used).

**Note**: coc.nvim itself doesn't come with any snippets or snippet engines. Language servers can provide completion items in snippet format, and if you want coc.nvim to load and expand snippets, it's recommended to use [coc-snippets](https://github.com/neoclide/coc-snippets).

There are also extensions like [coc-ultisnips](https://www.npmjs.com/package/coc-ultisnips) and [coc-neosnippet](https://www.npmjs.com/package/coc-neosnippet) that provide basic completion support for snippets only.

## Snippet completion

A completion item of snippet kind is shown with `~` appended to its label by default:

![snippet completion](https://user-images.githubusercontent.com/251450/42562999-b4eb9634-852f-11e8-9f61-bab2bc19db3f.png)

**Note:** when the snippet format of a completion item is set on completion resolve, you won't see `~`; this is a limitation of vim.

The snippet is designed to expand only when the completion is confirmed (`<C-y>` by default), so the user can decide whether to expand the snippet.

To make `<cr>` confirm completion, use this insert-mode mapping:

``` vim
inoremap <silent><expr> <cr> pumvisible() ? coc#_select_confirm() : 
                                           \"\<C-g>u\<CR>\<c-r>=coc#on_enter()\<CR>"
```
* `coc#_select_confirm()` helps select the first completion item when necessary and sends `<C-y>` to vim to confirm the completion.
* `\<C-g>u` is used to break the undo chain at the current position.
* `coc#on_enter()` notifies coc.nvim that you have pressed `<enter>`, so it can format your code on `<enter>`.

**Note:** some plugins are known to overwrite your `<CR>` mappings, so your custom key-mapping won't work. Check your `<CR>` mapping with `:verbose imap <CR>`.

A snippet session is cancelled under the following conditions:

* `InsertEnter` is triggered outside a snippet.
* A content change at the final placeholder.
* A content change is detected after the snippet.
* A content change in a snippet that doesn't occur at a placeholder.

You can nest snippets in an active snippet session, just like in VS Code and UltiSnips. An UltiSnips snippet can be nested inside a VS Code snippet and vice versa!

If you don't want to expand a snippet on completion, use `<C-n>` to insert the extracted text without confirming the completion, or check your language server's options to disable snippet completion items.

## Configure the snippet workflow

To navigate forward or backward between snippet placeholders, the default keymaps are `<C-j>` and `<C-k>` (added to the buffer keymaps when a snippet session is activated).

The global variables `g:coc_snippet_next` and `g:coc_snippet_prev` can be used to modify the keymaps.

To make snippet completion work just like in VS Code, install [coc-snippets](https://github.com/neoclide/coc-snippets), then create a keymap for `<tab>`:

``` vim
inoremap <silent><expr> <TAB>
      \ pumvisible() ? coc#_select_confirm() :
      \ coc#expandableOrJumpable() ? "\<C-r>=coc#rpc#request('doKeymap', ['snippets-expand-jump',''])\<CR>" :
      \ CheckBackSpace() ? "\<TAB>" :
      \ coc#refresh()

function! CheckBackSpace() abort
  let col = col('.') - 1
  return !col || getline('.')[col - 1]  =~# '\s'
endfunction

let g:coc_snippet_next = '<tab>'
```
to your `.vimrc` (or `init.vim` for Neovim).

Related configurations:

- `suggest.snippetIndicator`: indicator text for snippets shown in the completion menu; defaults to `~`.
- `suggest.preferCompleteThanJumpPlaceholder`: enable this when you want to use the same key to confirm completion and jump to placeholders; defaults to `false`.
- `snippet.statusText`: text shown in `statusline` to indicate that a snippet session is activated.
- `snippet.highlight`: when `true`, use the `CocSnippetVisual` highlight group to highlight placeholders with the same index as the current one.

## Using VS Code snippets from extensions

To load VS Code snippets, you need to install the [coc-snippets](https://github.com/neoclide/coc-snippets) extension.

Then install a VS Code snippets extension from GitHub:

```
:CocInstall https://github.com/andys8/vscode-jest-snippets
```

Open a file with a snippet-related filetype (for example, a `foo.js` file as `javascript`) and type some of the prefix characters.

<img width="724" alt="snippet appearing in completion menu" src="https://user-images.githubusercontent.com/251450/46127038-edadb280-c261-11e8-8e94-957b6d62c9a9.png">

**Tip**: VS Code snippets extensions can also be installed using plugin managers.
