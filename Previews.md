# Text Previews

### Simple text preview and metadata for media files
This covers most common use cases for users who want to use text only in their terminal.
All common text files are supported with syntax highlighting via `bat`, archive content listings and metadata for media files.
```sh
#!/usr/bin/env bash

set -o pipefail
IFS=$'\n'

FILE_PATH="$1"              # Full path to the file being previewed
PV_WIDTH="$2"               # Width of preview pane in columns
PV_HEIGHT="$3"              # Height of preview pane in lines
PV_X="$4"                   # Horizontal position of preview pane
PV_Y="$5"                   # Vertical position of preview pane
PV_MODE="$6"                # Preview mode: "preview" or "preload"

FILENAME="${FILE_PATH##*/}"                    # Filename without directory path
FILE_EXTENSION="${FILENAME##*.}"               # File extension (e.g., "PDF", "TXT")
FILE_EXTENSION_LOWER="${FILE_EXTENSION,,}"     # File extension in lowercase

# Try multiple commands until one succeeds
try() {
    "$@" 2>/dev/null && return 0
    return 1
}

# Check extension first
case "$FILE_EXTENSION_LOWER" in
    # various text files, supported with syntax highlighting via bat
    bash|c|cc|cfg|cjs|conf|cpp|css|csv|cxx|env|go|h|hh|hpp|html|htm|ini|java|js|json|ksh|kt|\
    log|md|mjs|patch|php|pl|prop|properties|py|rb|rs|rst|service|sh|sql|swift|timer|toml|\
    ts|tsv|txt|xhtml|xml|yaml|yml|zsh)
        try bat --strip-ansi=always --color=always --style=plain --line-range=:200 -- "$FILE_PATH" ||
        cat -v -- "$FILE_PATH"
        exit $?
        ;;

    # Common archive formats 
    7z|br|bz|bz2|bz3|cbr|cb7|cbt|cbz|gz|lz|lz4|lzma|rar|sz|tar|tbz|tgz|tlz|txz|tzst|xz|zst|zip)
        try ouch list -t -- "$FILE_PATH" ||
        try atool --list -- "$FILE_PATH" ||
        try bsdtar --list --file "$FILE_PATH"
        exit $?
        ;;

    pdf)
        pdfinfo -- "$FILE_PATH"
        exit $?
        ;;

    # Common audio and video formats
    aac|aifc|aiff|avi|au|flac|flv|m4a|m4v|mka|mks|mkv|mov|mp2|mp3|mp4|mpg|mpeg|oga|ogg|ogm|ogv|opus|wav|webm|wv)
    mediainfo -- "$FILE_PATH"
        exit $?
        ;;
esac

# Fall back to MIME type
MIMETYPE=$(file --mime-type -b "$FILE_PATH")    # MIME type from file command

case "$MIMETYPE" in
    text/*)
        try bat --strip-ansi=always --color=always --style=plain --line-range=:200 -- "$FILE_PATH" ||
        cat -v -- "$FILE_PATH"
        exit $?
        ;;

    image/*|video/*|audio/*)
        mediainfo -- "$FILE_PATH"
        exit $?
        ;;

    application/pdf)
        pdfinfo -- "$FILE_PATH"
        exit $?
        ;;

esac


# Fallback: show file info
echo '----- File Type Classification -----'
file --dereference --brief -- "$FILE_PATH"
exit 0
```





# Full preview with image support

### Ranger scope.sh with sixel support
This is the original scope.sh from ranger with coverage for many different formats and their optimized previews
The example image previewers above can be used as well instead of sixel in this script.


```sh

#!/usr/bin/env bash
# lf previewer script
#
# lf's previewer interface:
#   $1  file path
#   $2  width       (columns of the preview pane)
#   $3  height      (lines of the preview pane)
#   $4  x position  (horizontal offset of the preview pane)
#   $5  y position  (vertical offset of the preview pane)
#   $6  mode        ("preview" or "preload" when the preload option is enabled)
#
# Exit codes:
#   0           Output is cached by lf. The previewer will not be called again
#               for this file until lf decides the cache is stale.
#   non-zero    Output is not cached. The previewer is called again every time
#               the file is selected.
#

set -o noclobber -o noglob -o nounset -o pipefail
IFS=$'\n'

FILE_PATH="${1}"           # Full path of the highlighted file
PV_WIDTH="${2:-80}"        # Width of the preview pane (columns); default 80
PV_HEIGHT="${3:-40}"       # Height of the preview pane (lines);  default 40
# $4 x position, $5 y position, $6 mode — unused here

FILE_EXTENSION="${FILE_PATH##*.}"
FILE_EXTENSION_LOWER="$(printf "%s" "${FILE_EXTENSION}" | tr '[:upper:]' '[:lower:]')"

## Settings
HIGHLIGHT_SIZE_MAX=262143   # 256 KiB; larger files fall back to plain text
HIGHLIGHT_TABWIDTH="${HIGHLIGHT_TABWIDTH:-8}"
HIGHLIGHT_STYLE="${HIGHLIGHT_STYLE:-pablo}"
HIGHLIGHT_OPTIONS="--replace-tabs=${HIGHLIGHT_TABWIDTH} --style=${HIGHLIGHT_STYLE} ${HIGHLIGHT_OPTIONS:-}"
PYGMENTIZE_STYLE="${PYGMENTIZE_STYLE:-autumn}"
BAT_STYLE="${BAT_STYLE:-plain}"

SQLITE_TABLE_LIMIT=20   # top N tables shown; 0 = only show sqlite_master
SQLITE_ROW_LIMIT=5      # first + last N-1 rows per table; 0 = no limit

# unset the SIXEL variable to disable image preview
SIXEL=true

# ---------------------------------------------------------------------------
# handle_extension — file-extension-based dispatch
# ---------------------------------------------------------------------------
handle_extension() {
    case "${FILE_EXTENSION_LOWER}" in

        ## Archives
        a|ace|alz|arc|arj|bz|bz2|cab|cpio|deb|gz|jar|lha|lz|lzh|lzma|lzo|\
        rpm|rz|t7z|tar|tbz|tbz2|tgz|tlz|txz|tZ|tzo|war|xpi|xz|Z|zip)
            atool --list -- "${FILE_PATH}" && exit 0
            bsdtar --list --file "${FILE_PATH}" && exit 0
            exit 1
            ;;

        rar)
            ## Avoid password prompt by providing empty password
            unrar lt -p- -- "${FILE_PATH}" && exit 0
            exit 1
            ;;

        7z)
            ## Avoid password prompt by providing empty password
            7zz l -p -- "${FILE_PATH}" && exit 0
            exit 1
            ;;

        ## PDF — text conversion
        pdf)
            pdftotext -l 10 -nopgbrk -q -- "${FILE_PATH}" - \
                | fmt -w "${PV_WIDTH}" && exit 0
            mutool draw -F txt -i -- "${FILE_PATH}" 1-10 \
                | fmt -w "${PV_WIDTH}" && exit 0
            exiftool "${FILE_PATH}" && exit 0
            exit 1
            ;;

        ## BitTorrent
        torrent)
            transmission-show -- "${FILE_PATH}" && exit 0
            exit 1
            ;;

        ## OpenDocument
        odt|sxw)
            odt2txt "${FILE_PATH}" && exit 0
            pandoc -s -t markdown -- "${FILE_PATH}" && exit 0
            exit 1
            ;;

        ods|odp)
            odt2txt "${FILE_PATH}" && exit 0
            exit 1
            ;;

        ## XLSX
        xlsx)
            xlsx2csv -- "${FILE_PATH}" && exit 0
            exit 1
            ;;

        ## HTML
        htm|html|xhtml)
            w3m -dump "${FILE_PATH}" && exit 0
            lynx -dump -- "${FILE_PATH}" && exit 0
            elinks -dump "${FILE_PATH}" && exit 0
            pandoc -s -t markdown -- "${FILE_PATH}" && exit 0
            ;;

        ## JSON
        json)
            jq --color-output . "${FILE_PATH}" && exit 0
            python -m json.tool -- "${FILE_PATH}" && exit 0
            ;;

        ## Jupyter Notebooks
        ipynb)
            jupyter nbconvert --to markdown "${FILE_PATH}" --stdout \
                | bat --color=always --strip-ansi=always --style=plain \
                      --language=markdown && exit 0
            jupyter nbconvert --to markdown "${FILE_PATH}" --stdout && exit 0
            jq --color-output . "${FILE_PATH}" && exit 0
            python -m json.tool -- "${FILE_PATH}" && exit 0
            ;;

        ## Audio formats not reliably detected by file(1)
        dff|dsf|wv|wvc)
            mediainfo "${FILE_PATH}" && exit 0
            exiftool "${FILE_PATH}" && exit 0
            ;;

    esac
}

# ---------------------------------------------------------------------------
# handle_mime — MIME-type-based dispatch
# ---------------------------------------------------------------------------
handle_mime() {
    local MIMETYPE="${1}"

    case "${MIMETYPE}" in

        ## RTF and DOC
        text/rtf|*msword)
            catdoc -- "${FILE_PATH}" && exit 0
            exit 1
            ;;

        ## DOCX, ePub, FB2
        *wordprocessingml.document|*/epub+zip|*/x-fictionbook+xml)
            pandoc -s -t markdown -- "${FILE_PATH}" && exit 0
            exit 1
            ;;

        ## E-mail
        message/rfc822)
            mu view -- "${FILE_PATH}" && exit 0
            exit 1
            ;;

        ## XLS
        *ms-excel)
            xls2csv -- "${FILE_PATH}" && exit 0
            exit 1
            ;;

        ## SQLite
        *sqlite3)
            SQLITE_TABLES="$(sqlite3 "file:${FILE_PATH}?mode=ro" '.tables')" \
                || exit 1
            [ -z "${SQLITE_TABLES}" ] && { echo "Empty SQLite database." && exit 0; }

            sqlite_show_query() {
                sqlite-utils query "${FILE_PATH}" "${1}" --table --fmt fancy_grid \
                    || sqlite3 "file:${FILE_PATH}?mode=ro" "${1}" -header -column
            }

            SQLITE_ROWCOUNT_QUERY="$(
                sqlite3 "file:${FILE_PATH}?mode=ro" -noheader \
                    'SELECT group_concat(
                        "SELECT """ || name || """ AS tblname,
                        count(*) AS rowcount
                        FROM " || name,
                        " UNION ALL "
                    )
                    FROM sqlite_master
                    WHERE type="table" AND name NOT LIKE "sqlite_%";'
            )"
            sqlite_show_query \
                "SELECT tblname AS 'table', rowcount AS 'count',
                    (
                        SELECT '(' || group_concat(name, ', ') || ')'
                        FROM pragma_table_info(tblname)
                    ) AS 'columns',
                    (
                        SELECT '(' || group_concat(
                            upper(type) || (
                                CASE WHEN pk > 0 THEN ' PRIMARY KEY' ELSE '' END
                            ),
                            ', '
                        ) || ')'
                        FROM pragma_table_info(tblname)
                    ) AS 'types'
                FROM (${SQLITE_ROWCOUNT_QUERY});"

            if [ "${SQLITE_TABLE_LIMIT}" -gt 0 ] \
                && [ "${SQLITE_ROW_LIMIT}" -ge 0 ]; then

                echo && printf '>%.0s' $(seq "${PV_WIDTH}") && echo

                sqlite3 "file:${FILE_PATH}?mode=ro" -noheader \
                    "SELECT name FROM sqlite_master
                     WHERE type='table' AND name NOT LIKE 'sqlite_%'
                     LIMIT ${SQLITE_TABLE_LIMIT};" |
                while read -r SQLITE_TABLE; do
                    SQLITE_ROWCOUNT="$(
                        sqlite3 "file:${FILE_PATH}?mode=ro" -noheader \
                            "SELECT count(*) FROM ${SQLITE_TABLE}"
                    )"
                    echo

                    if [ "${SQLITE_ROW_LIMIT}" -gt 0 ] \
                        && [ "${SQLITE_ROW_LIMIT}" -lt "${SQLITE_ROWCOUNT}" ]; then

                        echo "${SQLITE_TABLE} [${SQLITE_ROW_LIMIT} of ${SQLITE_ROWCOUNT}]:"

                        SQLITE_ELLIPSIS_QUERY="$(
                            sqlite3 "file:${FILE_PATH}?mode=ro" -noheader \
                                "SELECT 'SELECT ' || group_concat(
                                    '''...''', ', '
                                )
                                FROM pragma_table_info('${SQLITE_TABLE}');"
                        )"

                        sqlite_show_query \
                            "SELECT * FROM (
                                SELECT * FROM ${SQLITE_TABLE} LIMIT 1
                            )
                            UNION ALL ${SQLITE_ELLIPSIS_QUERY} UNION ALL
                            SELECT * FROM (
                                SELECT * FROM ${SQLITE_TABLE}
                                LIMIT (${SQLITE_ROW_LIMIT} - 1)
                                OFFSET (
                                    ${SQLITE_ROWCOUNT}
                                    - (${SQLITE_ROW_LIMIT} - 1)
                                )
                            );"
                    else
                        echo "${SQLITE_TABLE} [${SQLITE_ROWCOUNT}]:"
                        sqlite_show_query "SELECT * FROM ${SQLITE_TABLE};"
                    fi
                done
            fi

            exit 0
            ;;

        ## Plain text and XML — syntax-highlighted
        text/*|*/xml)
            if [[ "$(stat --printf='%s' -- "${FILE_PATH}")" -gt "${HIGHLIGHT_SIZE_MAX}" ]]; then
                ## File too large for highlighting — let lf display it raw
                exit 2
            fi

            if [[ "$(tput colors)" -ge 256 ]]; then
                local PYGMENTIZE_FORMAT='terminal256'
                local HIGHLIGHT_FORMAT='xterm256'
            else
                local PYGMENTIZE_FORMAT='terminal'
                local HIGHLIGHT_FORMAT='ansi'
            fi

            ## highlight may not respond to SIGPIPE gracefully; '|| true'
            ## ensures exit 0 so lf can cache the partial output.
            env HIGHLIGHT_OPTIONS="${HIGHLIGHT_OPTIONS}" highlight \
                --out-format="${HIGHLIGHT_FORMAT}" \
                --force -- "${FILE_PATH}" || true && exit 0

            bat --color=always --strip-ansi=always --style="${BAT_STYLE}" \
                -- "${FILE_PATH}" || true && exit 0

            ## pygmentize may not respond to SIGPIPE gracefully; '|| true'
            ## ensures exit 0 so lf can cache the partial output.
            pygmentize -f "${PYGMENTIZE_FORMAT}" \
                -O "style=${PYGMENTIZE_STYLE}" \
                -- "${FILE_PATH}" || true && exit 0

            exit 2
            ;;

        ## DjVu — text conversion
        image/vnd.djvu)
            djvutxt "${FILE_PATH}" | fmt -w "${PV_WIDTH}" && exit 0
            exiftool "${FILE_PATH}" && exit 0
            exit 1
            ;;

        ## The previewer shows metadata by default, but will render the image if $SIXEL is true.
        image/*)
            if [ $SIXEL ]; then
                chafa -f sixel -s "$PV_WIDTH"x"$PV_HEIGHT" --animate off --polite on "${FILE_PATH}" && exit 0
            fi
            exiftool "${FILE_PATH}" && exit 0
            exit 1
            ;;

        ## Video and audio
        video/*|audio/*)
            mediainfo "${FILE_PATH}" && exit 0
            exiftool "${FILE_PATH}" && exit 0
            exit 1
            ;;

        ## ELF binaries and shared objects
        application/x-executable|application/x-pie-executable|application/x-sharedlib)
            readelf -WCa "${FILE_PATH}" && exit 0
            exit 1
            ;;

    esac
}

handle_fallback() {
    echo '----- File Type Classification -----'
    file --dereference --brief -- "${FILE_PATH}" && exit 0
}

# ---------------------------------------------------------------------------
# Main
# ---------------------------------------------------------------------------
MIMETYPE="$(file --dereference --brief --mime-type -- "${FILE_PATH}")"

handle_extension
handle_mime "${MIMETYPE}"
handle_fallback

exit 1

```


# Alternative Image Previews
### With Überzug

> [!NOTE]
> The original [Überzug](https://github.com/seebye/ueberzug) project is no longer maintained. You might want to use one of the alternative forks instead:
>
> - https://github.com/jstkdng/ueberzugpp
> - https://github.com/ueber-devel/ueberzug

If you want to use Überzug for image previews, it will be necessary to start both lf and Überzug in a wrapper script. Place a file with the following contents in your `PATH`:
```sh
#!/bin/sh
set -euf

if [ -n "${DISPLAY-}" ] && [ -z "${FIFO_UEBERZUG-}" ]; then
  export FIFO_UEBERZUG="${TMPDIR:-/tmp}/lf-ueberzug-$$"

  cleanup() {
    exec 3>&-
    rm -- "$FIFO_UEBERZUG"
  }

  mkfifo -- "$FIFO_UEBERZUG"
  # Execute ueberzug in a loop in case it crashes. Ueberzug dies if its
  # associated window is closed. This breaks image previews when using tmux and
  # reattaching to an existing session.
  while [ -p "$FIFO_UEBERZUG" ] && ! ueberzug layer -s <"$FIFO_UEBERZUG"; do :; done &
  # Open the FIFO for writing. FIFO readers receive an EOF once all writers
  # have closed their respective file descriptors. Holding a file descriptor
  # will effectively keep ueberzug alive as long as lf lives.
  exec 3>"$FIFO_UEBERZUG"
  trap cleanup EXIT

  # Start lf without passing in the file descriptor. This is done to avoid the
  # lf server being passed the file descriptor, which would cause ueberzug to
  # live longer than is strictly necessary.
  lf "$@" 3>&-
else
  exec lf "$@"
fi
```

Now, make a file named `cleaner` in the `lf` configuration directory with the following contents:
```sh
#!/bin/sh
[ -p "$FIFO_UEBERZUG" ] && printf '{"action":"remove","identifier":"preview"}\n' >"$FIFO_UEBERZUG"
```

Next, make a file named `previewer` in the `lf` configuration directory. Your previewer script may look like this:
```sh
#!/bin/sh
draw() {
  path="$(readlink -f -- "$1" | sed 's/\\/\\\\/g;s/"/\\"/g')"
  printf '{"action":"add","identifier":"preview","x":%d,"y":%d,"width":%d,"height":%d,"scaler":"contain","scaling_position_x":0.5,"scaling_position_y":0.5,"path":"%s"}\n' \
    "$x" "$y" "$width" "$height" "$path" >"$FIFO_UEBERZUG"
  exit 1
}

hash() {
  cache="$HOME/.cache/lf/$(stat --printf '%n\0%i\0%F\0%s\0%W\0%Y' -- "$(readlink -f -- "$1")" | sha256sum | cut -d' ' -f1).jpg"
}

cache() {
  if ! [ -f "$cache" ]; then
    dir="$(dirname -- "$cache")"
    [ -d "$dir" ] || mkdir -p -- "$dir"
    "$@"
  fi
  draw "$cache"
}

file="$1"
width="$2"
height="$3"
x="$4"
y="$5"

case "$(file -Lb --mime-type -- "$file")" in
  image/*)
    if [ -p "$FIFO_UEBERZUG" ]; then
      # ueberzug doesn't handle image orientation correctly
      orientation="$(magick identify -format '%[orientation]\n' -- "$file[0]")"
      if [ -n "$orientation" ] \
          && [ "$orientation" != Undefined ] \
          && [ "$orientation" != TopLeft ]; then
        hash "$file"
        cache magick -- "$file[0]" -auto-orient "$cache"
      else
        draw "$file"
      fi
    fi
    ;;
  video/*)
    if [ -p "$FIFO_UEBERZUG" ]; then
      hash "$file"
      cache ffmpegthumbnailer -i "$file" -o "$cache" -s 0
    fi
    ;;
  text/*)
    exec cat -v "$file"
    ;;
esac

file -Lb -- "$file" | fold -s -w "$width"
exit 0
```
Using a preview cache in `~/.cache/lf` is entirely optional. A path under `/tmp/` may be used instead.

Make sure all of the above files are executable. Take note that the `draw()` function exits with code 1. This is to signal `lf` not to cache the result of the previewer script so that the next time the user selects the same file the previewer script will be executed again.

Finally, place the following lines in your `lfrc`:
```
set previewer ~/.config/lf/previewer
set cleaner ~/.config/lf/cleaner
```

More extensive examples are available at the following repositories:
  * https://github.com/neeshy/lfimg
  * https://github.com/slavistan/howto-lf-image-previews
  * https://github.com/slavistan/lf-gadgets/tree/master/lf-ueberzug
  * https://github.com/OliverLew/dotfiles/tree/master/lf
  * https://github.com/cirala/lfimg
  * https://github.com/Naheel-Azawy/stpv and https://github.com/NikitaIvanovV/ctpv (Read more [here](#with-stpv-and-ctpv))



### With Kitty and Pistol

The following setup will use [kitty](https://sw.kovidgoyal.net/kitty/) to display images, and fall back to [pistol](https://github.com/doronbehar/pistol) for everything else. Other terminals like [wezterm](https://github.com/wez/wezterm), Konsole, and Ghostty also implement Kitty's image protocol, so those can be substituted if desired.

As usual, we'll specify a previewer and a cleaner in `~/.config/lf/lfrc`:

```
set previewer ~/.config/lf/previewer
set cleaner ~/.config/lf/cleaner
```

The cleaner script is `~/.config/lf/cleaner`:

```sh
#!/bin/sh
exec kitten icat --clear --stdin no --transfer-mode memory </dev/null >/dev/tty
```

And the previewer is `~/.config/lf/previewer`:

```sh
#!/bin/sh
draw() {
  kitten icat --stdin no --transfer-mode memory --place "${w}x${h}@${x}x${y}" "$1" </dev/null >/dev/tty
  exit 1
}

file="$1"
w="$2"
h="$3"
x="$4"
y="$5"

case "$(file -Lb --mime-type "$file")" in 
  image/*)
    draw "$file"
    ;;
  video/*)
    # vidthumb is from here:
    # https://raw.githubusercontent.com/duganchen/kitty-pistol-previewer/main/vidthumb
    draw "$(vidthumb "$file")"
    ;;
esac

pistol "$file"
```

Note that this example uses the [vidthumb](https://raw.githubusercontent.com/duganchen/kitty-pistol-previewer/main/vidthumb) script.

### With Sixel

If your terminal has [Sixel support](https://www.arewesixelyet.com/), you can display image previews in Sixel format:

1. Install [`chafa`](https://github.com/hpjansson/chafa) or any similar program that can convert images to Sixel.
2. Set the `previewer` option in your config file.
3. Add the following `previewer` script:

```shell
#!/bin/sh
case "$(file -Lb --mime-type -- "$1")" in
  image/*)
    chafa -f sixel -s "$2x$3" --animate off --polite on -t 1 --bg black "$1"
    ;;
  text/*)
    cat -v "$1"
    ;;
esac
```

> [!IMPORTANT]
> `lf` reserves **entire cells** for drawing the sixel image. However since the dimensions of an image may not fall exactly on cell boundaries, some cells will only be partially filled with sixel content and the rest of the cell will need to be cleared. Such clearing is actually done by `chafa` extending the sixel image with the color of the terminal (replace `--bg black` with the actual background color of your terminal) so that it fits cleanly on cell boundaries.

> [!NOTE]
> This only works partially for KDE konsole (images can't be cleaned up automatically, only by redrawing the screen with `ctrl+l`).
> In the official Sixel manual, printing new characters over an image is undefined, but most other terminals will overwrite the image.

> [!NOTE]
> Sixel previews will appear distorted if `chafa` is run in a new session (e.g. `bwrap` sandbox with the `--new-session` option). This is because `chafa` is unable to obtain the terminal cell size in pixels, which is necessary to calculate the pixel size of the Sixel image.

> [!NOTE]
> tmux does not display Sixel images over 1MB by default but you can change the limit by setting the `input-buffer-size` option.
> [!TIP]
> On Linux, terminals without Sixel support (e.g. Alacritty) can show these previews too by running `lf` under [termimg](https://github.com/thebanri/limoni/tree/main/apps/termimg) (`termimg lf`), which draws the Sixel output in a window over the terminal on X11 or Xwayland.
> It can be installed with `go install github.com/thebanri/limoni/apps/termimg@latest`.

### With stpv and ctpv

> [!NOTE]
> stpv and ctpv are no longer maintained and due to them using `lf`'s api in an unendorsed way that [actively breaks newer versions of `lf`](https://github.com/gokcehan/lf/issues/2304), their usage is no longer recommended.

[stpv](https://github.com/Naheel-Azawy/stpv) and [ctpv](https://github.com/NikitaIvanovV/ctpv) are previewer utilities made for integrating into lf.
No wrapper scripts are needed. You only need to add 4 lines in lf config to make either one of them work.

stpv is a POSIX shell script, while ctpv is a rewrite of stpv written in C.
ctpv is faster and has a few additional features.

stpv:

```
set previewer stpv
set cleaner stpvimgclr
&stpvimg --listen $id
cmd on-quit $stpvimg --end $id
```

ctpv:

```
set previewer ctpv
set cleaner ctpvclear
&ctpv -s $id
&ctpvquit $id
```

### With w3mimgdisplay

> [!NOTE]
> Previews using w3mimgdisplay are not persistent (scrolling, making selections, or moving the window will erase the image), since they are drawn directly on top of the terminal window. Unless you are a framebuffer user, it is not recommended to use w3mimgdisplay.

Make a file named `draw_img.sh` in the `lf` configuration folder with the contents below:
```sh
#!/bin/bash

clear_screen() {
    printf '\e[%sH\e[9999C\e[1J%b\e[1;%sr' \
           "$((LINES-2))" "${TMUX:+\e[2J}" "$max_items"
}

# Get a file's mime_type.
mime_type=$(file -bi "$1")

# File isn't an image file, give warning.
if [[ $mime_type != image/* ]]; then
    lf -remote "send $id echoerr 'Not an image'"
    exit
fi

w3m_paths=(/usr/{local/,}{lib,libexec,lib64,libexec64}/w3m/w3mi*)
read -r w3m _ < <(type -p w3mimgdisplay "${w3m_paths[@]}")
read -r LINES COLUMNS < <(stty size)

# Get terminal window size in pixels and set it to WIDTH and HEIGHT.
export $(xdotool getactivewindow getwindowgeometry --shell)

# Get the image size in pixels.
read -r img_width img_height < <("$w3m" <<< "5;${CACHE:-$1}")

((img_width > WIDTH)) && {
    ((img_height=img_height*WIDTH/img_width))
    ((img_width=WIDTH))
}

((img_height > HEIGHT)) && {
    ((img_width=img_width*HEIGHT/img_height))
    ((img_height=HEIGHT))
}

# Variable needed for centering image.
HALF_HEIGHT=$(expr $HEIGHT / 2)
HALF_WIDTH=$(expr $WIDTH / 2)
HALF_IMG_HEIGHT=$(expr $img_height / 2)
HALF_IMG_WIDTH=$(expr $img_width / 2)
X_POS=$(expr $HALF_WIDTH - $HALF_IMG_WIDTH)
Y_POS=$(expr $HALF_HEIGHT - $HALF_IMG_HEIGHT)

clear_screen
# Hide the cursor.
printf '\e[?25l'

# Display the image.
printf '0;1;%s;%s;%s;%s;;;;;%s\n3;\n4\n' \
    ${X_POS:-0} \
    ${Y_POS:-0} \
    "$img_width" \
    "$img_height" \
    "${CACHE:-$1}" | "$w3m" &>/dev/null

# Wait for user input.
read -ern 1

# Clear the image.
printf '6;%s;%s;%s;%s\n3;' \
    "${X_POS:-0}" \
    "${Y_POS:-0}" \
    "$WIDTH" \
    "$HEIGHT" | "$w3m" &>/dev/null

clear_screen
```

Now add key mappings corresponding to the script.
```
map - $~/.config/lf/draw_img.sh "$f"
```

And likewise for video previews:
```
cmd video_preview ${{
    cache="$(mktemp "${TMPDIR:-/tmp}/thumb_cache.XXXXX")"
    ffmpegthumbnailer -i "$f" -o "$cache" -s 0
    ~/.config/lf/draw_img.sh "$cache"
}}
map + :video_preview
```

# Sandboxing preview operations #

While the default lf configuration only previews text files, using more complex preview parsers is somewhat dangerous.
In case there is a vulnerability in a preview parser like pdftotext, it is possible to use this simple script to sandbox the previewer:

```sh
#!/bin/bash
## ~/.config/lf/previewer_sandbox

set -euo pipefail
(
    exec bwrap \
     --ro-bind /usr/bin /usr/bin \
     --ro-bind /usr/share/ /usr/share/ \
     --ro-bind /usr/lib /usr/lib \
     --ro-bind /usr/lib64 /usr/lib64 \
     --symlink /usr/bin /bin \
     --symlink /usr/bin /sbin \
     --symlink /usr/lib /lib \
     --symlink /usr/lib64 /lib64 \
     --proc /proc \
     --dev /dev  \
     --ro-bind /etc /etc \
     --ro-bind ~/.config ~/.config \
     --ro-bind ~/.cache ~/.cache \
     --ro-bind "$PWD" "$PWD" \
     --unshare-all \
     --new-session \
     bash ~/.config/lf/preview.sh "$@"
)
```
Set your previewer to the sandbox script and have your real preview script at `~/.config/lf/previewer`

```
set previewer ~/.config/lf/previewer_sandbox
```

