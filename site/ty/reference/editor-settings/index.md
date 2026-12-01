# [Editor settings](#editor-settings)

The editor settings supported by ty's language server, as well as the settings specific to [ty's VS Code extension](https://marketplace.visualstudio.com/items?itemName=astral-sh.ty).

## [`configuration`](#configuration)

In-editor configuration of ty's settings. The inline settings always take precedence over the settings from configuration files, including the configuration specified with [`configurationFile`](#configurationfile).

Consult [the configuration reference](../../configuration/) for a list of all supported configuration options.

**Default value**: `null`

**Type**: `object`

**Example usage**:

```
{
  "ty.configuration": {
    "rules": {
      "unresolved-reference": "warn"
    }
  }
}
```

```
-- Neovim >=0.11:
vim.lsp.config('ty', {
  settings = {
    ty = {
      configuration = {
        rules = {
          ["unresolved-reference"] = "warn"
        }
      }
    },
  },
})

-- Neovim <0.11:
require('lspconfig').ty.setup({
  settings = {
    ty = {
      configuration = {
        rules = {
          ["unresolved-reference"] = "warn"
        }
      }
    },
  },
})
```

```
{
  "lsp": {
    "ty": {
      "settings": {
        "configuration": {
           "rules": {
            "unresolved-reference": "warn"
          }
        }
      }
    }
  }
}
```

## [`configurationFile`](#configurationfile)

The path to a `ty.toml` configuration file. ty will use the specified configuration over any automatically discovered configuration. ty will expand a tilde `~` at the start of a string to the user's home directory, as well as variables like `$A` or `${A}`.

Info

While ty configuration can be included in a `pyproject.toml` file, it is not allowed in this context.

**Default value**: `null`

**Type**: `string`

**Example usage**:

```
{
  "ty.configurationFile": "./.config/ty.toml"
}
```

```
-- Neovim >=0.11:
vim.lsp.config('ty', {
  settings = {
    ty = {
      configurationFile = "./.config/ty.toml"
    },
  },
})

-- Neovim <0.11:
require('lspconfig').ty.setup({
  settings = {
    ty = {
      configurationFile = "./.config/ty.toml"
    },
  },
})
```

```
{
  "lsp": {
    "ty": {
      "settings": {
        "configurationFile": "./.config/ty.toml"
      }
    }
  }
}
```

______________________________________________________________________

## [`disableLanguageServices`](#disablelanguageservices)

Whether to disable language services in the ty language server, such as code completion, hover, and go to definition.

This is useful if you want to use ty exclusively for type checking and want to use another language server for those features.

**Default value**: `false`

**Type**: `boolean`

**Example usage**:

```
{
  "ty.disableLanguageServices": true
}
```

```
-- Neovim >=0.11:
vim.lsp.config('ty', {
  settings = {
    ty = {
      disableLanguageServices = true,
    },
  },
})

-- Neovim <0.11:
require('lspconfig').ty.setup({
  settings = {
    ty = {
      disableLanguageServices = true,
    },
  },
})
```

```
{
  "lsp": {
    "ty": {
      "settings": {
        "disableLanguageServices": true
      }
    }
  }
}
```

______________________________________________________________________

## [`diagnosticMode`](#diagnosticmode)

Determines the scope of the diagnostics reported by the language server.

Setting this to `off` is useful if you want to use ty exclusively for the language server features like code completion, hover, go to definition, etc.

- `off`: Diagnostics are disabled.
- `openFilesOnly`: Diagnostics are reported only for files that are currently open in the editor.
- `workspace`: Diagnostics are reported for all files in the workspace.

**Default value**: `"openFilesOnly"`

**Type**: `"off" | "workspace" | "openFilesOnly"`

**Example usage**:

```
{
  "ty.diagnosticMode": "workspace"
}
```

```
-- Neovim >=0.11:
vim.lsp.config('ty', {
  settings = {
    ty = {
      diagnosticMode = 'workspace',
    },
  },
})

-- Neovim <0.11:
require('lspconfig').ty.setup({
  settings = {
    ty = {
      diagnosticMode = 'workspace',
    },
  },
})
```

```
{
  "lsp": {
    "ty": {
      "settings": {
        "diagnosticMode": "workspace"
      }
    }
  }
}
```

______________________________________________________________________

## [`showSyntaxErrors`](#showsyntaxerrors)

Whether to show syntax error diagnostics.

When using ty alongside other language servers, you can use this setting to see syntax errors from only one source.

**Default value**: `true`

**Type**: `bool`

**Example usage**:

```
{
    "ty.showSyntaxErrors": false
}
```

```
-- Neovim >=0.11:
vim.lsp.config('ty', {
  settings = {
    ty = {
      showSyntaxErrors = false,
    },
  },
})

-- Neovim <0.11:
require('lspconfig').ty.setup({
  settings = {
    ty = {
      showSyntaxErrors = false,
    },
  },
})
```

```
{
  "lsp": {
    "ty": {
      "settings": {
        "showSyntaxErrors": false
      }
    }
  }
}
```

______________________________________________________________________

## [`inlayHints`](#inlayhints)

These settings control the inline hints that ty provides in an editor.

### [`variableTypes`](#variabletypes)

Whether to show the types of variables as inline hints.

**Default value**: `true`

**Type**: `boolean`

**Example usage**:

```
{
  "ty.inlayHints.variableTypes": false
}
```

```
-- Neovim >=0.11:
vim.lsp.config('ty', {
  settings = {
    ty = {
      inlayHints = {
        variableTypes = false,
      },
    },
  },
})

-- Neovim <0.11:
require('lspconfig').ty.setup({
  settings = {
    ty = {
      inlayHints = {
        variableTypes = false,
      },
    },
  },
})
```

```
{
  "lsp": {
    "ty": {
      "settings": {
        "inlayHints": {
          "variableTypes": false
        }
      }
    }
  }
}
```

### [`callArgumentNames`](#callargumentnames)

Whether to show argument names in call expressions as inline hints.

**Default value**: `true`

**Type**: `boolean`

**Example usage**:

```
{
  "ty.inlayHints.callArgumentNames": false
}
```

```
-- Neovim >=0.11:
vim.lsp.config('ty', {
  settings = {
    ty = {
      inlayHints = {
        callArgumentNames = false,
      },
    },
  },
})

-- Neovim <0.11:
require('lspconfig').ty.setup({
  settings = {
    ty = {
      inlayHints = {
        callArgumentNames = false,
      },
    },
  },
})
```

```
{
  "lsp": {
    "ty": {
      "settings": {
        "inlayHints": {
          "callArgumentNames": false
        }
      }
    }
  }
}
```

______________________________________________________________________

## [`completions`](#completions)

These settings control how code completions offered by ty work.

### [`autoImport`](#autoimport)

Whether to include auto-import suggestions in code completions. That is, code completions will include symbols not currently in scope but available in your environment.

**Default value**: `true`

**Type**: `boolean`

**Example usage**:

```
{
  "ty.completions.autoImport": true
}
```

```
-- Neovim >=0.11:
vim.lsp.config('ty', {
  settings = {
    ty = {
      completions = {
        autoImport = true,
      },
    },
  },
})

-- Neovim <0.11:
require('lspconfig').ty.setup({
  settings = {
    ty = {
      completions = {
        autoImport = true,
      },
    },
  },
})
```

```
{
  "lsp": {
    "ty": {
      "settings": {
        "completions": {
          "autoImport": true
        }
      }
    }
  }
}
```

### [`completeFunctionParentheses`](#completefunctionparentheses)

Whether accepting a function, method, or class completion also inserts parentheses and places the cursor inside them.

**Default value**: `false`

**Type**: `boolean`

**Example usage**:

```
{
  "ty.completions.completeFunctionParentheses": true
}
```

```
-- Neovim >=0.11:
vim.lsp.config('ty', {
  settings = {
    ty = {
      completions = {
        completeFunctionParentheses = true,
      },
    },
  },
})

-- Neovim <0.11:
require('lspconfig').ty.setup({
  settings = {
    ty = {
      completions = {
        completeFunctionParentheses = true,
      },
    },
  },
})
```

```
{
  "lsp": {
    "ty": {
      "settings": {
        "completions": {
          "completeFunctionParentheses": true
        }
      }
    }
  }
}
```

______________________________________________________________________

## [VS Code specific](#vs-code-specific)

The following settings are specific to [ty's VS Code extension](https://marketplace.visualstudio.com/items?itemName=astral-sh.ty).

### [`importStrategy`](#importstrategy)

Strategy for loading the `ty` executable.

- `fromEnvironment` looks for ty using [`ty.interpreter`](#interpreter) if set. Otherwise, it uses the Python environment selected in VS Code, or the project's [configured or automatically discovered Python environment](../../modules/#python-environment) if none is selected. If the extension can't find ty in that environment, it checks `PATH` before falling back to the bundled version.
- `useBundled` uses the version bundled with the extension.

**Default value**: `"fromEnvironment"`

**Type**: `"fromEnvironment" | "useBundled"`

**Example usage**:

```
{
  "ty.importStrategy": "useBundled"
}
```

______________________________________________________________________

### [`interpreter`](#interpreter)

Path to the Python executable or environment directory the extension uses to find ty when [`ty.importStrategy`](#importstrategy) is set to `fromEnvironment`. This lookup requires Python 3.8 or later.

**Default value**: `null`

**Type**: `string`

**Example usage**:

```
{
  "ty.interpreter": "/home/user/.local/bin/python"
}
```

______________________________________________________________________

### [`path`](#path)

A list of paths to `ty` executables.

In a trusted workspace, the extension uses the first executable that exists. If none of the paths exist, the extension falls back to [`ty.importStrategy`](#importstrategy). In an untrusted workspace, this setting is ignored: the extension always uses the bundled ty executable.

**Default value**: `[]`

**Type**: `string[]`

**Example usage**:

```
{
  "ty.path": ["/home/user/.local/bin/ty"]
}
```

______________________________________________________________________

### [`trace.server`](#traceserver)

The detail level at which messages between the language server and the editor (client) are logged.

This setting is useful for debugging issues with the language server. Refer to the [troubleshooting guide](https://github.com/astral-sh/ty-vscode/blob/6cf16b4e87342a49f2bec1310a730cde8229e1d9/TROUBLESHOOTING.md) in [ty's VS Code extension](https://marketplace.visualstudio.com/items?itemName=astral-sh.ty) for more information.

**Default value**: `"off"`

**Type**: `"off" | "messages" | "verbose"`

**Example usage**:

```
{
  "ty.trace.server": "messages"
}
```

______________________________________________________________________

## [Initialization options](#initialization-options)

The following settings are read when ty is initialized in an editor. Changing them requires restarting the language server.

For VS Code users, most of these settings are defined in the `ty.*` namespace as usual, but for other editors, they would need to be provided in a separate field of the configuration that corresponds to the initialization options. Refer to the examples below for how to set these options in different editors.

### [`experimental.useUv`](#experimentaluseuv)

Control how ty uses [uv](https://docs.astral.sh/uv/):

- `off`: Do not use uv.
- `scripts`: Use uv to create and update environments for [standalone scripts](../../scripts/#in-your-editor) with [inline metadata (PEP 723)](https://peps.python.org/pep-0723/).
- `on`: Use uv for project discovery and standalone script environments.

This feature is experimental and may change. Enabling it requires [uv 0.12.3 or later](https://docs.astral.sh/uv/getting-started/installation/). All uv integrations are disabled when [`untrustedWorkspace`](#untrustedworkspace) is `true`.

**Default value**: `null`

**Type**: `"off" | "scripts" | "on"`

**Example usage**:

```
{
  "ty.experimental.useUv": "scripts"
}
```

```
-- Neovim >=0.11:
vim.lsp.config('ty', {
  init_options = {
    experimental = {
      useUv = 'scripts',
    },
  },
})

-- Neovim <0.11:
require('lspconfig').ty.setup({
  init_options = {
    experimental = {
      useUv = 'scripts',
    },
  },
})
```

```
{
  "lsp": {
    "ty": {
      "initialization_options": {
        "experimental": {
          "useUv": "scripts"
        }
      }
    }
  }
}
```

______________________________________________________________________

### [`logFile`](#logfile)

Path to the file to which the language server writes its log messages. By default, ty writes log messages to stderr.

**Default value**: `null`

**Type**: `string`

**Example usage**:

```
{
  "ty.logFile": "/path/to/ty.log"
}
```

```
-- Neovim >=0.11:
vim.lsp.config('ty', {
  init_options = {
    logFile = '/path/to/ty.log',
  },
})

-- Neovim <0.11:
require('lspconfig').ty.setup({
  init_options = {
    logFile = '/path/to/ty.log',
  },
})
```

```
{
  "lsp": {
    "ty": {
      "initialization_options": {
        "logFile": "/path/to/ty.log"
      }
    }
  }
}
```

______________________________________________________________________

### [`logLevel`](#loglevel)

The log level to use for the language server.

**Default value**: `"info"`

**Type**: `"trace" | "debug" | "info" | "warn" | "error"`

**Example usage**:

```
{
  "ty.logLevel": "debug"
}
```

```
-- Neovim >=0.11:
vim.lsp.config('ty', {
  init_options = {
    logLevel = 'debug',
  },
})

-- Neovim <0.11:
require('lspconfig').ty.setup({
  init_options = {
    logLevel = 'debug',
  },
})
```

```
{
  "lsp": {
    "ty": {
      "initialization_options": {
        "logLevel": "debug"
      }
    }
  }
}
```

______________________________________________________________________

### [`untrustedWorkspace`](#untrustedworkspace)

Whether the language server should treat the workspace as untrusted. When `true`, ty does not run external commands. This disables all uv integrations.

**Default value**: `false`

**Type**: `boolean`

**Example usage**:

The extension sets this option automatically based on [Workspace Trust](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust). There is no `ty.untrustedWorkspace` setting. Open the workspace in Restricted Mode to mark it as untrusted.

```
-- Neovim >=0.11:
vim.lsp.config('ty', {
  init_options = {
    untrustedWorkspace = true,
  },
})

-- Neovim <0.11:
require('lspconfig').ty.setup({
  init_options = {
    untrustedWorkspace = true,
  },
})
```

```
{
  "lsp": {
    "ty": {
      "initialization_options": {
        "untrustedWorkspace": true
      }
    }
  }
}
```
