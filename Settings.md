The Settings dialog can be opened in three ways:
- Clicking the Settings <img src="https://docs.microsoft.com/en-us/windows/apps/design/style/images/segoe-mdl/e713.png" width="16px" height="16px"> icon in the toolbar (if it's visible)
- Right-clicking the blank area of the title bar of any window and choosing "Settings"
- Pressing `Ctrl`+`,`

## General

![The "general" page of the Settings dialog](https://user-images.githubusercontent.com/8228102/188059428-68b896bc-7b7f-44f2-94c8-3649e521a4aa.png)

- **Starting folder:** The folder that appears when first launching ChromaFiler, or when you middle-click / shift-click the taskbar icon. You can select any folder with a file browser or choose one of the [special folders](https://en.wikipedia.org/wiki/Special_folder) in the dropdown, which have special syntax:
  - `shell:Desktop`: Desktop folder
  - `shell:MyComputerFolder`: "This PC"
  - `shell:Links`: Links folder
  - `shell:Recent`: Recent Items
  - `shell:::{679f85cb-0220-4080-b29b-5540cc05aab6}`: Quick access (Windows 10+)
- **Default window sizes:** The default window dimensions for folders and files, given as *width x height* in pixels. If you resize a particular folder window, it will remember its size and will not be affected by this setting.
- **Show info text:** Enable the [[info text|Parts of a window]] at the top of the window
- **Show toolbar:** Enable the [[toolbar buttons|Parts of a window]] at the top of the window
- **Use Preview Handlers:** Use installed [[Preview Handler|Installation#preview-handlers]] extensions to display previews for files (eg. PDFs)
- **File Explorer options:** Open the File Explorer Options control panel. Some of these options also affect ChromaFiler windows, for example:
  - *Always show icons, never thumbnails*
  - *Decrease space between items* (Windows 11)
  - *Show hidden files, folders, and drives*
  - *Hide extensions for known file types*
  - *Use check boxes to select items*

## Text Editor

These settings apply to the built-in [[text editor]].

![The "text editor" page of the Settings dialog](https://user-images.githubusercontent.com/8228102/188059481-ae5f6d25-f064-45f1-b911-4396c06e893c.png)

- **Enable text editor:** All files that would normally be previewed as text files will be opened with the text editor. This also includes files without extensions. Any installed preview handlers for text files (eg. PowerToys) will _override_ the built-in text editor.
- **Font:** Adjust the text font, size, and style
- **Word wrap:** Wrap lines at the edges, avoiding horizontal scrolling (note some [[bugs|Text-Editor#known-issues]] related to this feature)
- **Auto-indent:** When enabled, whitespace at the start of lines is preserved when you press Enter
- **Scratch folder:** The folder where new [[scratch files|Text-Editor#scratch-files]] are created
  - **File name:** Default file name for new scratch files (suffix automatically added in case of duplicates)

## Tray

These settings apply to the [[Tray]] window.

![The "tray" page of the Settings dialog](https://user-images.githubusercontent.com/8228102/181693781-d027442f-c2b9-4718-974a-c8523b76b992.png)

- **Show tray:** Check this to open the tray, using the currently selected folder path
- **Open tray on startup:** Open the tray when you log in (it may take some time)
- **Tray folder:** The folder displayed in the tray. Similar to the [[Starting folder|Settings#General]] setting you can choose from a set of special folders in the dropdown, or browse for your own.
- **Tray direction:** Which side of the tray should windows appear when an item is selected
- **Reset tray position:** Move the tray back to the primary monitor