# There is CJK text residue on Windows

You may enable `legacy console` in command prompt options.

See https://github.com/gokcehan/lf/issues/644

# Pressing <kbd>l</kbd> opens `firefox` instead of default text editor

Change `open` command to

```
cmd open &{{
	mimetype=$(file --brief --dereference --mime-type $f)
	defapp=$(xdg-mime query default $mimetype)
	case "$defapp" in 
	nvim.desktop)
        lf -remote "send $id \$nvim $f"
		;;
	vim.desktop)
        lf -remote "send $id \$vim $f"
		;;
	*)
		xdg-open $f
	esac
}}
```