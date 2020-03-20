Below are some shell tools that can be integrated into lf using regular or remote commands. Feel free to add more tools to this list as you like.

# [trash-cli](https://github.com/andreafrancia/trash-cli)

trash-cli can be used as command line interface for [FreeDesktop.org Trash specification](https://specifications.freedesktop.org/trash-spec/trashspec-latest.html). trash-cli already provides separate commands for trash operations (i.e. `trash-put`, `trash-empty`, `trash-list`, `trash-restore`, `trash-rm`) so you can simply map these commands to a key:

    cmd trash %trash-put $fx

Note that trash-cli uses the same trashcan used by KDE, GNOME, and XFCE.

# [autojump](https://github.com/wting/autojump)

autojump can be used to jump to a directory in lf that contains a given string:

    cmd aj %lf -remote "send $id cd '$(autojump $1)'"
    map a push :aj<space>

Note that autojump relies on shell prompts to build and update its database, so it will only be updated when you run commands outside of lf or exit from `lfcd` function.

# [fzf](https://github.com/junegunn/fzf)

You can bind keys in lf to your usual fzf commands:

    map f $vi $(fzf)

It is also possible to define commands with arguments to use with fzf:

    cmd fzf $vi $(find . -name "$1" | fzf)
    map f push :fzf<space>

If you want to jump to a file or directory in lf using fuzzy matching, you can utilize fzf for this purpose:

    cmd fzf_jump ${{
       res="$(find . -maxdepth 1 | fzf --reverse --header='Jump to location')"
       if [ -f "$res" ]; then
         cmd="select"
       elif [ -d "$res" ]; then
         cmd="cd"                                                       
       fi
    lf -remote "send $id $cmd \"$res\""
    }}
    map <c-f> :fzf_jump

# [vim](https://www.vim.org/) / [neovim](https://neovim.io/)

Vim script in `etc/lf.vim` only works in terminal vim and provides only a basic `:LF` command.
There is a separate vim plugin [Lf.vim](https://github.com/ptzz/lf.vim) that provides more features and can be used in gvim and neovim as well.

[vim-floaterm](https://github.com/voldikss/vim-floaterm#use-as-a-ranger-plugin) also provides a lf wrapper which allows to use lf in the nvim's floating window.

# [cp-p](https://github.com/Naheel-Azawy/cp-p)

Yet another way to copy and move showing progress but using only cp, mv, and cp-p magic

    # pasting done right
    cmd paste ${{
        send="while read -r line; do lf -remote \"send $id echo \$line\"; done && lf -remote 'send reload'"
        load=$(lf -remote 'load')
        mode=$(echo "$load" | sed -n '1p')
        srcF=$(mktemp)
        echo "$load" | sed '1d' > "$srcF"
        s='' && [ ! -w . ] && s='sudo'
        case "$mode" in
            copy) cmd='cp-p';; move) cmd='mv-p';;
        esac
        cmd="$cmd --new-line"
        $s sh -c "$cmd --backup=numbered -F \"$srcF\" . | $send && rm -f \"$srcF\" &"
        lf -remote 'send load'
        lf -remote 'send clear'
    }}

# [archivemount](https://github.com/cybernoid/archivemount)

archivemount can be used to browse archives like directories. To integrate it with lf, the "open" command can be changed as follows:

    cmd open ${{
        case "$f" in
            *.tar.bz|*.tar.bz2|*.tbz|*.tbz2|*.tar.gz|*.tgz|*.tar.xz|*.txz|*.zip|*.rar|*.iso)
                mntdir="$f-archivemount"
                [ ! -d "$mntdir" ] && {
                    mkdir "$mntdir"
                    archivemount "$f" "$mntdir"
                    echo "$mntdir" >> "/tmp/__lf_archivemount_$id"
                }
                lf -remote "send $id cd \"$mntdir\""
                lf -remote "send $id reload"
                ;;
            *)
                for f in $fx; do
                    $OPENER $f > /dev/null 2> /dev/null &
                done;;
        esac
    }}

To unmount archives after exiting, a wrapper over lf can be done like this (integrating with lfcd):

    lfcd () {
        tmp="$(mktemp)"
        fid="$(mktemp)"
        lf -command '$printf $id > '"$fid"'' -last-dir-path="$tmp" "$@"
        id="$(cat "$fid")"
        archivemount_dir="/tmp/__lf_archivemount_$id"
        if [ -f "$archivemount_dir" ]; then
            cat "$archivemount_dir" | \
                while read -r line; do
                    sudo umount "$line"
                    rmdir "$line"
                done
            rm -f "$archivemount_dir"
        fi
        if [ -f "$tmp" ]; then
            dir="$(cat "$tmp")"
            rm -f "$tmp"
            if [ -d "$dir" ]; then
                if [ "$dir" != "$(pwd)" ]; then
                    cd "$dir"
                fi
            fi
        fi
    }

# zsh file picker / directory changer

This snippet adds a a zsh key binding `Alt-k` that opens lf in a tmux split. Pressing `a` in lf adds the selected file(s) to the zsh command line as relative paths, `A` adds absolute paths. `.` changes the zsh directory.

Add this to your `.zshrc`:

~~~ zsh
_zlf() {
    emulate -L zsh
    local d=$(mktemp -d) || return 1
    {
        mkfifo -m 600 $d/fifo || return 1
        tmux split -bf zsh -c "exec {ZLE_FIFO}>$d/fifo; export ZLE_FIFO; exec lf" || return 1
        local fd
        exec {fd}<$d/fifo
        zle -Fw $fd _zlf_handler
    } always {
        rm -rf $d
    }
}
zle -N _zlf
bindkey '\ek' _zlf

_zlf_handler() {
    emulate -L zsh
    local line
    if ! read -r line <&$1; then
        zle -F $1
        exec {1}<&-
        return 1
    fi
    eval $line
    zle -R
}
zle -N _zlf_handler
~~~

If you don't use tmux, you can modify the command to open a terminal emulator window instead, but if it runs synchronously you need to add `&!` at the end to fork and disown the process.

Finally, add this to `lfrc`:

~~~
cmd zle-cd %printf 'cd %q && zle reset-prompt\n' "$PWD" >&$ZLE_FIFO

cmd zle-insert-relative %{{
    for f in $fx; do
        printf 'LBUFFER+="${LBUFFER:+ }${(q)$(realpath %q --relative-to=$PWD)}"\n' "$f" >&$ZLE_FIFO
    done
}}

cmd zle-insert-absolute %{{
    for f in $fx; do
        printf 'LBUFFER+="${LBUFFER:+ }%q"\n' "$f" >&$ZLE_FIFO
    done
}}

cmd zle-init :{{
    map . zle-cd
    map a zle-insert-relative
    map A zle-insert-absolute
}}

&[[ -n "$ZLE_FIFO" ]] && lf -remote "send $id zle-init"
~~~