Opening Windows
```
:new [filename]	Open a new window above the current window
:vnew [filename]	Open a new window beside the current window
:split <filename>	Edit the specified file in new window above the current window
:vsplit <filename>	Edit the specified file in new window beside the current window
:only              Close all splits other than current
```

Moving Between Windows
```
<C-w>h,j,k,l	Navigate to the window in the given direction (<C-w>j navigates down)
<C-w>H,J,K,L	Move the current window in the given direction (<C-w>J moves it down)
[count]<C-w>-	Decrease the height of the current window by count
[count]<C-w>+	Increase the height of the current window by count
[count]<C-w><	Decrease the width of the current window by count
[count]<C-w>>	Increase the width of the current window by count
<C-w>=	Equalize the width and height of all windows
```

Position Buffer Within Window
```
zz	Center the current line within the window
zt	Bring the current line to the top of the window
zb	Bring the current line to the bottom of the window
```

Window Tabs
```
:tabnew	Open a new tab
:tabedit <filename>	Edit the file with the provided name in a new tab
gt	Go to next tab (wraps around to beginning)
gT	Go to previous tab (wraps around to end)
<C-w>T	Break the current window out to a new tab
```

- `CTRL-V` is visual block mode (change a column of text)
- In visual mode use `A` to append to end of all lines selected

`:windo` command ???