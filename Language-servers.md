# Contents

- [Supported features](#supported-features)
- [Register custom language servers](#register-custom-language-servers)
- [Example language server configuration](#example-language-server-configuration)
  - [Ada/SPARK](#adaspark)
  - [Apache Camel](#apache-camel)
  - [Arduino](#Arduino)
  - [Bash](#bash)
  - [Bitbake](#bitbake)
  - [Blueprint](#blueprint)
  - [C/C++/Objective-C](#ccobjective-c)
  - [C\#](#c)
  - [CMake](#cmake)
  - [Clojure](#clojure)
  - [Common Lisp](#Common-Lisp)
  - [Crystal](#crystal)
  - [Css/Less/Sass](#csslesssass)
  - [Dart](#dart)
  - [D](#d)
  - [Deno](#deno)
  - [Dhall](#dhall)
  - [Dockerfile](#dockerfile)
  - [Docker Compose](#docker-compose)
  - [Elixir](#elixir)
  - [Elvish](#elvish)
  - [Erlang](#erlang)
  - [Elm](#elm)
  - [Flow](#flow)
  - [Fortran](#fortran)
  - [FSharp](#fsharp)
  - [Gleam](#gleam)
  - [GLSL](#glsl)
  - [Go](#go)
  - [Godot](#godot)
  - [GraphQL](#graphql)
  - [Groovy](#groovy)
  - [Haskell](#haskell)
  - [Haxe](#haxe)
  - [Html](#html)
  - [Java](#java)
  - [JavaScript/TypeScript](#javascripttypescript)
  - [Json](#json)
  - [Julia](#julia)
  - [Kotlin](#kotlin)
  - [LaTeX](#latex)
  - [Lua](#lua)
  - [Markdown](#markdown)
  - [Meson](#meson)
  - [Nim](#nim)
  - [Nix](#nix)
  - [OCaml and ReasonML](#ocaml-and-reasonml)
  - [Oxc](#oxc)
  - [Perl](#perl)
  - [PHP](#php)
  - [PureScript](#purescript)
  - [Python](#python)
  - [R](#r)
  - [Racket](#racket)
  - [Robot Framework](#robot-framework)
  - [Rome](#rome)
  - [Ruby](#ruby)
  - [Ruby RuboCop](#using-rubocop)
  - [Ruby Sorbet](#using-sorbet)
  - [Ruby Steep](#using-steep)
  - [Ruby TypeProf](#using-typeprof)
  - [Ruby Shopify/ruby-lsp](#using-shopifyruby-lsp)
  - [Rust](#rust)
  - [SQL](#sql)
  - [Scala](#scala)
  - [Shader Slang](#shader-slang)
  - [Solidity](#solidity)
  - [Swift](#swift)
  - [SystemVerilog](#systemverilog)
  - [systemd](#systemd)
  - [tailwindcss](#tailwindcss)
  - [Terraform](#terraform)
  - [Typst](#typst)
  - [UnoCSS](#unocss)
  - [V](#v)
  - [Vala](#vala)
  - [Vue](#vue)
  - [WebAssembly](#webassembly)
  - [YANG](#yang)
  - [Zig](#zig)
  - [vim/erb/markdown](#vimerbmarkdown)

## Supported features

Check out the [official LSP specification](https://microsoft.github.io/language-server-protocol/specifications/specification-3-16/).

**Note:** different servers can have different capabilities.

## Register custom language servers

User defined language servers are configured in the `languageserver` field of the [configuration file](https://github.com/neoclide/coc.nvim/wiki/Using-the-configuration-file). See `:h coc-config-languageserver`
for common language server configuration settings.

There are three types of language servers: `module`, `executable`, and `socket`.

- `module` type language servers are run by node.js and use node IPC for connection.
- `executable` type language servers are spawned from an executable command and use stdio for connection.
- `socket` language servers are started in a separate process, normally used for debugging purposes.

Different language server types have different configuration schema.

An example of `module` language server:

```jsonc
"languageserver": {
  "foo": {
    "module": "/usr/local/lib/node_modules/foo/index.js",
    "args": ["--node-ipc"],
    "filetypes": ["foo"],
    "trace.server": "verbose",
    "rootPatterns": ["root.yml"],
    // Used for debugging Node.js
    // "execArgv": ["--nolazy", "--inspect-brk=6045"],
    "initializationOptions": {
    },
    "settings": {
      "validate": true
    }
  }
}
```

`module` and `filetypes` are required for a module language server.

An example of `executable` language server:

```jsonc
"languageserver": {
  "bar": {
    "command": "bar",
    "args": ["--stdio"],
    "filetypes": ["bar"],
    "cwd": "./src",
    "initializationOptions": {
    },
    "settings": {
    }
  }
}
```

`command` and `filetypes` are required for an executable language server.

An example of socket language server:

```jsonc
"languageserver": {
    "socketserver": {
      "host": "127.0.0.1",
      "port": 9527
    }
  }
```

`port` is required for a socket service, and the user should start the socket server before coc starts.

Install [coc-json](https://github.com/neoclide/coc-json) for completion and validation support.

## Example language server configuration

Add a `languageserver` section to your `coc-settings.json` to register custom language servers.

### Ada/SPARK

Using [Ada Language Server](https://github.com/AdaCore/ada_language_server).
See the installation instructions on the GitHub homepage of this LSP.

Via [coc-als](https://github.com/de-passage/coc-als), or:
```jsonc
"languageserver": {
  "Ada": {
    "command": "path/to/ada_language_server",
    "filetypes": ["ada"]
  }
}
```
### Apache Camel

Use [`coc-camel`](https://github.com/camel-tooling/coc-camel)

```
:CocInstall coc-camel
```

### Arduino
Using [Arduino Language Server](https://github.com/arduino/arduino-language-server). 
See the installation instructions in the README file of this LSP.

```jsonc
"languageserver":{
  "arduino":{ 
    "command":"/path/to/arduino-language-server",
    "rootPatterns":["*.ino"],
    "filetypes":["arduino"],
    "args":["-cli", "/path/to/arduino-cli", "-clangd", "/path/to/clangd", "-cli-config", "/path/to/arduino-cli.yaml", "-fqbn", "board:name"],
    "disabledFeatures":["semanticTokens"]
  }
}
```

Tips: 
  - This LSP requires `clangd` and `arduino-cli` to work properly. Adjust the values to match the locations of the binaries on your machine.
  - To determine (or generate if there isn't one) the location of `arduino-cli.yaml`, refer to [this page](https://arduino.github.io/arduino-cli/latest/configuration/).

### Bash

Via [coc-sh](https://github.com/josa42/coc-sh) or:

Using [mads-hartmann/bash-language-server](https://github.com/mads-hartmann/bash-language-server):

```jsonc
"languageserver": {
  "bash": {
    "command": "bash-language-server",
    "args": ["start"],
    "filetypes": ["sh"]
  }
}
```

### Bitbake

Via [bitbake-language-server](https://bitbake-language-server.readthedocs.io/en/latest/)

```jsonc
"languageserver": {
  "bitbake": {
    "command": "bitbake-language-server",
    "filetypes": ["bitbake"]
  },
}
```

### Blueprint

Using [blueprint-compiler](https://gitlab.gnome.org/jwestman/blueprint-compiler)
```jsonc
"languageserver": {
  "blueprint": {
    "command": "blueprint-compiler",
    "args": ["lsp"],
    "filetypes": ["blueprint", "blp"]
  },
}
```
### C/C++/Objective-C

Using [clangd](https://clang.llvm.org/extra/clangd/Installation.html) with [coc-clangd](https://github.com/clangd/coc-clangd) or:

```jsonc
"languageserver": {
  "clangd": {
    "command": "clangd",
    "rootPatterns": ["compile_flags.txt", "compile_commands.json"],
    "filetypes": ["c", "cc", "cpp", "c++", "objc", "objcpp"]
  }
}
```

Like many tools, clangd relies on the presence of a [JSON compilation database](https://clang.llvm.org/docs/JSONCompilationDatabase.html).

Using [ccls](https://github.com/MaskRay/ccls)

```jsonc
"languageserver": {
  "ccls": {
    "command": "ccls",
    "filetypes": ["c", "cc", "cpp", "c++", "objc", "objcpp"],
    "rootPatterns": [".ccls", "compile_commands.json", ".git/", ".hg/"],
    "initializationOptions": {
        "cache": {
          "directory": "/tmp/ccls"
        }
      }
  }
}
```

To make header completion work with clang < 8 on Mac OS X, use `"initializationOptions"` like:

```jsonc
"initializationOptions": {
  "cache": {
    "directory": "/tmp/ccls"
  },
  "clang": {
      // make sure you have installed commandLineTools
    "resourceDir": "/Library/Developer/CommandLineTools/usr/lib/clang/11.0.0",
    "extraArgs": [
      "-isystem",
      "/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/include/c++/v1",
      "-I",
      "/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/usr/include/"
    ]
  }
},
```

Using [cquery](https://github.com/cquery-project/cquery)

```jsonc
"languageserver": {
  "cquery": {
    "command": "cquery",
    "args": ["--log-file=/tmp/cq.log"],
    "filetypes": ["c", "cc", "cpp", "c++"],
    "rootPatterns": ["compile_flags.txt", "compile_commands.json", ".git/", ".hg/"],
    "initializationOptions": {
      "cacheDirectory": "/tmp/cquery"
    }
  }
}
```

### C\#

Use [`coc-csharp`](https://github.com/tcx4c70/coc-csharp)

```
:CocInstall @tcx4c70/coc-csharp
```
### CMake

Try [coc-cmake](https://github.com/voldikss/coc-cmake) (not implemented with LSP) or

Using [cmake-language-server](https://github.com/regen100/cmake-language-server)

```jsonc
"languageserver": {
  "cmake": {
    "command": "cmake-language-server",
    "filetypes": ["cmake"],
    "rootPatterns": [
      "build/"
    ],
    "initializationOptions": {
      "buildDirectory": "build"
    }
  }
}
```
### Common Lisp

Note: it is currently broken and cannot be installed. See https://github.com/UltiRequiem/coc-cl/issues/7 (the issue is closed, but it was not fixed, and the server is still not installable).

Use [`coc-cl`](https://github.com/UltiRequiem/coc-cl)
```
:CocInstall coc-cl
```

### Clojure

Use [`coc-clojure`](https://github.com/NoahTheDuke/coc-clojure)

```
:CocInstall coc-clojure
```

### Crystal

Using [`crystalline`](https://github.com/elbywan/crystalline). Follow the instructions to install it. 

```jsonc
  "languageserver": {
    "crystal": {
      "command": "crystalline",
      "args": [
        "--stdio"
      ],
      "filetypes": [
        "crystal"
      ]
    }
  }
```
Make sure you have `crystalline` available in your `PATH`.

### CSS/Less/Sass

Using [coc-css](https://github.com/neoclide/coc-css) is recommended.

### Dart

One option is to use [coc-flutter](https://github.com/iamcco/coc-flutter), which leverages [analysis_server](https://github.com/dart-lang/sdk/blob/master/pkg/analysis_server/tool/lsp_spec/README.md) from [dart-sdk](https://github.com/dart-lang/sdk).

Another option is to configure analysis_server yourself. Use the analysis_server from [dart-sdk](https://github.com/dart-lang/sdk):

```jsonc
"languageserver": {
  "dart": {
    "command": "dart",
    "args": [
      "dart",
      "language-server",
      "--lsp",
      "--client-id",
      "vim",
      "--client-version",
      "coc.nvim",
    ],
    "filetypes": ["dart"],
    "trace.server": "verbose"
  },
}
```

Or use [natebosch/dart_language_server](https://github.com/natebosch/dart_language_server)

```jsonc
"languageserver": {
  "dart": {
    "command": "dart_language_server", // on Windows, use dart_language_server.bat
    "args": [],
    "filetypes": ["dart"],
    "initializationOptions": {},
    "settings": {
      "dart": {
        "validation": {},
        "completion": {}
      }
    }
  }
}
```

### D

Use [`coc-dlang`](https://github.com/vushu/coc-dlang)
```
:CocInstall coc-dlang
```

### Deno

Use [`coc-deno`](https://github.com/fannheyward/coc-deno)

```
:CocInstall coc-deno
```

### Dhall

Using [`dhall-lsp-server`](https://github.com/dhall-lang/dhall-haskell/tree/master/dhall-lsp-server). Follow the instructions to install it.

```jsonc
"languageserver": {
  "dhall": {
    "command": "dhall-lsp-server",
    "filetypes": [
      "dhall"
    ]
  }
}
```

### Dockerfile

Using [rcjsuen/dockerfile-language-server-nodejs](https://github.com/rcjsuen/dockerfile-language-server-nodejs)

```jsonc
"languageserver": {
  "dockerfile": {
    "command": "docker-langserver",
    "filetypes": ["dockerfile"],
    "args": ["--stdio"]
  }
}
```

### Docker Compose

Using [microsoft/compose-language-service](https://github.com/microsoft/compose-language-service)

First, set the filetype of `docker-compose.yml` and `compose.yml` to `yaml.docker-compose` in `vimrc` or `init.vim`. Also set `g:coc_filetype_map` to map `yaml.docker-compose` to `dockercompose`.

**Set the .vimrc or init.vim**:

```vim
au FileType yaml if bufname("%") =~# "docker-compose.yml" | set ft=yaml.docker-compose | endif
au FileType yaml if bufname("%") =~# "compose.yml" | set ft=yaml.docker-compose | endif

let g:coc_filetype_map = {
  \ 'yaml.docker-compose': 'dockercompose',
  \ }
```

**Installing a Language Server**:

```bash
npm i -g @microsoft/compose-language-service
```

**Set the coc-settings.json**:

```jsonc
{
  "languageserver": {
    "dockercompose": {
      "command": "docker-compose-langserver",
      "args": ["--stdio"],
      "filetypes": ["dockercompose"],
      "rootPatterns": [".git", ".env", "docker-compose.yml", "compose.yml"]
    }
  }
}
```

### Elixir

Using [elixir-ls](https://github.com/elixir-lsp/elixir-ls)

If you want to use `@spec` suggestions, you have to enable code lens.

```jsonc
"codeLens.enable": true,
"languageserver": {
  "elixirLS": {
    "command": "/absolute/path/to/elixir-ls/release/language_server.sh",
    "filetypes": ["elixir", "eelixir"]
  }
}
```

### Elvish

Using the [builtin language server](https://elv.sh/ref/command.html#command-line-flags)

```jsonc
{
  "languageserver": {
    "elvish": {
      "command": "elvish",
      "args": ["-lsp"],
      "filetypes": ["elvish"]
    }
  }
}
```

### Erlang

#### Using [Erlang Language Platform (ELP)](https://github.com/whatsapp/erlang-language-platform)

Assuming `elp` is in the execution path.

```jsonc
"languageserver": {
  "elp": {
    "command": "elp",
    "args": ["server"],
    "filetypes": ["erlang"]
  }
}
```

#### Using [erlang_ls](https://github.com/erlang-ls/erlang_ls)
Note: erlang_ls is archived and should not be used.

Assuming `erlang_ls` is in the execution path.

```jsonc
"languageserver": {
  "erlang": {
    "command": "erlang_ls",
    "filetypes": ["erlang"]
  }
}
```

### Elm

Using [elm-tooling/elm-language-server](https://github.com/elm-tooling/elm-language-server)

```jsonc
"languageserver": {
  "elmLS": {
    "command": "elm-language-server",
    "filetypes": ["elm"],
    "rootPatterns": ["elm.json"],
    "initializationOptions": {
      "elmPath": "elm", // optional
      "elmFormatPath": "elm-format", // optional
      "elmTestPath": "elm-test", // optional
      "elmAnalyseTrigger": "change" // optional
    }
  }
}
```

`elm-language-server` needs [`elm`](https://guide.elm-lang.org/install.html), [`elm-format`](https://github.com/avh4/elm-format), and [`elm-test`](https://github.com/elm-explorations/test).

- If a path like `elmPath` is defined, it'll be used.
- If a path is missing, `elm-language-server` will try to load it from a local npm installation folder. Otherwise a global installation provided via `PATH` is used.
- `elmAnalyseTrigger`: `elm-analyse` (linting) is executed on 'change', 'save', or 'never' (default: 'change').

Check out the [GitHub page](https://github.com/elm-tooling/elm-language-server#cocnvim) for more information.

### Flow

Using [flow-language-server](https://github.com/flowtype/flow-language-server) (Note: project no longer maintained)

```jsonc
// disable tsserver for JavaScript
"tsserver.enableJavascript": false,
"languageserver": {
  "flow": {
    "command": "flow-language-server",
    "args": ["--stdio"],
    "filetypes": ["javascript", "javascriptreact"],
    "rootPatterns": [".flowconfig"]
  },
}
```

Using [flow lsp](https://github.com/facebook/flow)

```jsonc
"languageserver": {
  "flow": {
    "command": "flow",
    "args": ["lsp"],
    "filetypes": ["javascript", "javascriptreact"],
    "initializationOptions": {},
    "requireRootPattern": true,
    "settings": {},
    "rootPatterns": [".flowconfig"]
  }
},
```

### Fortran

Using [fortran-language-server](https://github.com/hansec/fortran-language-server)

Make sure the fortls executable is available on your \$PATH.

```jsonc
"languageserver": {
  "fortran": {
    "command": "fortls",
    "filetypes": ["fortran"],
    "rootPatterns": [".fortls", ".git/"]
  }
}
```

### FSharp

Install [FsAutoComplete](https://github.com/fsharp/FsAutoComplete)

`dotnet tool install --global fsautocomplete`

Associate F# file extensions with `fsharp`:

`autocmd BufNewFile,BufRead *.fs,*.fsx,*.fsi set filetype=fsharp`

```jsonc
"languageserver": {
  "fsharp": {
    "command": "fsautocomplete",
    "args": [],
    "filetypes": ["fsharp"],
    "trace.server": "verbose",
    "initializationOptions": {
      "AutomaticWorkspaceInit": true
    },
    "settings": {
      "FSharp.keywordsAutocomplete": true,
      "FSharp.ExternalAutocomplete": false,
      "FSharp.Linter": true,
      "FSharp.UnionCaseStubGeneration": true,
      "FSharp.UnionCaseStubGenerationBody": "failwith \"Not Implemented\"",
      "FSharp.RecordStubGeneration": true,
      "FSharp.RecordStubGenerationBody": "failwith \"Not Implemented\"",
      "FSharp.InterfaceStubGeneration": true,
      "FSharp.InterfaceStubGenerationObjectIdentifier": "this",
      "FSharp.InterfaceStubGenerationMethodBody": "failwith \"Not Implemented\"",
      "FSharp.UnusedOpensAnalyzer": true,
      "FSharp.UnusedDeclarationsAnalyzer": true,
      "FSharp.UseSdkScripts": true,
      "FSharp.SimplifyNameAnalyzer": false,
      "FSharp.ResolveNamespaces": true,
      "FSharp.EnableReferenceCodeLens": true
    }
  }
}
```

### Gleam

Using the [builtin language server](https://gleam.run/news/v0.21-introducing-the-gleam-language-server/)


```
{
  "languageserver": {
    "gleam": {
      "command": "gleam",
      "args": ["lsp"],
      "filetypes": ["gleam"]
    }
  }
}
```

Make sure the gleam binary is available in your system's PATH. If it’s not, replace `"command": "gleam"` with the full path to the binary:

```
{
  "languageserver": {
    "gleam": {
      "command": "full/path/to/gleam",
      "args": ["lsp"],
      "filetypes": ["gleam"]
    }
  }
}
```

> Note: If the gleam binary is not in your PATH, the language server will not work unless you provide the full path.

### GLSL

Using [glsl_analyzer](https://github.com/nolanderc/glsl_analyzer)

```jsonc
"languageserver": {
  "glsl": {
    "command": "glsl_analyzer",
    "filetypes": ["glsl", "vert", "tecs", "tese", "frag", "geom", "comp"]
  }
}
```

### Go

Via [coc-go](https://github.com/josa42/coc-go) or

Using [gopls](https://github.com/golang/tools/tree/master/gopls)

```jsonc
"languageserver": {
  "gopls": {
    "command": "gopls",
    "args": ["serve"],
    "rootPatterns": ["go.mod"],
    "filetypes": ["go", "gomod", "gowork"],
    "settings": {
      "gopls": {
        "semanticTokens": true,
        "semanticTokenTypes": {
          // Vim's syntax highlighting is more colorful
          "string": false
        },
        "hints": {
          "assignVariableTypes": true,
          "compositeLiteralFields": true,
          "compositeLiteralTypes": true,
          "constantValues": true,
          "functionTypeParameters": true,
          "ignoredError": true,
          "parameterNames": true,
          "rangeVariableTypes": true
        }
      }
    }
  }
}
```
For `settings.gopls`, refer to [Settings](https://github.com/golang/tools/blob/master/gopls/doc/settings.md)    
&nbsp;&nbsp;&nbsp;&nbsp;For [`semanticTokenTypes`](https://github.com/golang/tools/blob/master/gopls/doc/settings.md#semantictokentypes-mapstringbool), refer to [Semantic Tokens](https://github.com/golang/tools/blob/master/gopls/doc/features/passive.md#semantic-tokens)    
&nbsp;&nbsp;&nbsp;&nbsp;For [`hints`](https://github.com/golang/tools/blob/master/gopls/doc/settings.md#hints-mapenumbool), refer to [Inlay hints](https://github.com/golang/tools/blob/master/gopls/doc/inlayHints.md)    

To [start a debug server](https://github.com/golang/tools/blob/master/gopls/doc/troubleshooting.md#capture-logs) that will allow you to see profiles and memory usage, extend `args` to:  
`"args": ["serve", "--debug=localhost:6060"],`

### Godot

The Godot language server starts when you open Godot. By default, it opens a server on port `6005`. To configure the server host and port, go to `Editor > Editor Settings > Network > Language Server`.

```json
"languageserver": {
    "godot": {
      "host": "127.0.0.1",
      "filetypes": ["gd", "gdscript", "gdscript3"],
      "port": 6005
    }
}
```

### GraphQL

Using [graphql-language-service-cli](https://www.npmjs.com/package/graphql-language-service-cli)

```jsonc
"languageserver": {
  "graphql": {
    "command": "graphql-lsp",
    "args": ["server", "-m", "stream"],
    // customize filetypes to your needs
    "filetypes": ["typescript", "typescriptreact", "graphql"]
  }
}
```

### Groovy

Using [`Language server for Groovy`](https://github.com/prominic/groovy-language-server). Check out the sources, build it, and place `groovy-language-server-all.jar` in any folder.

```jsonc
"languageserver": {
  "groovy": {
    "command": "java",
    "args" : ["-jar", "/path/to/groovy-language-server-all.jar"],
    "filetypes": ["groovy"]
  }
}
```

### Haskell

Using [Haskell Language Server](https://github.com/haskell/haskell-language-server)

```jsonc
"languageserver": {
  "haskell": {
    "command": "haskell-language-server-wrapper",
    "args": ["--lsp"],
    "rootPatterns": ["*.cabal", "stack.yaml", "cabal.project", "package.yaml", "hie.yaml"],
    "filetypes": ["haskell", "lhaskell"],
    // Settings are optional, here are some example values
    "settings": {
      "haskell": {
        "checkParents": "CheckOnSave",
        "checkProject": true,
        "maxCompletions": 40,
        "formattingProvider": "ormolu",
        "plugin": {
          "stan": { "globalOn": true }
        }
      }
    }
  }
}
```

- You may also opt to use `ghcup` to easily install latest `ghc`, `cabal` and `hls` binaries to your `PATH`.
- Check the [HLS README](https://haskell-language-server.readthedocs.io/en/latest/features.html) for the global cabal configuration to enable documentation on hover.
- Run `haskell-language-server-wrapper generate-default-config` to see an example of all configuration and default values.

With this you can avoid building anything from scratch and can start coding Haskell files right away.

### Haxe

Install the [coc-haxe](https://github.com/vantreeseba/coc-haxe) plugin, then run `:CocInstall coc-haxe`.

Otherwise, you can use the language server that comes with VS Code or build it manually yourself; see [vshaxe/haxe-language-server](https://github.com/vshaxe/haxe-language-server) and then use the following JSON settings.

```jsonc
{
    "languageserver": {
        "haxe": {
            "command": "node",
            "args": ["<path-to-server.js>"],
            "filetypes": ["haxe"],
            "trace.server": "verbose",
            "initializationOptions": {
                "displayArguments": ["build.hxml"]
            },
            "settings": {
                "haxe.executable": "haxe"
            }
        }
    }
}
```

Where `<path-to-server.js>` can be a `server.js` you built from source, or one downloaded as part of the Haxe VS Code extension (e.g. `~/.vscode/extensions/nadako.vshaxe-<version>/bin/server.js`).

### HTML

Using [coc-html](https://github.com/neoclide/coc-html) is recommended.

### Java

Using [coc-java](https://github.com/neoclide/coc-java) is recommended.

### JavaScript/TypeScript

Using [coc-tsserver](https://github.com/neoclide/coc-tsserver) is recommended.
<br/><br/>
Or try [typescript-go](https://github.com/microsoft/typescript-go):
```bash
npm install -g typescript
```
```jsonc
"languageserver": {
  "tsgo": {
    "command": "tsc",
    "args": ["--lsp", "--stdio"],
    "filetypes": ["typescript", "javascript", "typescriptreact", "javascriptreact"],
    "settings": {
      "typescript.inlayHints.variableTypes.enabled": true,
      "javascript.inlayHints.variableTypes.enabled": true,
      "typescript.inlayHints.parameterNames.enabled": "all",
      "javascript.inlayHints.parameterNames.enabled": "all",
      "typescript.inlayHints.parameterTypes.enabled": true,
      "javascript.inlayHints.parameterTypes.enabled": true,
      "typescript.inlayHints.functionLikeReturnTypes.enabled": true,
      "javascript.inlayHints.functionLikeReturnTypes.enabled": true,
      "typescript.inlayHints.propertyDeclarationTypes.enabled": true,
      "javascript.inlayHints.propertyDeclarationTypes.enabled": true,
      "typescript.inlayHints.enumMemberValues.enabled": true,
      "javascript.inlayHints.enumMemberValues.enabled": true,
    },
  }
}
```
For the `settings` field, refer to [`vscode/extensions/typescript-language-features/package.json`](https://github.com/microsoft/vscode/blob/main/extensions/typescript-language-features/package.json#L164).


### JSON

Using [coc-json](https://github.com/neoclide/coc-json) is recommended.

### Julia

Using [`LanguageServer.jl`](https://github.com/JuliaEditorSupport/LanguageServer.jl)

The `LanguageServer`, `SymbolServer` and `StaticLint` packages must be installed in Julia (1.x), i.e.

```julia
julia> using Pkg
julia> Pkg.add("LanguageServer")
julia> Pkg.add("SymbolServer")
julia> Pkg.add("StaticLint")
```

Install [coc-julia](https://github.com/fannheyward/coc-julia), or register the server in `coc-settings.json`:

```jsonc
"languageserver": {
  "julia": {
    "command": "/usr/bin/julia",
    "args" : ["--startup-file=no", "--history-file=no", "-e",
    "using LanguageServer;\n       using Pkg;\n       import StaticLint;\n       import SymbolServer;\n       env_path = dirname(Pkg.Types.Context().env.project_file);\n       server = LanguageServer.LanguageServerInstance(stdin, stdout, env_path, \"\");\n       server.runlinter = true;\n       run(server);" ],
    "filetypes": ["julia"]
  }
}
```

Check out [JuliaEditorSupport/LanguageServer.jl](https://github.com/JuliaEditorSupport/LanguageServer.jl/wiki/Vim-and-Neovim) for more information.

If you hit [issue #836](https://github.com/julia-vscode/LanguageServer.jl/issues/836), install the language server from master to avoid the problem:

```julia
julia> using Pkg
julia> Pkg.add(url="https://github.com/julia-vscode/LanguageServer.jl")
julia> Pkg.add("SymbolServer")
julia> Pkg.add("StaticLint")
```

### Kotlin

Using [kotlin-language-server](https://github.com/fwcd/kotlin-language-server)

1. Download server.zip from the [releases page](https://github.com/fwcd/kotlin-language-server/releases).
2. Unzip the file in a convenient directory, for example inside `~/lsp/kotlin/`.

```jsonc
"languageserver": {
  "kotlin": {
    "command": "~/lsp/kotlin/server/bin/kotlin-language-server",
    "filetypes": ["kotlin"]
  }
}
```

### LaTeX

Using [astoff/digestif](https://github.com/astoff/digestif)

Make sure the digestif executable is available on your `$PATH`, or use an absolute path as the command. Installation instructions can be found [here](https://github.com/astoff/digestif#installation-and-set-up).

```jsonc
"languageserver": {
  "digestif": {
    "command": "digestif",
    "filetypes": ["tex", "plaintex", "context"]
  }
}
```

For [Texlab](https://texlab.netlify.com/), use [coc-texlab](https://github.com/fannheyward/coc-texlab) or:

```jsonc
"languageserver": {
  "latex": {
    "command": "/PATH/TO/texlab",
    "filetypes": ["tex", "bib", "plaintex", "context"]
  }
}
```

- You may need to add `let g:tex_flavor = "latex"` to get the correct buffer filetype; check it with `:echo &filetype`.
- Adjust the path to texlab accordingly, or simply use its command name from `PATH`.
- For bibTeX integration, use the `biblatex` package; check the GIF at https://texlab.netlify.com/

### Lua

Using [Alloyed/lua-lsp](https://github.com/Alloyed/lua-lsp)

```jsonc
"languageserver": {
  "lua": {
    "command": "lua-lsp",
    "filetypes": ["lua"]
  }
}
```

Using [sumneko/lua-language-server](https://github.com/sumneko/lua-language-server). It's a little difficult to use `sumneko/lua-language-server` directly in coc.nvim; it's recommended to use [coc-sumneko-lua](https://github.com/xiyaowong/coc-sumneko-lua), which can download and set it up for Lua. If you want to set up `sumneko/lua-language-server` in `coc-settings.json`, follow these steps (tested on macOS; change the path if you're using Windows):

1. Install `sumneko.lua` in VSCode.
2. `cd ~/.vscode/extensions/sumneko.lua-2.3.7`
3. `chmod +x ./server/bin/macOS/lua-language-server`. It's unclear why this is needed; in my VSCode extension the server is not executable.
4. Set it up in your `coc-settings.json`:

```json
{
  "languageserver": {
    "lua": {
      "command": "~/.vscode/extensions/sumneko.lua-2.3.7/server/bin/macOS/lua-language-server",
      "args": ["-E", "~/.vscode/extensions/sumneko.lua-2.3.7/server/main.lua"],
      "rootPatterns": [".git"],
      "filetypes": ["lua"]
    }
  }
}
```

Using [EmmyLua-LanguageServer](https://github.com/EmmyLua/EmmyLua-LanguageServer)

Make sure your Java environment variables are set correctly, and change the path in the `args` field according to your installation.

```jsonc
"languageserver": {
  "lua": {
    "command": "java",
    "args": ["-cp", "/your/path/to/EmmyLua-LanguageServer/EmmyLua-LS/build/libs/EmmyLua-LS-all.jar", "com.tang.vscode.MainKt"],
    "filetypes": ["lua"],
    "rootPatterns": [".git/"]
  }
}
```

### Markdown

Using [coc-markdownlint](https://github.com/fannheyward/coc-markdownlint), which has code action support to autofix errors.

    :CocInstall coc-markdownlint

### Meson

Using [mesonlsp](https://github.com/JCWasmx86/MesonLSP)

```jsonc
"languageserver": {
  "meson": {
    "command": "mesonlsp",
    "rootPatterns": ["meson.build", "meson_options.txt"],
    "args": ["--lsp"],
    "filetypes": ["meson"]
  }
}
```

### Nim

Using [`nimlsp`](https://github.com/PMunch/nimlsp). Follow the instructions in the README of the repository. (Make sure your Nimble bin directory is in your `PATH`.)

```jsonc
"languageserver": {
  "nim": {
    "command": "nimlsp",
    "filetypes": ["nim"]
  }
}
```

### Nix

Using [nixd](https://github.com/nix-community/nixd)

```jsonc
"languageserver": {
  "nixd": {
    "command": "nixd",
    "rootPatterns": [".nixd.json"],
    "filetypes": ["nix"]
  }
}
```

Using [rnix-lsp](https://github.com/nix-community/rnix-lsp)

```jsonc
"languageserver": {
  "nix": {
    "command": "rnix-lsp",
    "filetypes": ["nix"]
  }
}
```

### OCaml and ReasonML

Using [ocaml-language-server](https://github.com/ocaml-lsp/ocaml-language-server)

```jsonc
"languageserver": {
    "ocaml": {
      "command": "ocaml-language-server",
      "args": ["--stdio"],
      "filetypes": ["ocaml", "reason"]
    }
}
```

If you installed merlin with opam:

```jsonc
"languageserver": {
  "ocaml": {
    "command": "opam",
    "args": ["config", "exec", "--", "ocaml-language-server", "--stdio"],
    "filetypes": ["ocaml", "reason"]
  }
}
```

Using [ocaml-lsp](https://github.com/ocaml/ocaml-lsp) and opam

```jsonc
"languageserver": {
  "ocaml-lsp": {
    "command": "opam",
    "args": ["config", "exec", "--", "ocamllsp"],
    "filetypes": ["ocaml", "reason"]
  }
}
```

Using [ocaml-lsp](https://github.com/ocaml/ocaml-lsp) and dune

```jsonc
"languageserver": {
  "ocaml-lsp": {
    "command": "dune",
    "args": ["tools", "exec", "ocamllsp", "--"],
    "filetypes": ["ocaml", "reason"]
  }
}
```

Using [ocaml-lsp](https://github.com/ocaml/ocaml-lsp) and esy

```jsonc
"languageserver": {
  "ocaml-lsp": {
    "command": "esy",
    "args": ["sh", "-c", "ocamllsp"],
    "filetypes": ["ocaml", "reason"]
  }
}
```

Using [reason-language-server](https://github.com/jaredly/reason-language-server#what-about-the-ocaml-language-server)

```jsonc
"languageserver": {
  "reason": {
    "command": "reason-language-server",
    "filetypes": ["reason"]
  }
}
```

### Oxc

Using [coc-oxc](https://github.com/oxc-project/coc-oxc)

Or:

#### [Oxlint](https://oxc.rs/docs/guide/usage/linter.html)

```bash
#                       For type-aware linting
npm install -g oxlint   oxlint-tsgolint
```
```jsonc
"languageserver": {
  "oxlint": {
    "command": "oxlint",
    "args": ["--lsp"],
    "filetypes": ["typescript", "javascript", "vue", "typescriptreact", "javascriptreact"],
    "settings": {
      "oxc_language_server": {
        "unusedDisableDirectives": "warn",
        "typeAware": true,
        "rulesCustomization": {
          "unicorn/no-empty-file": { "severity": "off" }
        }
      }
    }
  }
}
```
For the `oxc_language_server` field, refer to [oxc\_language\_server#workspace-options](https://github.com/oxc-project/oxc/tree/main/crates/oxc_language_server#workspace-options)

#### [Oxfmt](https://oxc.rs/docs/guide/usage/formatter)

Currently in beta.
```bash
npm install -g oxfmt
```
```jsonc
"languageserver": {
  "oxfmt": {
    "command": "oxfmt",
    "args": ["--lsp"],
    "formatterPriority": 1000,
    "filetypes": [
      "typescript",
      "javascript",
      "vue",
      "typescriptreact",
      "javascriptreact",
      "json",
      "jsonc"
    ],
    "settings": {
      "oxc_language_server": {}
    }
  }
}
```
For the `oxc_language_server` field, refer to [oxc\_language\_server#workspace-options](https://github.com/oxc-project/oxc/tree/main/crates/oxc_language_server#workspace-options)

### Perl

Using [coc-perl](https://github.com/bmeneg/coc-perl) is recommended.

### PHP

Try [marlonfan/coc-phpls](https://github.com/marlonfan/coc-phpls) or one of the following methods:

Using:
- [Intelephense FAQ](https://intelephense.com/faq.html)
- [bmewburn/intelephense-docs](https://github.com/bmewburn/intelephense-docs)

**Recommended** (much faster than php-language-server)

```jsonc
"languageserver": {
  "intelephense": {
    "command": "intelephense",
    "args": ["--stdio"],
    "filetypes": ["php"],
    "initializationOptions": {
      "licenceKey": "<YOUR_LICENSE_KEY>",
      "storagePath": "/tmp/intelephense"
    }
  }
}
```

Using [felixfbecker/php-language-server](https://github.com/felixfbecker/php-language-server)

```jsonc
"languageserver": {
  "phplang": {
    "command": "php",
    "args": ["/path/to/vendor/felixfbecker/language-server/bin/php-language-server.php"],
    "filetypes": ["php"]
  }
}
```

Note: make sure you can start the server with the given command and args.

Via [coc-psalm](https://github.com/yaegassy/coc-psalm) or

Using [vimeo/psalm](https://github.com/vimeo/psalm) (psalm-language-server)

```jsonc
"languageserver": {
  "psalmls": {
    "command": "vendor/bin/psalm-language-server",
    "filetypes": ["php"],
    "rootPatterns": ["psalm.xml", "psalm.xml.dist"],
    "requireRootPattern": true
  }
}
```

### PureScript

Using [purescript-language-server](https://github.com/nwolverson/purescript-language-server) ([Configuration](https://github.com/nwolverson/purescript-language-server#config))

```jsonc
"languageserver": {
  "purescript": {
    "command": "purescript-language-server",
    "args": ["--stdio"],
    "filetypes": ["purescript"],
    "rootPatterns": ["bower.json", "psc-package.json", "spago.dhall"]
  }
}
```

### Python

Use one of the following:

- [coc-pyright](https://github.com/fannheyward/coc-pyright) for [Pyright](https://github.com/microsoft/pyright)
- [coc-basedpyright](https://github.com/fannheyward/coc-basedpyright) for [BasedPyright](https://github.com/DetachHead/basedpyright)
- [coc-pylsp](https://github.com/yaegassy/coc-pylsp) for [python-lsp-server](https://github.com/python-lsp/python-lsp-server)
- [coc-jedi](https://github.com/pappasam/coc-jedi) for [jedi-language-server](https://github.com/pappasam/jedi-language-server)
- [coc-ruff](https://github.com/yaegassy/coc-ruff) for [ruff-lsp](https://github.com/charliermarsh/ruff-lsp)

Or use [pyrefly](https://pyrefly.org):

```json
"languageserver": {
  "pyrefly": {
    "command": "pyrefly",
    "args": ["lsp"],
    "filetypes": ["python"],
    "rootPatterns": ["pyrefly.toml", "pyproject.toml", ".git"],
  }
},
```

### R

First, install the `languageserver` package in R:

```r
install.packages("languageserver")
```

Use the [coc-r-lsp](https://github.com/neoclide/coc-r-lsp) extension.

If [coc-r-lsp](https://github.com/neoclide/coc-r-lsp) does not work properly, add the following `languageserver` object to your configuration file (per the instructions from [REditorSupport/languageserver](https://github.com/REditorSupport/languageserver)):

```jsonc
"languageserver": {
    "R": {
        "enable": true,
        "command": "/usr/bin/R",
        "args": [
            "--slave",
            "-e",
            "languageserver::run()"
        ],
        "filetypes": [
            "r"
        ]
    }
}
```

### Robot Framework

- Install [robotframework-lsp](https://pypi.org/project/robotframework-lsp/).
- Configure Robot filetype detection in your neovim configuration file with `autocmd BufNewFile,BufRead *.robot setlocal filetype=robot`.

```jsonc
"languageserver": {
    "robotframework_ls": {
        "command": "robotframework_ls",
        "filetypes": ["robot"],
        "settings": {
         // here goes the LS configuration
         }
    }
}
```
### Racket

Using the [racket-langserver](https://github.com/jeapostrophe/racket-langserver)

- Install racket-langserver with `raco pkg install racket-langserver`.
- Add the snippet below to your coc config:

```jsonc
  "languageserver": {
    "racket": {
      "command": "racket",
      "args": [
        "-l",
        "racket-langserver"
      ],
      "filetypes": [
        "scheme", "rkt"
      ]
    }
  }
```

### Rome

- Install [`coc-rome`](https://github.com/fannheyward/coc-rome) which uses rome.
- or try [`rome`](https://github.com/romefrontend/rome) without an extension:

```jsonc
"languageserver": {
  "rome-lsp": {
    "command": "rome",
    "args": ["lsp"],
    "filetypes": [
      "javascript",
      "javascriptreact",
      "typescript",
      "typescriptreact",
      "json"
    ],
    "rootPatterns": [".config"],
    "requireRootPattern": true
  }
}
```

### Ruby

Using [coc-solargraph](https://github.com/neoclide/coc-solargraph)

Make sure solargraph is in your `$PATH` (e.g. `sudo gem install solargraph`), or use `solargraph.commandPath` to configure solargraph's executable path.

#### Using [RuboCop](https://rubocop.org):

```json
"languageserver": {
  "rubocop": {
    "command": "rubocop",
    "args": ["--lsp"],
    "filetypes": ["ruby"]
  }
}
```

#### Using [Sorbet](https://sorbet.org):

```json
"languageserver": {
  "sorbet": {
    "command": "srb",
    "args": ["tc", "--typed", "true", "--enable-all-experimental-lsp-features", "--lsp", "--disable-watchman"],
    "filetypes": ["ruby"],
    "rootPatterns": ["sorbet/config"],
    "initializationOptions": {},
    "settings": {}
  }
}
```

#### Using [Steep](https://github.com/soutaro/steep):

```json
"languageserver": {
  "steep": {
    "command": "steep",
    "args" : ["langserver"],
    "filetypes": ["ruby"]
  }
}
```

#### Using [TypeProf](https://github.com/ruby/typeprof):

```json
"languageserver": {
  "typeprof": {
    "command": "typeprof",
    "args": ["--lsp", "--stdio"],
    "filetypes": ["ruby"]
  }
}
```

#### Using [Shopify/ruby-lsp](https://github.com/Shopify/ruby-lsp):

```json
"languageserver": {
  "ruby-lsp": {
    "command": "ruby-lsp",
    "initializationOptions": {
      "enabledFeatures": {
        "codeActions": true,
        "codeLens": true,
        "completion": true,
        "definition": true,
        "diagnostics": true,
        "documentHighlights": true,
        "documentLink": true,
        "documentSymbols": true,
        "foldingRanges": true,
        "formatting": true,
        "hover": true,
        "inlayHint": true,
        "onTypeFormatting": true,
        "selectionRanges": true,
        "semanticHighlighting": true,
        "signatureHelp": true,
        "typeHierarchy": true,
        "workspaceSymbol": true
      },
      "featuresConfiguration": {
        "inlayHint": {
          "implicitHashValue": true,
          "implicitRescue": true
        }
      },
      "indexing": {
        "excludedPatterns": ["path/to/excluded/file.rb"],
        "includedPatterns": ["path/to/included/file.rb"],
        "excludedGems": ["gem1", "gem2", "etc."],
        "excludedMagicComments": ["compiled:true"]
      },
      "formatter": "auto",
      "linters": [],
      "experimentalFeaturesEnabled": false
    },
    "filetypes": ["ruby"],
  }
}
```

### Rust

- install [coc-rust-analyzer](https://github.com/fannheyward/coc-rust-analyzer) which uses `rust-analyzer`
- or install [coc-rls](https://github.com/neoclide/coc-rls/) which uses `rls`
- or try [rust-analyzer](https://github.com/rust-analyzer/rust-analyzer) without an extension:

```jsonc
"languageserver": {
  "rust": {
    "command": "rust-analyzer",
    "filetypes": ["rust"],
    "rootPatterns": ["Cargo.toml"]
  }
}
```

It's necessary to run `rustup component add rust-src` and build `rust-analyzer` from source; follow the rust-analyzer [User Manual](https://rust-analyzer.github.io/manual.html#building-from-source).

For coc-rls, don't add the configuration above in `coc-settings.json`; just run `rustup component add rls rust-analysis rust-src`.

### SQL

Using [`sql-language-server`](https://github.com/joe-re/sql-language-server)

```jsonc
"languageserver": {
  "sql": {
    "module": "/path/to/node_modules/sql-language-server/dist/bin/cli.js",
    "args": ["up", "--method", "node-ipc"],
    "filetypes": ["sql", "mysql"]
  }
}
```
The stdio option is broken by its `console.log`.

### Scala

Using [scalameta/metals](https://github.com/scalameta/metals):

Install [coc-metals](https://github.com/ckipp01/coc-metals), which automates the Metals installation and provides extra helpers.

If you'd like to use Metals without the coc-metals extension, make sure the generated metals-vim binary is available on your `$PATH`, and follow the instructions on the [Metals website](http://scalameta.org/metals/docs/editors/vim.html).

```jsonc
"languageserver": {
  "metals": {
    "command": "metals-vim",
    "rootPatterns": ["build.sbt"],
    "filetypes": ["scala", "sbt"]
  }
}
```

Note that the Dotty Language Server is no longer recommended; use Metals for Dotty/Scala 3 instead.

### Swift

[sourcekit-lsp](https://github.com/swiftlang/sourcekit-lsp) is shipped with the Swift toolchain. If you have a working Swift installation, you will already have this installed. It is also bundled with Xcode.

```jsonc
"languageserver": {
  "swift": {
    "command": "sourcekit-lsp",
    "filetypes": ["swift"],
    "rootPatterns": ["Package.swift"]
  }
}
```
### Shader Slang
Using [slangd](https://github.com/shader-slang/slang)
```jsonc
"languageserver": {
  "shaderslang": {
    "command": "slangd",
    "filetypes": ["shaderslang"],
    "rootPatterns": [".git/"]
  }
}
```

### Solidity

- Install [coc-solidity](https://github.com/qiuxiang/coc-solidity).
- Or install [@nomicfoundation/coc-solidity](https://github.com/NomicFoundation/hardhat-vscode/blob/development/server/README.md).
- or try the [LSP](https://soliditylang.org/blog/2021/12/20/solidity-0.8.11-release-announcement/) of the native binary `solc` without an extension:

```jsonc
"languageserver": {
  "solidity": {
    "command": "/path/to/solc",
    "args": [ "--lsp" ],
    "rootPatterns": [".git/"],
    "filetypes": ["solidity"]
  }
}
```
- Or try the language server from the [vscode-solidity plugin](https://github.com/juanfranblanco/vscode-solidity). Install it with `npm install -g @juanfranblanco/vscode-solidity-server`, then configure coc:

```jsonc
"languageserver": {
  "solidity": {
    "command": "vscode-solidity-server",
    "args": [ "--stdio" ],
    "rootPatterns": [".git/"],
    "filetypes": ["solidity"]
  }
}
```


### SystemVerilog

Using [svlangserver](https://github.com/imc-trading/svlangserver).

For installation, check [this section in the readme](https://github.com/imc-trading/svlangserver#installation).

Example settings file:
```jsonc
{
    "languageserver": {
        "svlangserver": {
            "module": "/INSTALLATION/PATH/lib/svlangserver.js",
            "filetypes": ["systemverilog"],
            "settings": {
                "systemverilog.includeIndexing": ["**/*.{sv,svh}"],
                "systemverilog.excludeIndexing": ["test/**/*.sv*"],
                "systemverilog.defines" : [],
                "systemverilog.launchConfiguration": "/TOOL/PATH/verilator -sv -Wall --lint-only",
                "systemverilog.formatCommand": "/TOOL/PATH/verible-verilog-format"
            }
        }
    }
}
```

### Systemd

Using [systemd-language-server](https://github.com/psacawa/systemd-language-server).

Installation: `pip install systemd-language-server`

Settings file:
```jsonc
{
    "languageserver": {
        "systemd-language-server": {
          "command": "systemd-language-server",
          "filetypes": ["systemd"]
        }
    }
}
```

### tailwindcss

Using [tailwindcss-language-server](https://github.com/tailwindlabs/tailwindcss-intellisense/tree/main/packages/tailwindcss-language-server).

```jsonc
"languageserver": {
  "tailwindcss": {
    "command": "tailwindcss-language-server",
    "filetypes": ["html", "jsx", "tsx"],
    "rootPatterns": ["tailwind.config.*"]
  }
}
```

### Terraform

Using [`Terraform-LSP`](https://github.com/juliosueiras/terraform-lsp). Build it and place it in any folder.

```jsonc
"languageserver": {
  "terraform": {
    "command": "terraform-lsp",
    "filetypes": ["terraform"],
    "initializationOptions": {}
  }
}
```

Using [`terraform-ls`](https://github.com/hashicorp/terraform-ls).

```jsonc
"languageserver": {
  "terraform": {
    "command": "terraform-ls",
    "args": ["serve"],
    "filetypes": ["terraform", "tf"],
    "initializationOptions": {}
  }
}
```

### Typst

Using [`typst-lsp`](https://github.com/nvarner/typst-lsp).

```
"languageserver": {
  "typst": {
    "command": "typst-lsp",
    "filetypes": ["typst"]
  }
}
```

### UnoCSS

Using [unocss-language-server](https://github.com/unocss/unocss/tree/main/packages-integrations/language-server)

```bash
npm install -g @unocss/language-server
```

```jsonc
"languageserver": {
  "unocss": {
    "command": "unocss-language-server",
    "args": ["--stdio"],
    "filetypes": ["vue"],
    "rootPatterns": ["uno.config.ts"],
    "settings": {
      "unocss.autocomplete.maxItems": 100
    }
  },
}
```

For the `filetypes` field, refer to https://github.com/unocss/unocss/blob/main/packages-integrations/vscode/src/constants.ts  
For the `settings` field, refer to https://github.com/unocss/unocss/blob/main/packages-integrations/vscode/README.md#configurations

### V

Using [`vls`](https://github.com/vlang/vls). Run `v ls --install` to install it.

```jsonc
"languageserver": {
  "vlang": {
    "command": "v",
    "args": ["ls"],
    "rootPatterns": ["v.mod", ".git"],
    "filetypes": ["v", "vlang"],
  }
}
```

### Vala

Using [`vala-language-server`](https://github.com/benwaffle/vala-language-server)

```jsonc
"languageserver": {
  "vala": {
    "command": "vala-language-server",
    "filetypes": ["vala"],
  }
}
```

### Vue

Using [coc-vetur](https://github.com/neoclide/coc-vetur)

    :CocInstall coc-vetur

### WebAssembly

Using [WebAssembly Language Tools](https://github.com/g-plane/wasm-language-tools).

```jsonc
"languageserver": {
  "wasm-language-tools": {
    "command": "wat_server",
    "filetypes": ["wat"]
  }
}
```

### YANG

Using [yang-lsp](https://github.com/TypeFox/yang-lsp)

Make sure `yang-language-server` is available in your `PATH`; otherwise, specify the full path to the executable.

```jsonc
"languageserver": {
  "yls": {
    "command": "yang-language-server",
    "filetypes": ["yang"],
    "rootPatterns": ["yang.settings", ".git/"],
  }
}
```

### Zig

Using [coc-zig](https://github.com/UltiRequiem/coc-zig)

    :CocInstall coc-zig



Using [`zls`](https://github.com/zigtools/zls#installation)

Make sure `zls` is available in your `PATH`; otherwise, specify the full path to the `zls` executable.

```jsonc
{
  "languageserver": {
    "zig": {
      "command": "zls",
      "filetypes": [
        "zig"
      ]
    }
  }
}
```

### vim/erb/markdown

Using [efm-langserver](https://github.com/mattn/efm-langserver)

The default location of efm-langserver's config.yaml is:

- UNIX: `$HOME/.config/efm-langserver/config.yaml`
- Windows: `%APPDATA%\efm-langserver\config.yaml`

efm-langserver config:

```yaml
languages:
  eruby:
    lint-command: 'erb -x -T - | ruby -c'
    lint-stdin: true
    lint-offset: 1
    format-command: 'htmlbeautifier'

  vim:
    lint-command: 'vint -'
    lint-stdin: true

  markdown:
    lint-command: 'markdownlint -s'
    lint-stdin: true
    lint-formats:
      - '%f:%l %m'
      - '%f:%l:%c %m'
      - '%f: %l: %m'
```

coc-settings.json:

```jsonc
"languageserver": {
  "efm": {
    "command": "efm-langserver",
    "args": [],
    // custom config path
    // "args": ["-c", "/path/to/your/config.yaml"],
    "filetypes": ["vim", "eruby", "markdown"]
  }
}
```
