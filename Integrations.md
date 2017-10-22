Below are some shell productivity tools that can be integrated into lf using regular or remote commands. Feel free to add more tools to this list as you like.

# [autojump](https://github.com/wting/autojump)

Autojump can be used to jump to a directory in lf that contains a given string:

    cmd aj $lf -remote "send $id cd '$(autojump $1)'"
    map a push :aj<space>

Note that autojump relies on shell prompts to build and update its database, so it will only be updated when you run commands outside of lf or exit from `lfcd` function.

# [fzf](https://github.com/junegunn/fzf)

You can bind keys in lf to your usual fzf commands:

    map f $vi $(fzf)

It is also possible to define commands with arguments to use with fzf:

    cmd fzf $vi $(find . -name "$1" | fzf)
    map f push :fzf<space>

If you want to jump to a file or directory in the current directory in lf using fuzzy matching, you can utilize fzf for this purpose:

    map f $lf -remote "send $id push /$(ls | fzf)<enter>"
