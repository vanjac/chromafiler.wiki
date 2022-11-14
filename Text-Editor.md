![Screenshot of the ChromaFiler text editor editing its own source code](https://user-images.githubusercontent.com/8228102/197649038-6500bfad-3f12-4948-aee4-36fcd574e428.png)

ChromaFiler includes a built-in text editor allowing for quick edits without launching another program. It is intended as a simple replacement for Windows Notepad with a few extra features. (I do not plan to add more advanced features like syntax highlighting).

Most editing features can be accessed through the right-click context menu or by [[keyboard shortcuts|Keyboard-Shortcuts#text-editor-shortcuts]]. For the most part it functions very similarly to Notepad. Differences are covered below.

To configure which file types are opened by the text editor, see [[Preview Handlers|Preview-Handlers#change-preview-handler-associations]].

## Additional features

- **Auto-indent:** When you press Enter on a line starting with some amount of whitespace, that whitespace will be carried over to the next line.
- **Indent selection:** With multiple lines selected, press Tab to add a tab character to the start of each line, and Shift+Tab to remove a tab from the start of each line.

## Open/Save

The ChromaFiler text editor does not use open/save dialog boxes. All text windows correspond to an existing file (there is no concept of an unsaved file that does not exist on the disk). This file can be manipulated through the [[Proxy|Proxy Icon]] in the window header, including renaming or dragging-and-dropping (while holding shift) to another destination. You can also click the <img src="https://docs.microsoft.com/en-us/windows/apps/design/style/images/segoe-mdl/e973.png" width="16px" height="16px"> [[parent button|Parts of a window]] to show the file in its containing folder for additional operations, or the <img src="https://docs.microsoft.com/en-us/windows/apps/design/style/images/segoe-mdl/e74d.png" width="16px" height="16px"> delete button in the toolbar to immediately delete the file.

I'm not a fan of open/save boxes as a UI concept, and part of my goal in implementing this text editor was to demonstrate how they can be eliminated.

## Scratch files

You can right-click the ChromaFiler icon in your taskbar and choose "New Scratch File" to create and open an empty text file on your Desktop named "scratch.txt" ([[configurable|Settings#text-editor]]). You can then rename and move this file as described above. This is the easiest way to launch the text editor without an existing file. If a scratch file is closed without saving any changes, it will be automatically deleted.

[[Instructions for adding the "New Scratch File" shortcut to your taskbar|Tips#shortcuts]]