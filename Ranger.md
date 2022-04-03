This page lists some [ranger](https://github.com/ranger/ranger) goodies to be used with `lf`.

# Scope

Ranger has a [scope.sh](https://github.com/ranger/ranger/blob/master/ranger/data/scope.sh) file to preview files.
You can also use this file in `lf` to some extent.
First, create a wrapper script `~/.config/lf/scope-lf-wrapper.sh` as follows:

```
#!/bin/sh
"$HOME/.config/ranger/scope.sh" "${1}" "${2}" "${3}" "" "" || true
```

Then set `previewer` option and pager mapping in `lfrc` to use this script as follows:

```
set previewer ~/.config/lf/scope-lf-wrapper.sh
map i $LESSOPEN='| ~/.config/lf/scope-lf-wrapper.sh %s' less -R $f
```

Note, ranger uses return codes for different semantics so we append `|| true` to enable caching in lf.
Also, arguments `${4}` and `${5}` are used for image previews in ranger which does not work directly in lf so they are left empty.
See also [Previews](Previews) wiki page for image previews in lf.

# Rifle

It's a quick and dirty implementation, but if you have Rifle installed it works decently.

```
cmd rifle ${{
    set -f
    rifle -l $f
    read -p "Select runner: " runner
    rifle -p $runner $f
}}
```
