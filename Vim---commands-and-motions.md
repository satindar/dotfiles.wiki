* [Vimscript The Hard Way](http://learnvimscriptthehardway.stevelosh.com/)

# Basics
- pasting `:set paste` will turn off messy auto format for pasting (should set leader command from Orenstein's dotfiles)

- `A` to append at end of line
- `e` moves to the end of the word
- `b` move back a word
- `f` to find character, `t` to move until it, `;` to repeat, `,` to repeat backward (F and B to move backward)
- `CTRL-R` undo the undos

- `G` moves to bottom of file
- `17 G` go to line 17
- `gg` moves to the start of the file
- `CTRL-G`gives file and position info
- `H`igh, `M`edium, `L`ow to move within viewport


- `/` + `[search term]` searches for the term. Use `?` to move backwards. `n` to search for next instance in same direc, `N` to go the opposite. `CTRL-O` to go to older position. `CTRL-I` for newer.
- `%` on a bracket moves to the matching bracket
- `:set ic` for case insensitive search
  - 'ic' 'ignorecase' ignore upper/lower case when searching
  - 'is' 'incsearch'  show partial matches for a search phrase
  - 'hls' 'hlsearch' highlight all matching phrases
  - Prepend "no" to switch an option off:   :set noic

```
set hlsearch #maybe set as leader command
nmap <leader>h :nohlsearch<cr>
```
set smartcase
lookup how to look at search history

- `:s/old/new/g` substitution on the same line `#,#s/old/new/g` between lines
- `:%s/old/new/g` for the entire file, `:%s/old/new/gc` entire file with prompt

- `:!` for external shell commands
- visually select text then `:w [filename]` to write that text to that same file.
- `:r [filename]` to put contents of another file into current one

- `O` opens a line above the cursor, `o` opens below
- `R` replace until escape

- `:help` and `CTRL-W` to jump windows `:q` to escape help mode

- Completion: tab to complete, `CTRL-D` to show possibilities based on partial entry

- `<` and `>` to indent/unindent. `=` to reformat a line
- `d/world` delete to "world"

Text Objects `:h text-objects`
```
iw, aw	"inner word", "a word" (a word includes the space)
ip, ap	"inner paragraph", "a paragraph" ("a" includes the newline)
i), a)	"inner parenthesis", "a parenthesis" (includes the parens)
i', a'	"inner single quote", "a single quote" (includes the quotes)
i", a"	"inner double quote", "a double quote" (includes the quotes)
it, at	"inner tag", "a tag" (includes the open and closing tag) ??????????????????
```
`W` splits words by whitespace rather than by character (the default behavior)

