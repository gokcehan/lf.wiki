Code contributions are always welcomed in lf. If you are going to introduce a new feature, it is best to open an issue first for discussion. For bug fixes, you can simply send a pull request.

Below are some guides given for common tasks.

# Adding a new option

Adding a new option usually requires the following steps:

- Add option name/type to `gOpts` struct in `opts.go`
- Add default option value to `init` function in `opts.go`
- Add option evaluation logic to `setExpr.eval` in `eval.go`
- Implement the option somewhere in the code
- Add option name to `gOptWords` in `comp.go` for tab completion
- Add option name and its default value to `Reference` section in `doc.go`
- Run `go generate` to update the documentation
- Commit your changes and send a pull request

Options are currently grouped by their types (i.e. boolean-integer-string) and sorted alphabetically. When in doubt, you can use the surrounding code as reference.

# Adding a new command

Adding a new command usually requires the following steps:

- Add command to `callExpr.eval` in `eval.go`
- Add default key if any to `init` function in `opts.go`
- Implement the command somewhere in the code
- Add option name to `gOptWords` in `comp.go` for tab completion
- Add command name to `Reference` section in `doc.go`
- Run `go generate` to update the documentation
- Commit your changes and send a pull request
