chromabrowse can be downloaded as either an installer or a standalone executable. The installer is recommended, it can automatically create a start menu entry and extra features like context menu shortcuts.

chromabrowse currently requires Windows 10 or 11 (64-bit only).

## Preview handlers

chromabrowse functionality can be expanded by installing other programs that come with "preview handlers" -- these are extensions included with some software that allow displaying extra content in the Preview Pane in File Explorer.

Using the [Preview Handler Association Editor](https://docs.microsoft.com/en-us/archive/blogs/toub/preview-handler-association-editor) ([archived download](https://web.archive.org/web/20190126083948/https://msdnshared.blob.core.windows.net/media/MSDNBlogsFS/prod.evol.blogs.msdn.com/CommunityServer.Components.PostAttachments/00/01/28/65/88/PreviewHandlerEditor.zip)), you can view installed preview handlers and modify them to support other file types. For example, you can extend the built-in Windows TXT Previewer to view other types of text files.

Examples:

- [Windows Media Player](https://support.microsoft.com/en-us/windows/get-windows-media-player-81718e0d-cfce-25b1-aee3-94596b658287): As of Windows 11 this is an "optional feature." Installing it adds preview handlers for audio and video files, allowing you to play media within chromabrowse. Typically these only appear if WMP is set to open the file type by default, but this can be changed with the Preview Handler Association Editor.
- [Microsoft PowerToys](https://github.com/microsoft/PowerToys) includes a collection of preview handlers, some of which are better than others. In particular the PDF preview handler is **not** recommended. It is slow and buggy, and Windows already comes with a built-in PDF previewer (or you can use [SumatraPDF](https://www.sumatrapdfreader.org/free-pdf-reader)). The developer files previewer is also a bit slow. By contrast the SVG and Markdown previewers work very well.
- Microsoft Office comes with preview handlers for Word, Excel, PowerPoint, and Visio