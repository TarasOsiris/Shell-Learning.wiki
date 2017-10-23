## Awesome

* `,f` - recent files
* `,nn` - toggle tree view

## Core

* `e` - Position the cursor at the end of the word
* `i` - insert at cursor
* `I` - insert at beginning of line
* `a` - append at cursor
* `A` - append at the end of line

## Select

* `v` - select characters
* `V` - select lines

## Exit

* `Shift` + `Z` + `Z` - Save file and quit or `:x` or `:wq`
* `:q` - quit
* `:q!` - discard changes and quit
* `:w` - save changes

## Comments

* `gcc` to comment out a line (takes a count)
* `gc` to comment out the target of a motion. 
* `gcu` uncomments a set of adjacent commented lines.

## Tabs

```
map <leader>tn :tabnew<cr>
map <leader>to :tabonly<cr>
map <leader>tc :tabclose<cr>
map <leader>tm :tabmove
```

* Next tab: `g` `t`
* Prior tab: `g` `T`
* Numbered tab: `tab_num` `g` `t`

## NERDTree

### Bookmarks

`:Bookmark <bookmark-name>` - create bookmark

### Files
* `o` open in prev window
* `go` preview
* `t` open in new tab
* `T` open in new tab silently
* `i` open split
* `gi` preview split
* `s` open vsplit
* `gs` preview vsplit
