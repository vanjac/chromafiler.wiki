The Settings dialog can be opened in three ways:
- Clicking the Settings <img src="https://docs.microsoft.com/en-us/windows/apps/design/style/images/segoe-mdl/e713.png" width="16px" height="16px"> icon in the toolbar (if it's visible)
- Right-clicking the blank area of the title bar of any window and choosing "Settings"
- Pressing `Ctrl`+`,`

## General

![The "general" page of the Settings dialog](https://user-images.githubusercontent.com/8228102/181110331-256ca357-dc37-4e76-9f98-59b16332e5a0.png)

- **Starting folder:** The folder that appears when first launching chromabrowse, or when you middle-click / shift-click the taskbar icon. You can select any folder with a file browser or choose one of the [special folders](https://en.wikipedia.org/wiki/Special_folder) in the dropdown, which have special syntax:
  - `shell:Desktop`: Desktop folder
  - `shell:MyComputerFolder`: "This PC"
  - `shell:Links`: Links folder
  - `shell:Recent`: Recent Items
  - `shell:::{679f85cb-0220-4080-b29b-5540cc05aab6}`: Quick access (Windows 10+)
- **Default window sizes:** The default window dimensions for folders and files, given as *width x height* in pixels. If you resize a particular folder window, it will remember its size and will not be affected by this setting.
- **Show info text:** Enable the [[info text|Parts of a window]] at the top of the window
- **Show toolbar:** Enable the [[toolbar buttons|Parts of a window]] at the top of the window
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