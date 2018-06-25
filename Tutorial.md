# Installation

If you have go installed on your machine and want to build `lf` yourself from the source, you can use the following command:

    go get -u github.com/gokcehan/lf

Make sure `$GOPATH/bin` is in your `$PATH` variable.
Master branch is rarely broken so this method should often be safe though new features may not always work as expected.
If you like to build a static stripped binary for faster startup, you can modify the command as follows:

    env CGO_ENABLED=0 go get -u -ldflags="-s -w" github.com/gokcehan/lf

If you do not have go installed on your machine, you can grab one of the pre-built binaries from [releases](https://github.com/gokcehan/lf/releases) section.
These are built regularly every couple of weeks once there are some interesting new features and/or important bug fixes.
You can use a command similar to the following to install or update a binary from the command line:

    curl -L https://github.com/gokcehan/lf/releases/download/r1/lf-linux-amd64.tar.gz | tar xzC ~/.local/bin

Do not forget to change the release number (i.e. `r1`) to the latest release, and os (i.e. `linux`) and arch (i.e. `amd64`) values to the appropriate values for your system.
Also make sure that the extracted directory (i.e. `~/.local/bin`) exists and it is in your `$PATH` variable.

Lastly, you can see [packages](https://github.com/gokcehan/lf/wiki/Packages) wiki to see if there is a package available for your system.
Packages can be prefered since they may be easier to install and new versions are installed when you update your system.
Also some of the instructions given below may already be available with a package.

# Basics

Once installed, running `lf` from shell should start `lf` in the current directory until a `quit` (default `q`) command is received.

![quit](https://media.giphy.com/media/iqGW3bQK6LlodUpuvE/giphy.gif)

`up` (default `k` or `<up>`) and `down` (default `j` or `<down>`) commands move up and down in the list:

![up-down](https://media.giphy.com/media/4aexPi7baUx1swsr4N/giphy.gif)

`half-up` (default `<c-u>`) and `half-down` (default `<c-d>`) commands move half a page at a time:

![half-up-down](https://media.giphy.com/media/3cWy2FvZwKV6MA3Hw1/giphy.gif)

`page-up` (default `<c-b>`) and `page-down` (default `<c-f>`) commands move a full page at a time:

![page-up-down](https://media.giphy.com/media/69BVSuefSWwgR3A4UB/giphy.gif)

`updir` (default `h`) command moves to parent directory and `open` (default `l`) command opens the current directory or runs the default file opener on your system:

![updir-open](https://media.giphy.com/media/1khWilVlxieu4rK4cW/giphy.gif)

`top` (default `gg`) and `bottom` (default `G`) commands move to the beginning and end of the list:

![top-bottom](https://media.giphy.com/media/dIFUTdrVRM7Y72prSQ/giphy.gif)

`toggle` (default `<space>`) command toggles selection in the current file, `invert` (default `v`) command inverts selections in the current directory, and `unmark` (default `u`) command unmarks all selections:

![toggle-invert-unmark](https://media.giphy.com/media/dhjo0ChZnMkRaTgXA9/giphy.gif)

`yank` (default `y`) command copies the current file or selections, `delete` (default `d`) command cuts the current file or selections, `put` (default `p`) command pastes the copied or cut files to the current directory, and `clear` (default `c`) command clears copied or cut files:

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
    LFCD="~/.config/lf/lfcd.sh"                            # pre-built binary
    if [ -f "$LFCD" ]; then
        source "$LFCD"
    fi

You can also bind a key for this command if you like:

    bind '"\C-o":"lfcd\C-m"'

For other shells, see the comments in corresponding files for instructions.

# File Deletion

New users are often confused by `delete` (default `d`) command which does not actually delete a file but rather it is combined with `put` (default `p`) command to move a file.
This command is named after the default vi key used for this purpose.
`lf` does not come with an actual file deletion command to avoid accidental file losses.
In the example configuration file, there are two custom commands defined to delete files.
`trash` command moves files to the `~/.trash` folder and `remove` command completely deletes files.
You may want to assign keybindings to these commands as follows after reviewing these commands and modifying them to your needs.

    map <delete> trash  # or remove

# Multiple Terminals or Multiplexers

It is often useful to open a file manager in multiple paths at the same time to copy files between directories.
Instead of implementing tabs or panes, `lf` uses a server/client architecture for this purpose to fit your existing workflow.
A server process is automatically launched in the background when you run `lf` command for the first time.
This process saves the names of files to be copied or moved so that you can copy files in one client and paste them in another.
This feature requires no configuration and it can be used with either multiple terminals or a multiplexer such as `screen` or `tmux`:

![tmux](https://media.giphy.com/media/LVd3lzlMYSYDnVQbdO/giphy.gif)

# What Next?

You can read the [documentation](https://godoc.org/github.com/gokcehan/lf) for more in-depth information and the rest of the [wiki](https://github.com/gokcehan/lf/wiki) for extras.
