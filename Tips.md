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

    ${{
        w=$(tput cols)
        if [ $w -le 80 ]; then
            lf -remote "send $id set ratios 1:2"
        elif [ $w -le 160 ]; then
            lf -remote "send $id set ratios 1:2:3"
        else
            lf -remote "send $id set ratios 1:2:3:5"
        fi
    }}

# Copy or move files on client instead of server

By default `lf` saves the names of files to be copied or moved on the server first so that you can for instance copy files in one client and put them in another. If you don't need such use cases then you may consider remapping existing keys to work with selected files on the client instead of saving them on the server in advance:

    map y $cp -R $fs $(pwd)
    map d $mv $fs $(pwd)
    map p

# Do not overwrite files when copying or moving

Unfortunately POSIX `cp` and `mv` commands do not define an option related to file overwriting. However most implementations support `-n` option to avoid overwriting files with the same name. You can define a custom `put` command to use this option:

    cmd put ${{
        load=$(lf -remote 'load')
        mode=$(echo "$load" | sed -n '1p')
        list=$(echo "$load" | sed '1d')
        if [ $mode = 'copy' ]; then
            cp -n -r $list .
        elif [ $mode = 'move' ]; then
            mv -n $list .
        fi
    }}

GNU implementation also support `--backup` option to rename files with the same name which you can use instead of `-n`. See `man mv` to see which options are supported on your system.

# Asynchronous file copying and moving

You can define an asynchronous put command to do file copying and moving asynchronously:

    cmd put-async &{{
        load=$(lf -remote 'load')
        mode=$(echo "$load" | sed -n '1p')
        list=$(echo "$load" | sed '1d')
        if [ $mode = 'copy' ]; then
            cp -r $list .
        elif [ $mode = 'move' ]; then
            mv $list .
        fi
        lf -remote "send $id renew"
    }}
    map P put-async

This is useful when you are working with big files or slow disks.

# Show progress for file copying

You can use an alternative file copying program that provides progress information such as `rsync` and feed this information to `lf` to display progress while coping files:

    cmd put-async &{{
        load=$(lf -remote 'load')
        mode=$(echo "$load" | sed -n '1p')
        list=$(echo "$load" | sed '1d')
        if [ $mode = 'copy' ]; then
            rsync -av --progress $list . \
            | stdbuf -i0 -o0 -e0 tr '\r' '\n' \
            | while read line; do
                lf -remote "send $id echo $line"
            done
        elif [ $mode = 'move' ]; then
            mv $list .
        fi
        lf -remote "send $id renew"
    }}
    map P put-async

Information is shown at the bottom of the screen every second but it is overwritten for each action that also use this part of the screen.