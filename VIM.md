




**Insert <something> before each line**

`:14,20s/^/#/`

Inserts a '#' character at the start of lines 14-20

(note that the '^' character is a special search character for the start of line):


**Copy all text in a file to the system clipboard**

type **`ggVG"*y`**

`gg` goes to the top of the file.` V `enters visual mode by lines.` G `goes to the end of the file.` y `yanks (copies) the text but not to the clipboard.`" `allows you to access registers. For example `"a `provides access to register a.
The` * `is the system clipboard so` "* `provides access to the system keyboard. Therefore,` "*y `yanks into the system clipboard.



**Move all lines matching a pattern to end of file.**

`:g/pattern/m$`



**Delete all lines containing a pattern**

The ex command g is very useful for acting on lines that match a pattern. You can use it with the d command, to delete all lines that contain a particular pattern, or all lines that do not contain a pattern.

For example, 
to delete all lines containing "profile" (remove the /d to show the lines that the command will delete):

`:g/profile/d`


More complex patterns can be used, such as deleting all lines that are empty or that contain only whitespace:

`:g/^\s*$/d`

To delete all lines that do not contain a pattern, use g!, like this command to delete all lines that are not comment lines in a Vim script:

`:g!/^\s*"/d`


Note that g! is equivalent to v, so you could also do the above with:

`:v/^\s*"/d`


The next example shows use of \| ("or") to delete all lines except those that contain "error" or "warn" or "fail" (:help pattern):

`:v/error\|warn\|fail/d`




**Count number of matches of a pattern**

To count the number of matches of a pattern, use the substitute command with the n flag. 

`:%s/pattern//gn` - shows the number of times that pattern matches text in the current buffer:

`:%s/pattern//n` - Omit g to display the number of lines where the pattern matches:




**Undo recent changes**

From normal mode use the undo command:

`u:` undo last change (can be repeated to undo preceding commands)

`Ctrl-r:` Redo changes which were undone (undo the undos).


**How to Save a File in Vim**
1. Press 'i' to Insert Mode in Vim Editor. 
1. Modify the file, 
1. press [Esc] shift to the command mode 
1. press :w 
1. hit [Enter]


**How to search in VIM**

1. How to search in VIM
2. type /
3. type search term e.g. "var"
4. press enter
5. for next instance press n (for previous N)


**Show line numbers**

`:set number`


**Quit file without saving**

`:q!`


**Remove the last 8 characters of every line in Vim**

Use `:%s/.\{8}$//` to literally delete 8 characters off the end of each line.

`:` starts ex mode which lets you execute a command. 

`%` is a range that specifies that this command should operate on the whole file. 

`s` stands for substitute and is followed by a pattern and replace string in the format s/pattern/replacement/. 

Our pattern in this case is `.\{8}$` which means match any character `(.)` exactly 8 times `(\{8})` followed by the end of the line `($)` and replace it with our replacement string, which is nothing. 


**Search and replace**

Vim provides the :s (substitute) command for search and replace

Search range:

*  :s/foo/bar/g	Change each 'foo' to 'bar' in the current line.
*  :%s/foo/bar/g	Change each 'foo' to 'bar' in all the lines.
*  :5,12s/foo/bar/g	Change each 'foo' to 'bar' for all lines from line 5 to line 12 (inclusive).
*  :'a,'bs/foo/bar/g	Change each 'foo' to 'bar' for all lines from mark a to mark b inclusive
*  :.,$s/foo/bar/g	Change each 'foo' to 'bar' for all lines from the current line (.) to the last line ($) inclusive.
*  :.,+2s/foo/bar/g	Change each 'foo' to 'bar' for the current line (.) and the two next lines (+2).
*  :g/^baz/s/foo/bar/g	Change each 'foo' to 'bar' in each line starting with 'baz'.


**To cut-and-paste or copy-and-paste:**

1. Position the cursor at the beginning of the text you want to cut/copy.
1. Press v to begin character-based visual selection, or V to select whole lines, or Ctrl-v or Ctrl-q to select a block.
1. Move the cursor to the end of the text to be cut/copied. While selecting text, you can perform searches and other advanced movement.
1. Press d (delete) to cut, or y (yank) to copy.
1. Move the cursor to the desired paste location.
1. Press p to paste after the cursor, or P to paste before.



 **Entering Paste Mode**

`ESC`

`:set paste`

`press i`

`SHIFT + Insert (with a text copied on your clipboard)`


**Leaving Paste Mode**

`> ESC`

`> :set nopaste`

`> press i`

`> You pasted the text and you're able to type again`
