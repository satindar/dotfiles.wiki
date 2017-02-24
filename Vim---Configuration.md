- `nmap 0 ^` lhs: 0 will map to rhs: ^ 
- open vimrc with `:e $MYVIMRC`
- `browse set` to view list of options to set

- `:map! <F5> 'Hello world'<CR>` map! works in insert and normal mode ?(i think)
- `:noremap <Leader>` <Leader>,` this is non-recursive

- Autocommands
```
" Bind `q` to close the buffer for help files
autocmd Filetype help nnoremap <buffer> q :q<CR>
```

- Use leader command to pre-populate current directory name and open a split (check Orenstein's dotfiles)

* Plugins
- [VimScripts - GitHub repo](https://github.com/vim-scripts)

Ctrl-P
```
Mapping	Operation
<C-k>, <C-j>	Move up or down in the CtrlP results list
<C-p>, <C-n>	Cycle through previous CtrlP searches (<C-n> goes forward
<C-t>	Open the highlighted file in a new tab
<C-s>	Open the highlighted file in a new split
<C-v>	Open the highlighted file in a new vertical split
```

Surround.vim
```
Mapping	Operation
ds<character>	Delete surrounding <character>
cs<character><new character>	Replace surrounding <character> with <new character>
ys<text-obj><character>	Surround text-object with <character>
dst	Delete surround tag (works on HTML tags)
```

Rails.vim
```
Mapping	Operation
:A	Open the "alternate" file of the current (spec for model, etc)
:AV	Open the "alternate" file in a vertical split
:RModel <tab>	Tab complete to open models by name
:RController <tab>	Tab complete to open models by name
:Rextract (visual)	Extract visual selection to a partial, replace with render
```

tComment
```
As operator (the prefix can be customized via g:tcommentMapLeaderOp1 
and g:tcommentMapLeaderOp2):

    gc{motion}   :: Toggle comments (for small comments within one line 
                    the &filetype_inline style will be used, if 
                    defined)
    gcc          :: Toggle comment for the current line
    gC{motion}   :: Comment region
    gCc          :: Comment the current line

Primary key maps:
    <c-_><c-_>   :: :TComment
    <c-_><space> :: :TComment <QUERY COMMENT-BEGIN ?COMMENT-END>
    <c-_>b       :: :TCommentBlock
    <c-_>a       :: :TCommentAs <QUERY COMMENT TYPE>
    <c-_>n       :: :TCommentAs &filetype <QUERY COUNT>
    <c-_>s       :: :TCommentAs &filetype_<QUERY COMMENT SUBTYPE>
    <c-_>i       :: :TCommentInline
    <c-_>r       :: :TCommentRight
    <c-_>p       :: Comment the current inner paragraph
```

Netrw
```
:e . # opens navigator for curent directory
- # moves up a level
<cr> # moves into a directory
```

Greplace plugin for better find and replace features
