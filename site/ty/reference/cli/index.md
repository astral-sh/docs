# [CLI Reference](#cli-reference)

## [ty](#ty)

An extremely fast Python type checker.

### Usage

```
ty <COMMAND>
```

### Commands

[`ty check`](#ty-check) : Check a project for type errors

[`ty server`](#ty-server) : Start the language server

[`ty version`](#ty-version) : Display ty's version

[`ty explain`](#ty-explain) : Explain rules and other parts of ty

[`ty help`](#ty-help) : Print this message or the help of the given subcommand(s)

## [ty check](#ty-check)

Check a project for type errors

### Usage

```
ty check [OPTIONS] [PATH]...
```

### Arguments

[`PATHS`](#ty-check--paths) : List of files or directories to check [default: the project root]

### Options

[`--add-ignore`](#ty-check--add-ignore) : Adds `ty: ignore` comments to suppress all rule diagnostics

[`--baseline`](#ty-check--baseline) *path* : Path to a JSON diagnostic baseline (preview)

[`--color`](#ty-check--color) *when* : Control when colored output is used

```
Possible values:

- `auto`: Use color when writing to a terminal, unless overridden by the environment
- `always`: Always display colors
- `never`: Never display colors
```

[`--config`](#ty-check--config), `-c` *config-option* : A TOML `<KEY> = <VALUE>` pair (such as you might find in a `ty.toml` configuration file) overriding a specific configuration option.

```
Overrides of individual settings using this option always take precedence
over all configuration files.
```

[`--config-file`](#ty-check--config-file) *path* : The path to a `ty.toml` file to use for configuration.

```
While ty configuration can be included in a `pyproject.toml` file, it is not allowed in this context.

May also be set with the `TY_CONFIG_FILE` environment variable.
```

[`--error`](#ty-check--error) *rule* : Treat the given rule as having severity 'error'. Can be specified multiple times. Use 'all' to apply to all rules.

[`--error-on-warning`](#ty-check--error-on-warning) : Use exit code 1 if there are any warning-level diagnostics.

```
Cannot be used in combination with `--exit-zero` or `--exit-zero-on-warning`.
```

[`--exclude`](#ty-check--exclude) *exclude* : Glob patterns for files and directories to exclude from type checking.

```
The syntax is inspired by `.gitignore`. Relative patterns start at the current working directory, so `tests/` matches `./tests/` and `**/tests/` matches at any depth. A leading `/`, as in `/tests/`, denotes an absolute path.
```

[`--exclude-scripts`](#ty-check--exclude-scripts) : Exclude files containing PEP 723 inline script metadata. ty checks scripts passed explicitly on the command line unless you use `--force-exclude`. Use `--include-scripts` to disable

[`--exit-zero`](#ty-check--exit-zero) : Always use exit code 0, even when there are error-level diagnostics.

```
Cannot be used in combination with `--error-on-warning`.
```

[`--exit-zero-on-warning`](#ty-check--exit-zero-on-warning) : Use exit code 0 if there are no error-level diagnostics.

```
Cannot be used in combination with `--error-on-warning`.
```

[`--extra-search-path`](#ty-check--extra-search-path) *path* : Additional path to use as a module-resolution source (can be passed multiple times).

```
This is an advanced option that should usually only be used for first-party or third-party modules that are not installed into your Python environment in a conventional way. Use `--python` to point ty to your Python environment if it is in an unusual location.
```

[`--fix`](#ty-check--fix) : Apply fixes to resolve errors

[`--force-exclude`](#ty-check--force-exclude) : Enforce exclusions, even for paths passed to ty directly on the command-line. Use `--no-force-exclude` to disable

[`--help`](#ty-check--help), `-h` : Print help (see a summary with '-h')

[`--ignore`](#ty-check--ignore) *rule* : Disables the rule. Can be specified multiple times. Use 'all' to apply to all rules.

[`--no-progress`](#ty-check--no-progress) : Hide all progress outputs.

```
For example, spinners or progress bars.
```

[`--output-format`](#ty-check--output-format) *output-format* : The format to use for printing diagnostic messages

```
May also be set with the `TY_OUTPUT_FORMAT` environment variable.

Possible values:

- `full`: Print diagnostics verbosely, with context and helpful hints (default)
- `concise`: Print diagnostics concisely, one per line
- `gitlab`: Print diagnostics in the JSON format expected by GitLab Code Quality reports
- `github`: Print diagnostics in the format used by GitHub Actions workflow error annotations
- `junit`: Print diagnostics as a JUnit-style XML report
- `sarif`: Print diagnostics as a SARIF report
```

[`--project`](#ty-check--project) *project* : Run the command within the given project directory.

```
`pyproject.toml` and `ty.toml` files will be discovered by walking up the directory tree from the given project directory; once one is found, it is assumed to be the project root. If a project root is discovered and a virtual environment exists at `<project_root>/.venv`, it may be selected as the Python environment for the project.

Other command-line arguments (such as relative paths) will be resolved relative to the current working directory.
```

[`--python`](#ty-check--python), `--venv` *path* : Path to your project's Python environment or interpreter.

```
ty uses your Python environment to resolve third-party imports in your code.

This can be a path to:

- A Python interpreter, e.g. `.venv/bin/python3` - A virtual environment directory, e.g. `.venv` - A system Python [`sys.prefix`](https://docs.python.org/3/library/sys.html#sys.prefix) directory, e.g. `/usr`

If you're using a project management tool such as uv or you have an activated Conda or virtual environment, you should not generally need to specify this option.
```

[`--python-platform`](#ty-check--python-platform), `--platform` *platform* : Target platform to assume when resolving types.

```
This is used to specialize the type of `sys.platform` and will affect the visibility of platform-specific functions and attributes. If the value is set to `all`, no assumptions are made about the target platform. If unspecified, the current system's platform will be used.
```

[`--python-version`](#ty-check--python-version), `--target-version` *version* : Python version to assume when resolving types.

```
The Python version affects allowed syntax, type definitions of the standard library, and type definitions of first- and third-party modules that are conditional on the Python version.

If a version is not specified on the command line or in a configuration file, ty will try the following techniques in order of preference to determine a value: 1. Check for the `project.requires-python` setting in a `pyproject.toml` file and use the minimum version from the specified range 2. Try to infer the version from the configured or automatically discovered Python environment. This will often be either a project-local `.venv` or a system interpreter on `PATH`. 3. Fall back to the latest stable Python version supported by ty (see `ty check --help` output)

Possible values:

- `3.7`
- `3.8`
- `3.9`
- `3.10`
- `3.11`
- `3.12`
- `3.13`
- `3.14`
- `3.15`
```

[`--quiet`](#ty-check--quiet), `-q` : Use quiet output (or `-qq` for silent output)

[`--respect-ignore-files`](#ty-check--respect-ignore-files) : Respect file exclusions via `.gitignore` and other standard ignore files. Use `--no-respect-ignore-files` to disable

[`--typeshed`](#ty-check--typeshed), `--custom-typeshed-dir` *path* : Custom directory to use for stdlib typeshed stubs

[`--update-baseline`](#ty-check--update-baseline) : Create or update the configured diagnostic baseline (preview)

[`--verbose`](#ty-check--verbose), `-v` : Use verbose output (or `-vv` and `-vvv` for more verbose output)

[`--warn`](#ty-check--warn) *rule* : Treat the given rule as having severity 'warn'. Can be specified multiple times. Use 'all' to apply to all rules.

[`--watch`](#ty-check--watch), `-W` : Watch files for changes and recheck files related to the changed files

## [ty server](#ty-server)

Start the language server

### Usage

```
ty server
```

### Options

[`--help`](#ty-server--help), `-h` : Print help

## [ty version](#ty-version)

Display ty's version

### Usage

```
ty version [OPTIONS]
```

### Options

[`--help`](#ty-version--help), `-h` : Print help

[`--output-format`](#ty-version--output-format) *output-format* : The format in which to display the version information

```
[default: text]

Possible values:

- `text`
- `json`
```

## [ty generate-shell-completion](#ty-generate-shell-completion)

Generate shell completion

### Usage

```
ty generate-shell-completion <SHELL>
```

### Arguments

[`SHELL`](#ty-generate-shell-completion--shell)

### Options

[`--help`](#ty-generate-shell-completion--help), `-h` : Print help

## [ty explain](#ty-explain)

Explain rules and other parts of ty

### Usage

```
ty explain <COMMAND>
```

### Commands

[`ty explain rule`](#ty-explain-rule) : Explain a rule (or all rules)

[`ty explain help`](#ty-explain-help) : Print this message or the help of the given subcommand(s)

### [ty explain rule](#ty-explain-rule)

Explain a rule (or all rules)

### Usage

```
ty explain rule [OPTIONS] [RULE]
```

### Arguments

[`RULE`](#ty-explain-rule--rule) : Rule to explain

```
Defaults to all rules if omitted.
```

### Options

[`--help`](#ty-explain-rule--help), `-h` : Print help (see a summary with '-h')

[`--output-format`](#ty-explain-rule--output-format) *output-format* : Output format

```
[default: text]

Possible values:

- `text`
- `json`
```

### [ty explain help](#ty-explain-help)

Print this message or the help of the given subcommand(s)

### Usage

```
ty explain help [COMMAND]
```

## [ty help](#ty-help)

Print this message or the help of the given subcommand(s)

### Usage

```
ty help [COMMAND]
```
