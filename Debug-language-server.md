# Contents

* [Check out server stats](https://github.com/neoclide/coc.nvim/wiki/Debug-language-server#check-out-server-stats)
* [Using output channel](https://github.com/neoclide/coc.nvim/wiki/Debug-language-server#using-output-channel)
* [Using Chrome developer tools](https://github.com/neoclide/coc.nvim/wiki/Debug-language-server#using-chrome-developer-tools)

## Check out server stats

Use the `:CocList services` command to open the services list. Each service shows its `id`, `state`, and `filetypes`.

<img width="893" alt="list of running services" src="https://user-images.githubusercontent.com/251450/79318320-6609c080-7f39-11ea-9cfe-9921584a96d9.png">

If a service `id` starts with `languageserver`, it comes from the `languageserver` configuration in `coc-settings.json`; otherwise, it comes from a coc.nvim extension.

A service does not start when it doesn't match a buffer's filetype. Use `:CocCommand document.echoFiletype` to get the filetype detected by coc.nvim for the current buffer.

## Using output channel

As in VS Code, each language server has its own output channel. The output channel can be opened with:

```
:CocCommand workspace.showOutput
```

To log all LSP communication in an output channel, set `trace.server` to `verbose` in your `coc-settings.json`.

For example, to log all LSP communication from `tsserver` in the [coc-tsserver](https://github.com/neoclide/coc-tsserver) extension, use:

``` json
  "tsserver.trace.server": "verbose",
```

To log all LSP communication from a user-defined language server, add a `trace.server` entry to your language server configuration:

``` json
"languageserver":{
   "ccls": {
    "command": "ccls",
    "filetypes": ["c", "cpp", "objc", "objcpp"],
    "trace.server": "verbose",
    "initializationOptions": {
      "cacheDirectory": "/tmp/ccls"
    }
  }
}
```

However, the output of LSP communication is very terse. You can use [LSP Log Parser](https://lsp-log-parser.netlify.app) to parse/view/filter the logs:

<img width="808" alt="LSP Log Parser" src="https://github.com/user-attachments/assets/6dad0f44-3f4c-4774-947d-e221f8368661">


## Using Chrome Developer Tools

You can use Google Chrome to debug a language server that communicates over node IPC (the language server must be implemented in JavaScript, like the CSS language server from `coc-css`).

First, add `execArgv` to the language server settings:

```
 "css.execArgv": ["--nolazy", "--inspect-brk=6045"]
```

After the `css` service starts, open the URL `chrome://inspect` in Chrome.

Make sure the `Discover network targets` option is checked and the address is added to `Target discovery settings`; the debugging target will then appear.

**Note**: It's recommended to install [coc-json](https://github.com/neoclide/coc-json) for automatic JSON completion.
