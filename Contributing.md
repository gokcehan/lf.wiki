Code contributions are always welcomed in lf. If you are going to introduce a new feature, it is best to open an issue first for discussion. For bug fixes, you can simply send a pull request.

# Bug reports

Currently client log files are removed on successful exit to not clutter the environment. If you are reporting a crash, please first check if you have the log file left in the system's temporary directory from the crashing session and whether or not it has some relevant information regarding the bug. You may include this information in the issue.

If it is not a crashing bug and you still want to view the log file to track the bug while the client is still running, you may want to add a mapping to your config file such as the following:

    map ` $less /tmp/lf.${USER}.${id}.log

If you are having an issue with the server, you may try to kill all processes including the server and manually remove the socket file and then start a client again to see if the issue persists:

    killall lf; rm /tmp/lf.${USER}.sock

# Code conventions

In addition to `gofmt` and friends, we have a few conventions:

- Global variables are best avoided except when they are not. Global variable names are prefixed with `g` as in `gFooBar`. Exceptions are variables holding values of environmental variables which are prefixed with `env` as in `envFooBar` and regular expressions which are prefixed with `re` as in `reFooBar` when they are global.
- Type and function names are small case as in `fooBar` since we don't use exporting.
- For file name variables, `name`, `fname`, or `filename` should refer to the base name of the file as in `baz.txt`, and `path`, `fpath`, or `filepath` should refer to the full path of the file as in `/foo/bar/baz.txt`.

As always, when in doubt, use the surrounding code as reference.

# Adding a new option

Adding a new option usually requires the following steps:

- Add option name/type to `gOpts` struct in `opts.go`
- Add default option value to `init` function in `opts.go`
- Add option evaluation logic to `setExpr.eval` in `eval.go`
- Implement the option somewhere in the code
- Add option name to `gOptWords` in `complete.go` for tab completion
- Add option name and its default value to `Quick Reference` and `Options` sections in `doc.go`
- Run `go generate` to update the documentation
- Commit your changes and send a pull request

Options are currently grouped by their types (i.e. boolean-integer-string) and sorted alphabetically. When in doubt, you can use the surrounding code as reference.

# Adding a new builtin command

Adding a new command usually requires the following steps:

- Add default key if any to `init` function in `opts.go`
- Add command evaluation logic to `callExpr.eval` in `eval.go`
- Implement the command somewhere in the code
- Add command name to `gCmdWords` in `complete.go` for tab completion
- Add command name to `Reference` section in `doc.go`
- Run `go generate` to update the documentation
- Commit your changes and send a pull request

# Platform specific code

There are two files named `os.go` and `os_windows.go` for unix and windows specific code respectively. If you add something to either of these files but not the other, you probably break the build for the other platform. If your addition works the same in both platforms, your addition probably belongs to `main.go` instead.