![Screenshot of the ChromaFiler text editor editing its own source code](https://user-images.githubusercontent.com/8228102/232918820-32be9adc-deac-4707-97e0-4b3e7e23b84d.png)


ChromaFiler includes a built-in text editor (called "ChromaText") allowing for quick edits without launching another program. It is intended as a simple replacement for Windows Notepad with a few extra features. (I do not plan to add more advanced features like syntax highlighting).

Most editing features can be accessed through the menu in the toolbar (<img src="https://docs.microsoft.com/en-us/windows/apps/design/style/images/segoe-mdl/e712.png" width="16px" height="16px">) or by [[keyboard shortcuts|Keyboard-Shortcuts#text-editor-shortcuts]]. For the most part it functions very similarly to Notepad, with a couple extra features:

- **Auto-indent:** When you press Enter on a line starting with some amount of whitespace, that whitespace will be carried over to the next line.
- **Indent selection:** With multiple lines selected, press Tab to add a tab character to the start of each line, and Shift+Tab to remove a tab from the start of each line.
- **Line select:** Press Ctrl+L to expand your selection to the entire line(s), allowing quick operations on lines.
- **Adjustable tab width:** See [[Settings|Settings#Text-Editor]]

## Open/Save

ChromaText does not use open/save dialog boxes. All text windows correspond to an existing file (there is no concept of an unsaved file that does not exist on the disk). This file can be manipulated through the [[Proxy|Proxy Icon]] in the window header, including renaming or dragging-and-dropping to another destination. You can also click the <img src="https://docs.microsoft.com/en-us/windows/apps/design/style/images/segoe-mdl/e973.png" width="16px" height="16px"> [[parent button|Parts of a window]] to show the file in its containing folder for additional operations, or the <img src="https://docs.microsoft.com/en-us/windows/apps/design/style/images/segoe-mdl/e74d.png" width="16px" height="16px"> delete button in the toolbar to immediately delete the file.

I'm not a fan of open/save boxes as a UI concept, and part of my goal in implementing this text editor was to demonstrate how they can be eliminated.

## Installation

When you [[install ChromaFiler|Installation]], you have the option to install "ChromaText" as a separate shortcut. The text editor is always available within ChromaFiler, but selecting this option will make it behave as its own application, with a separate icon in the taskbar, separate entry in the "Open With" dialog, etc. This can be useful if you want to use ChromaText as a Notepad replacement. It's still a part of ChromaFiler, and you can still click the [[parent button|Parts of a window]] to get to the containing folder.

If you set any file format to always open with ChromaText, that format will always be displayed using the text editor in ChromaFiler. Alternatively, you can configure the [[preview handler|preview handlers]] associations for file types.

## Scratch files

Starting ChromaText from the start menu or taskbar will create and open an empty text file on your Desktop named "scratch.txt" ([[configurable|Settings#text-editor]]). You can then rename and move this file as described above. This is the easiest way to launch the text editor without an existing file. If a scratch file is closed without saving any changes, it will be automatically deleted.

If ChromaText is already running, **shift-click** or **middle-click** its icon in the taskbar to open another scratch file.