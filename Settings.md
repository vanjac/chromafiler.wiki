The Settings dialog can be accessed by right-clicking the blank area of the title bar of any window and choosing "Settings", or by pressing `Ctrl`+`,`.

## General

![The "general" page of the Settings dialog](https://user-images.githubusercontent.com/8228102/179175633-f6825df2-22d6-4c13-9bfc-0fb9fae8ec38.png)

- **Starting folder:** The folder that first appears when launching chromabrowse. You can select any folder with a file browser or choose one of the [special folders](https://en.wikipedia.org/wiki/Special_folder) in the dropdown, which have special syntax:
  - `shell:Desktop`: Desktop folder
  - `shell:MyComputerFolder`: "This PC"
  - `shell:Links`: Links folder
  - `shell:Recent`: Recent Items
  - `shell:::{679f85cb-0220-4080-b29b-5540cc05aab6}`: Quick access (Windows 10+)
- **Default window sizes:** The default window dimensions for folders and files, given as *width x height* in pixels. If you resize a particular folder window, it will remember its size and will not be affected by this setting.
- **Use Preview Handlers:** Use installed [[Preview Handler|Installation#preview-handlers]] extensions to display previews for files (eg. PDFs)
- **Enable text editor:** Enable the (unfinished and currently non-functional) built-in text editor.
- **File Explorer options:** Open the File Explorer Options control panel. Some of these options also affect chromabrowse windows, for example:
  - *Always show icons, never thumbnails*
  - *Decrease space between items* (Windows 11)
  - *Show hidden files, folders, and drives*
  - *Hide extensions for known file types*
  - *Use check boxes to select items*

## Tray

These settings apply to the [[Tray]] window.

![The "tray" page of the Settings dialog](https://user-images.githubusercontent.com/8228102/179178523-01f77978-2ed1-425f-b745-918bd1a6a772.png)

- **Open tray on startup:** Open the tray when you log in (it may take some time).
- **Open tray:** Click this to open a new tray window, using the currently selected folder path
- **Tray folder:** The folder displayed in the tray. Similar to the [[Starting folder|Settings#General]] setting you can choose from a set of special folders in the dropdown, or browse for your own.
- **Tray direction:** Which side of the tray should windows appear when an item is selected
- **Reset tray position:** Reset the tray to the primary monitor. Applies the next time the tray is opened.