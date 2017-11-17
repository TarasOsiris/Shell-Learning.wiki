Terminal

|Keys|Action|
|-|-|
| CTRL-B | Move the cursor left |
| CTRL-F | Move the cursor right |
| CTRL-P | View the previous command (or move the cursor up)| 
| CTRL-N | View the next command (or move the cursor down) |
| CTRL-A | Move the cursor to the beginning of the line| 
| CTRL-E | Move the cursor to the end of the line |
| CTRL-W | Erase the preceding word |
| CTRL-U | Erase from cursor to beginning of line |
| CTRL-K | Erase from cursor to end of line |
| CTRL-Y | Paste erased text (for example, from CTRL-U)|

# stdin, stdout, stderr
To send standard output to stdin.txt and standard error to error.txt, use the 2> syntax, like this: `ls /fffffffff > stdin.txt 2> error.txt`