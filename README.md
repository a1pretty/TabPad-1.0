# TabPad-1.0
TabPad is a fast, tiny notepad for Windows 3.1, written entirely in assembly. Open up to 64 files in tabs, each up to about 8 MB. It has find and replace, undo and redo, word wrap and printing, all in a single 25 KB EXE with no extra DLLs. Needs a 386 or better.

TabPad 1.0 - a fast notepad with tabs for Windows 3.1
=====================================================

Needs Windows 3.1 and a 386 or better.

INSTALLING
  Copy TABPAD.EXE to any directory. In Program Manager choose
  File, New, Program Item and pick it. It needs no other files.
  Settings are kept in TABPAD.INI in your Windows directory.

  To open .TXT files with TabPad: in File Manager choose
  File, Associate.

TABS
  Click a tab to see that file. Click its x to close it.
  Click + for a new file. A star means "not saved yet".
  With too many tabs to fit, two arrows appear at the right.
  Starting TabPad again with a file opens it as a new tab.
  Files can be dropped on the window from File Manager.

KEYS
  Ctrl+N  new tab          Ctrl+Z  undo
  Ctrl+O  open             Ctrl+Y  redo
  Ctrl+S  save             Ctrl+X, C, V  cut, copy, paste
  Ctrl+W  close tab        Ctrl+A  select all
  Ctrl+P  print            F5      time and date
  Ctrl+F  find             F3      find next
  Ctrl+H  replace          Ctrl+G  go to line
  Ctrl+Tab, Ctrl+Shift+Tab  next, previous tab

GOOD TO KNOW
  - Up to 64 files at once, each up to about 8 MB if memory allows.
  - View, Reopen files at start is off until you choose it.
  - Saving writes TABPAD.$$$ first and then swaps it in, so a full
    disk does not cost you the old file. The disk needs room for
    both copies for a moment.
  - Files with Unix line ends keep them. A file that mixes both
    kinds is saved with normal DOS line ends.
  - The font list shows fixed-width fonts only. That is part of
    what keeps TabPad fast.
  - A change too big to remember (over 8 MB) clears Undo.
