coc list was created to make working with lists of things easier and more convenient, e.g. locations and extensions.

coc list is inspired by [denite.nvim](https://github.com/Shougo/denite.nvim) and is faster.

## List features

- **Insert mode and normal mode**: use insert mode for filtering and normal mode for everything else.
- **Actions for items**: each list provides different actions. You can create keymaps for them and press `<tab>` to run an action.
- **Multiple selection**: you can make multiple selections in different ways:
  - Press `<space>` to toggle the selection of an item.
  - Drag your mouse to select items.
  - In normal mode, select lines with visual mode, then press `<space>` to toggle the selection.
- **Commands** for the previous list:
   - `:CocListResume` reopens the last list and restores the window and cursor position.
   - `:CocNext` runs the default action on the next item.
   - `:CocPrev` runs the default action on the previous item.
- **Different match modes**: coc uses fuzzy match by default, but you can switch to strict match or regex match with `<c-s>`.
- **Interactive mode**: use `--interactive` with the `:CocList` command to start the list in interactive mode. When activated, all items are fetched on input change, and the list is sorted and filtered by the list implementation.
  - Some sources, like `symbols` (which uses the workspace symbols feature of the language server), only work in interactive mode.
  - Interactive mode is only available when the list supports it.
- **Default key-mappings**: check out `:h coc-list-mappings` for the defaults. You can override them with the `"list.normalMappings"` and `"list.insertMappings"` configuration options.
- **Auto preview feature**: the preview window is adjusted when the cursor moves in the list window.
    ![2019-01-25 00_10_59](https://user-images.githubusercontent.com/251450/51693855-af22db80-203a-11e9-9bfe-a62cc49df23f.gif)

- **Number select feature**: add `--number-select` to the `:CocList` command, then type a line number in insert mode to run the default action on the item at that line (`0` selects the 10th line).
- **Parse ANSI from item labels**: lists can pass labels containing ANSI codes, and the colors are parsed and highlighted as expected.

    <img width="747" alt="coc-lists demo" src="https://user-images.githubusercontent.com/251450/51694446-ca421b00-203b-11e9-9ee6-bd0259252f48.png">
    
    _Using highlighted output from ripgrep_

- **Mouse support**: you can click to move the cursor, double-click to select an item and run the default action, or drag to select multiple items.

- **Advanced fuzzy score**: for items with a location, matching a filename gives a higher score, and the beginnings of path segments score higher.

   <img width="435" alt="fuzzy matching in action" src="https://user-images.githubusercontent.com/251450/51695213-759f9f80-203d-11e9-97bf-aeae5a09fdc5.png">

   _Only characters that have the best match get highlighted_

- **Input history**: you can use `<C-n>` and `<C-p>` in insert mode to navigate the command history. The list is filtered by CWD and fuzzy matching of the current input (when not empty).

Check out `:h coc-list` for detailed documentation.

## Tips

* When the list is open, you can still use your mouse to scroll other windows.
* Create custom keymaps to make running actions easier:

    ``` json
    "list.normalMappings": {
      "t": "action:tabe",
      "v": "action:vsplit",
      "s": "action:split",
      "d": "expr:GetDeleteAction"
    },
    "list.insertMappings": {
      "<C-t>": "action:tabe",
      "<C-w>": "command:wincmd k"
    },
    ```
* You can move to another window while the list is open; the prompt will be deactivated.
* Use the `g:terminal_color_{0-7}` variables to customize ANSI highlight colors, same as neovim's terminal colors (see `:h terminal-configuration`).
* Press `?` in normal mode to get help.
  <img width="1158" alt="screen shot 2019-02-04 at 8 16 29 am" src="https://user-images.githubusercontent.com/251450/52185008-731b2200-2855-11e9-8bea-9068d016e8c9.png">

## Builtin list sources

- `outline`: outline of the current document, provided by the language server or `ctags`.
- `sources`: loaded completion sources.
- `symbols`: search workspace symbols.
- `commands`: registered coc commands.
- `location`: latest jump locations.
- `services`: registered language client services.
- `extensions`: installed extensions.
- `diagnostics`: diagnostics of the current workspace.
- `links`: links of the current document, provided by the language server.
- `lists`: available list sources.
- `notifications`: notification history.

## Extensions

Some coc extensions make use of coc list:

- [coc-lists](https://github.com/neoclide/coc-lists) provides some basic lists, including `files`, `mru`, `grep`, etc.
- [coc-snippets](https://github.com/neoclide/coc-snippets) provides a snippets list.
