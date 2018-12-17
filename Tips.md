Most of the following tips assume that `ifs` option is set to `"\n"` and `shell` option is set to a posix compatible shell. You may need to adjust these to your setup accordingly.

# Dual pane single column mode

If you are used to file managers with single column directory views (e.g. midnight commander or far manager), there are a few settings you can use to get a similar feeling:

    set nopreview
    set ratios 1
    set info size:time

If you also want to have dual panes, you need to utilize a terminal multiplexer or your window manager. For `tmux` you may consider using a shell alias to automatically create dual panes: 

    alias mc='tmux split -h lf; lf'

# Dynamically set number of columns

You can check the terminal width on startup and set number of columns accordingly:

    %{{
        w=$(tput cols)
        if [ $w -le 80 ]; then
            lf -remote "send $id set ratios 1:2"
        elif [ $w -le 160 ]; then
            lf -remote "send $id set ratios 1:2:3"
        else
            lf -remote "send $id set ratios 1:2:3:5"
        fi
    }}

You can also define this as a named command (e.g. `cmd recol &{{ .. }}`) and then call it once on startup (e.g. `recol`) so it will also be available as a command.

# Copy or move files on client instead of server

By default `lf` saves the names of files to be copied or moved on the server first so that you can for instance copy files in one client and paste them in another. If you don't need such use cases then you may consider remapping existing keys to work with selected files on the client instead of saving them on the server in advance:

    map y %cp -ri $fs .
    map d %mv -i $fs .
    map p

# Make backups when copying or moving

Unfortunately POSIX `cp` and `mv` commands do not define an option to backup existing files, so the builtin `paste` command just skips existing files. However, if you have the GNU implementation, you can define a custom `paste` command to use `--backup` option with these commands:

    cmd paste %{{
        load=$(lf -remote 'load')
        mode=$(echo "$load" | sed -n '1p')
        list=$(echo "$load" | sed '1d')
        if [ $mode = 'copy' ]; then
            cp -r --backup=numbered $list .
        elif [ $mode = 'move' ]; then
            mv --backup=numbered $list .
        fi
        lf -remote 'send load'
        lf -remote 'send clear'
    }}

See `man cp` or `man mv` for more information.

# Copy and move files asynchronously

You can define an asynchronous paste command to do file copying and moving asynchronously:

    cmd paste &{{
        load=$(lf -remote 'load')
        mode=$(echo "$load" | sed -n '1p')
        list=$(echo "$load" | sed '1d')
        if [ $mode = 'copy' ]; then
            cp -rn $list .
        elif [ $mode = 'move' ]; then
            mv -n $list .
        fi
        lf -remote 'send load'
        lf -remote 'send clear'
    }}

You can also define this command with a different name (e.g. `cmd paste-async &{{ .. }}`) and then bind it to a different key (e.g. `map P paste-async`) to use it selectively.

# Show progress for file copying

You can use an alternative file copying program that provides progress information such as `rsync` and feed this information to `lf` to display progress while coping files:

    cmd paste &{{
        load=$(lf -remote 'load')
        mode=$(echo "$load" | sed -n '1p')
        list=$(echo "$load" | sed '1d')
        if [ $mode = 'copy' ]; then
            rsync -av --ignore-existing --progress $list . \
            | stdbuf -i0 -o0 -e0 tr '\r' '\n' \
            | while read line; do
                lf -remote "send $id echo $line"
            done
        elif [ $mode = 'move' ]; then
            mv -n $list .
        fi
        lf -remote 'send load'
        lf -remote 'send clear'
    }}

Information is shown at the bottom of the screen every second but it is overwritten for each action that also use this part of the screen.

# Use enviromental variable in command or mapping

You can't use environmental (shell) variables directly in mappings and internal commands. 
You have to send variable to lf from shell scope using remote call. For example - when you want to map `g G` to `cd $GOPATH` you can use:

    map gG ${{
        lf -remote "send $id cd $GOPATH"
    }}
