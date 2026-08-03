This page contains tips for debugging coc.nvim. If you have issues with a specific language server,
see https://github.com/neoclide/coc.nvim/wiki/Debug-language-server first.

## Build source code

After cloning the repo, make sure you're using the `master` branch of coc.nvim, then install dependencies
and build the source code:

```
npm ci
```

The JavaScript bundle will exist in the `build` folder.

To rebuild the source code after making changes, run:

```
node esbuild.js --watch
``` 
in your project root; this will use esbuild to compile the source code into a single JavaScript bundle.

After each compile, restart the coc.nvim service with `:CocRestart` to use the new JavaScript code.

Restarting Vim is needed after you've made changes to coc.nvim's plugin code.

## Enable source map support

To create a source map of the JavaScript bundle and compile the source code, run:

```
NODE_ENV=development node esbuild.js
```

To enable source maps in error stack traces, install [source-map-support](https://github.com/evanw/node-source-map-support):

```
yarn global add source-map-support
```
Then use a configuration like:
``` vim
" Use the `yarn global dir` command in your terminal to check the yarn global directory.
let g:coc_node_args = ['-r', expand('~/.config/yarn/global/node_modules/source-map-support/register')]
```
in your vimrc; this makes tracing errors much easier.

## Get results from console

**Warning:** avoid using `process.stdout`, `process.stdin`, and related `console` methods, because coc.nvim has to use stdio for communication between it and (neo)vim.

You can use `console.error` to write a string message:

``` js
console.error('my error')
```
The message will be echoed in Vim. However, this method is quite limited.

## Use the logger module

Use `:CocOpenLog` to open the log file.

Import the logger module for logging:

``` js
const logger = require('./util/logger')('workspace')
```
Use the logger to inspect any variable, for example:

``` js
logger.debug('variable:', variable)
```

For coc.nvim extensions, use a `logger` object (`log4js.Logger`) from a property of `ExtensionContext`. For example:

```js
exports.activate = async (context) => {
  let { logger } = context;
  logger.info(`Extension from ${context.extensionPath}`)
}
```

If you use `console.log` in an extension, the output will be appended to coc.nvim's log.

The default log level is `info`, so `debug` or `trace` messages won't be shown in `:CocOpenLog`.
To change the log level, configure the `NVIM_COC_LOG_LEVEL` environment variable. See
`:h :CocOpenLog` for details.

## Inspect communication between vim and coc.nvim

Enable the client log by:
``` vim
let g:node_client_debug = 1
let $NODE_CLIENT_LOG_FILE = '/path/to/logfile'
```
in your vimrc. Then open `$NODE_CLIENT_LOG_FILE` in another terminal, or use `:call coc#client#open_log()`
to open the log from the current vim session.


## Use a Node.js debugger

Add:
```
  let g:coc_node_args = ['--nolazy', '--inspect=6045']
```
to your `.vimrc`

After restarting coc, you will get a message like this:
```
[vim-node-coc]: Debugger listening on ws://127.0.0.1:6045/cd7eea09-c79f-4100-b4a0-bfbb43e94f48
For help, see: https://nodejs.org/en/docs/inspector
```
This means the debugger protocol has started.

Open `chrome://inspect` in Chrome, make sure `Discover network targets` is checked, and then click the `Configure...` button:

<img width="363" alt="setting up chrome debugger" src="https://user-images.githubusercontent.com/251450/50389401-d1d48280-0764-11e9-941e-c7faa92b8603.png">

Then add `127.0.0.1:6045` to the `Target discovery settings`.

Check the remote target section, then click `inspect` for the Node.js target:

<img width="345" alt="screen shot 2018-12-24 at 10 15 52 am" src="https://user-images.githubusercontent.com/251450/50389417-12340080-0765-11e9-85ac-f1529e6d79b9.png">

For more details about debugging, check out https://nodejs.org/en/docs/guides/debugging-getting-started.
