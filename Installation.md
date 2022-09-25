You can download the latest build on the [Releases](https://github.com/vanjac/chromafiler/releases) page. ChromaFiler can be downloaded as either an *installer* or a *standalone executable*. The installer is recommended, it can automatically create a Start Menu entry and extra features like context menu shortcuts. The standalone is only required if you don't have Administrator privileges on your account.

ChromaFiler currently requires Windows 8, 10, or 11 (64-bit only).

## Installation options

![The "Choose Components" screen of the installer](https://user-images.githubusercontent.com/8228102/181713000-d9d52bcc-b9a8-479b-bc4f-16c74e0f2e73.png)

- **Start Menu Shortcut:** Add a shortcut to the start menu to launch ChromaFiler.
- **Add to folder context menu:** With this option checked, when you right click a folder in Windows File Explorer you will see an option to "Open in ChromaFiler"

  ![A folder context menu including the "Open in ChromaFiler" option](https://user-images.githubusercontent.com/8228102/173205715-21cb8330-b39a-4617-ba77-7143a9e55174.png)
- **Make default file browser:** With this option checked, ChromaFiler will open all folders by default -- if you double-click a folder on your desktop, it will open in ChromaFiler instead of File Explorer. Since this option replaces built-in Windows functionality it is considered experimental and potentially dangerous, so use at your own risk.

## Preview handlers

ChromaFiler functionality can be expanded by installing other programs that come with "preview handlers" -- these are extensions included with some software that allow displaying extra content in the Preview Pane in File Explorer.

Using the [Preview Handler Association Editor](https://docs.microsoft.com/en-us/archive/blogs/toub/preview-handler-association-editor) ([archived download](https://web.archive.org/web/20190126083948/https://msdnshared.blob.core.windows.net/media/MSDNBlogsFS/prod.evol.blogs.msdn.com/CommunityServer.Components.PostAttachments/00/01/28/65/88/PreviewHandlerEditor.zip)), you can view installed preview handlers and modify them to support other file types. For example, you can extend the built-in Windows TXT Previewer to view other types of text files.

Examples:

- Microsoft Office comes with preview handlers for Word, Excel, PowerPoint, and Visio.
- [Windows Media Player](https://support.microsoft.com/en-us/windows/get-windows-media-player-81718e0d-cfce-25b1-aee3-94596b658287): As of Windows 11 this is an "optional feature" (and may be replaced soon). Installing it adds preview handlers for audio and video files, allowing you to play media within ChromaFiler. Typically these only appear if WMP is set to open the file type by default, but this can be changed with the Preview Handler Association Editor.
- [Microsoft PowerToys](https://github.com/microsoft/PowerToys) includes a collection of preview handlers. The **SVG** and **Markdown** previewers are recommended. However, the PDF preview handler is **not** recommended; it is slow and limited, and Windows 11 already comes with a built-in PDF previewer (or you can install one with [SumatraPDF](https://www.sumatrapdfreader.org/free-pdf-reader)). The **Source code** previewer is also not recommended if you use the ChromaFiler text editor.