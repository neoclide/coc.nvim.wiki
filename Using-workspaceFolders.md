Unlike VSCode, vim doesn't have workspace support. The solution is to resolve workspace folders from opened files.

## Resolve workspace folder

A list of file/folder names is used to resolve the workspace folder. The patterns can come from:

* `b:coc_root_patterns` variable of current buffer.
* `rootPatterns` specified for language server used for current buffer.
* The `"workspace.rootPatterns"` setting, which defaults to `[".git", ".hg", ".projections.json"]`.


The latter has lower priority, which means it's only used when the previous patterns fail to match a workspace folder.

When the current directory contains any of the patterns, it's used as the workspace folder of the file. To disable this behavior, use the `workspace.workspaceFolderCheckCwd` configuration option.

Workspace folders are resolved from top to bottom. To change this behavior, use the `workspace.bottomUpFiletypes` configuration option.

When resolving the workspace folder fails, the cwd is used as the workspace folder. Use `"workspace.workspaceFolderFallbackCwd": false` to disable this behavior.

To prevent folders from being resolved as workspace folders, use the `"workspace.ignoredFolders"` configuration option, which supports environment variable expansion and [minimatch](https://github.com/isaacs/minimatch) patterns.

To configure `rootPatterns` for a specific filetype, use an autocmd like:

``` vim
autocmd FileType python let b:coc_root_patterns = ['.git', '.env']
``` 

**Note**: For performance reasons, the user's home directory is never considered as a workspace folder.

**Note**: Since workspace folders are resolved from opened files, you **have to** open at least one file in each folder to enable multiple workspace folders.

## Manage workspace folders

Use the `:CocList folders` command to open the list of workspace folders; `delete` and `edit` actions are supported.

Use the `:echo coc#util#root_patterns()` command to get the patterns used to resolve the workspace folder of the current buffer.

## Persist workspace folders

You can use vim's session to persist workspace folders.

Since the global variable `g:WorkspaceFolders` is used to store workspace folders, you need to add `set sessionoptions+=globals` to your vimrc to restore the workspace folders when a session is loaded.
