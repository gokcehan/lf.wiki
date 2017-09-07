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

