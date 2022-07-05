# Installation

If you have go installed on your machine and want to build `lf` yourself from the source, you can use the following command:

    env CGO_ENABLED=0 GO111MODULE=on go get -u -ldflags="-s -w" github.com/gokcehan/lf

Make sure you are not inside a directory with a Go module when you run this command and also `$GOPATH/bin` is in your `$PATH` variable.

On Windows, you need to modify this command to set environment variables properly depending on your shell.

On `cmd`, you can use:

    set CGO_ENABLED=0
    set GO111MODULE=on
    go get -u -ldflags="-s -w" github.com/gokcehan/lf

On `powershell`, you can use:

    $env:CGO_ENABLED = '0'
    $env:GO111MODULE = 'on'
    go get -u -ldflags="-s -w" github.com/gokcehan/lf

Master branch is rarely broken so building from source should often be safe though new features may not always work as expected.

If you do not have go installed on your machine, you can grab one of the pre-built binaries from [releases](https://github.com/gokcehan/lf/releases) section.
These are built regularly every couple of months once there are some interesting new features and/or important bug fixes.
You can use a command similar to the following to install or update a binary from the command line:

    curl -L https://github.com/gokcehan/lf/releases/latest/download/lf-linux-amd64.tar.gz | tar xzC ~/.local/bin

Do not forget to change os (i.e. `linux`) and arch (i.e. `amd64`) values to the appropriate values for your system.
Also make sure that the extracted directory (i.e. `~/.local/bin`) exists and it is in your `$PATH` variable.

Lastly, you can see [packages](https://github.com/gokcehan/lf/wiki/Packages) wiki to see if there is a package available for your system.
Packages can be preferred since they may be easier to install and new versions are installed when you update your system.
Also some of the instructions given below may already be available with a package.

## Colors and Icons
If you are avid user, you probably expect everything running in terminal to support [Nerd Font](https://www.nerdfonts.com/) icons. `lf` has simple setup to enrich the TUI with icons and colors. To make use of it, download `colors.example`, `icons.example` from [etc](https://github.com/gokcehan/lf/blob/master/etc). Then, move them to one of the following directories without `.example`, so the files should be only named, `colors`, `icons` respectively:
> Data from: https://github.com/gokcehan/lf/issues/804#issuecomment-1133113145

| OS      | system-wide        | user-specific                     |
|---------|--------------------|-----------------------------------|
| Unix    | /etc/lf/           | ~/.config/lf/                     |
| Windows | C:\ProgramData\lf\ | C:\Users\<user>\AppData\Local\lf\ |

Then, open your `lfrc`* file and add the following two lines anywhere in the file:
```
set icons
set colors
```

\* `lfrc` file is the config file for `lf`. If you didn't yet add one, follow the same steps to get `lfrc.example` if you are on Unix and Unix-like system, or, `lfrc.cmd.example`, `lfrc.ps1.example` if you are on Windows.

# Basics

Once installed, running `lf` from shell should start `lf` in the current directory until a `quit` (default `q`) command is received:

![quit](https://media.giphy.com/media/fQMFc1EK9kYlYHYmcQ/giphy.gif)

`up` (default `k` and `<up>`) and `down` (default `j` and `<down>`) commands move up and down in the list:

![up-down](https://media.giphy.com/media/4aexPi7baUx1swsr4N/giphy.gif)

`half-up` (default `<c-u>`) and `half-down` (default `<c-d>`) commands move half a page at a time:

![half-up-down](https://media.giphy.com/media/3cWy2FvZwKV6MA3Hw1/giphy.gif)

`page-up` (default `<c-b>` and `<pgup>`) and `page-down` (default `<c-f>` and `<pgdn>`) commands move a full page at a time:

![page-up-down](https://media.giphy.com/media/69BVSuefSWwgR3A4UB/giphy.gif)

`updir` (default `h` and `<left>`) command moves to parent directory and `open` (default `l` and `<right>`) command opens the current directory or runs the default file opener on your system:

![updir-open](https://media.giphy.com/media/1khWilVlxieu4rK4cW/giphy.gif)

`top` (default `gg` and `<home>`) and `bottom` (default `G` and `<end>`) commands move to the beginning and end of the list:

![top-bottom](https://media.giphy.com/media/dIFUTdrVRM7Y72prSQ/giphy.gif)

`toggle` (default `<space>`) command toggles selection in the current file, `invert` (default `v`) command inverts selections in the current directory, and `unmark` (default `u`) command unmarks all selections:

![toggle-invert-unmark](https://media.giphy.com/media/dhjo0ChZnMkRaTgXA9/giphy.gif)

`copy` (default `y`) command copies the current file or selections, `cut` (default `d`) command cuts the current file or selections, `paste` (default `p`) command pastes the copied or cut files to the current directory, and `clear` (default `c`) command clears copied or cut files:

![yank-delete-put-clear](https://media.giphy.com/media/1j9eP2K2aAwbl3KLNT/giphy.gif)

`read` (default `:`) command reads a builtin or custom command:

![read](https://media.giphy.com/media/ir9xFlZM1z9cpDoGLo/giphy.gif)

`shell` (default `$`) command runs a command in the shell:

![shell](https://media.giphy.com/media/37nTncZlfehQl6Q3eB/giphy.gif)

`shell-pipe` (default `%`) command runs a command in the shell while piping the input from the ui and output to the ui:

![shell-pipe](https://media.giphy.com/media/9RZzRIN70lofjsuwxa/giphy.gif)

`shell-wait` (default `!`) command runs a command in the shell waits for a key press afterwards:

![shell-wait](https://media.giphy.com/media/3q1sMNb6XDR8EOdNDi/giphy.gif)

`shell-async` (default `&`) command runs a command in the background:

![shell-async](https://media.giphy.com/media/B1hN6oAFh7bw3Hg3J1/giphy.gif)

`search` (default `/`) command reads a pattern to search, `search-back` (default `?`) command searches in the opposite direction, `search-next` (default `n`) and `search-prev` (default `N`) find the next and previous file matching the pattern:

![search](https://media.giphy.com/media/pqxN1xOy2JSTDLLMQk/giphy.gif)

Some default keybindings are provided (prefixed with `z`) to toggle options or change their values:

![options](https://media.giphy.com/media/YVO0JEDh3sWXRaatf3/giphy.gif)

Some default keybindings are provided (prefixed with `s`) to change the values of `sortby` and `info` options:

![sorts](https://media.giphy.com/media/3KXbi0KRdu4kfDq9qq/giphy.gif)

Keybindings are provided to launch an editor (default `e`), a pager (default `i`), and a shell (default `w`):

![editor-pager-shell](https://media.giphy.com/media/58FNHPMoslq3Wi29Ls/giphy.gif)

# Configuration

You can download the example configuration file and customize according to your needs.
If you built from source you can simply copy this file from the repository:

    mkdir -p ~/.config/lf
    cp $GOPATH/src/github.com/gokcehan/lf/etc/lfrc.example ~/.config/lf/lfrc

Or if you installed a pre-built binary you can download this file from the repository:

    mkdir -p ~/.config/lf
    curl https://raw.githubusercontent.com/gokcehan/lf/master/etc/lfrc.example -o ~/.config/lf/lfrc

# Working Directory

`lf` starts in the current directory and changes the working directory accordingly when you move around.
On the other hand, when you quit `lf`, the launching shell remains in the starting directory.
This is a limitation of shells since it is not possible for a program to change the working directory of the parent process.
However, you can define a shell function for this purpose as a workaround if you want to stay on the last visited directory when you quit:

![lfcd](https://media.giphy.com/media/kE3fm0GzocYQkyqDVR/giphy.gif)

Example scripts are provided in the repository for common shells.
If you installed a pre-built binary you can download these example scripts from the repository:

    mkdir -p ~/.config/lf
    curl https://raw.githubusercontent.com/gokcehan/lf/master/etc/lfcd.sh -o ~/.config/lf/lfcd.sh

Then you need to source this file in your shell configuration file (e.g. `~/.bashrc`):

    LFCD="$GOPATH/src/github.com/gokcehan/lf/etc/lfcd.sh"  # source
    LFCD="/path/to/lfcd.sh"                                #  pre-built binary, make sure to use absolute path
    if [ -f "$LFCD" ]; then
        source "$LFCD"
    fi

You can also bind a key for this command if you like:

    bind '"\C-o":"lfcd\C-m"'

For other shells, see the comments in corresponding files for instructions.

# Multiple Terminals or Multiplexers

It is often useful to open a file manager in multiple paths at the same time to copy files between directories.
Instead of implementing tabs or panes, `lf` uses a server/client architecture for this purpose to fit your existing workflow.
A server process is automatically launched in the background when you run `lf` command for the first time.
This process saves the names of files to be copied or moved so that you can copy files in one client and paste them in another.
This feature requires no configuration and it can be used with either multiple terminals or a multiplexer such as `screen` or `tmux`:

![tmux](https://media.giphy.com/media/LVd3lzlMYSYDnVQbdO/giphy.gif)

# What Next?

You can read the [documentation](https://godoc.org/github.com/gokcehan/lf) for more in-depth information and the rest of the [wiki](https://github.com/gokcehan/lf/wiki) for extras.
