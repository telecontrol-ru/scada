---
title: Files
nav_order: 11.5
parent: Client
permalink: /en/client/files/
---

# Files
{:.no_toc}

* TOC
{:toc}

The Files panel shows the schematic files kept on the Server. You open a
schematic from it, and an engineer also uploads, renames and deletes files here.

![The Files panel]({{ '/img/files-en.png' | relative_url }})

*The Files panel: schematics in folders and at the root. The filter field keeps the matching names in the list.*

To open the panel, press the Files button on the
[section rail]({{ '/en/client/workbench/' | relative_url }}#activity-bar) or
choose *More -> Files*. The list updates itself when files are added to or
deleted from the Server; there is no separate refresh command.

## Opening a schematic {#open}

Double-click a file. The Client downloads it from the Server and opens it in the
[Display]({{ '/en/client/display/' | relative_url }}) window.

Modus (`.sde`, `.xsde`) and Vidicon (`.vds`) files open. For a file with any
other extension the Client answers "Unknown file type."

## The copy on the workstation {#local-copy}

The Client saves a downloaded file in this computer's displays folder:

| System | Folder |
|:---|:---|
| Windows | `C:\ProgramData\Telecontrol\SCADA Client` — shared by all users of the computer |
| macOS | `~/Library/Application Support/Telecontrol/SCADA Client` — separate for each user |

The *Open Displays Folder* action opens it: *Settings -> Settings... ->
Displays*.

The **Display** menu is built from this folder too: it lists only the schematics
already on the computer. On a new workstation it is empty ("&lt;No displays&gt;")
until you open schematics from the Files panel. A Modus schematic appears in the
menu at once, a Vidicon one at the next sign-in.

> **Warning.** If the file cannot be downloaded from the Server but the computer
> has a copy, the Client opens the copy and does not say so. It may be older than
> the schematic on the Server. After a loss of connection, close the schematic
> and open it again once the status bar shows that the Client is connected.

## Getting the new version of a schematic {#refresh}

The Client asks the Server for the file every time you open a schematic. A
schematic that is already open does not change, even when its file on the Server
is replaced. Close it and open it again.

Reopen a schematic that is **in a folder** on the Server from the Files panel:
the **Display** menu and saved pages look for the file at the root only, and for
such a schematic they show the earlier copy.

> **Warning.** The Server's folders are not repeated on the workstation: all
> files are saved into one folder. If two Server folders hold files of the same
> name, the second schematic downloaded replaces the copy of the first. Give
> every schematic a different name.

## Adding, renaming and deleting files {#edit}

These need the Configure right (see
[Access rights]({{ '/en/dev/users/' | relative_url }}#access-rights)); without it
the Server refuses.

* **Upload a file:** choose *Create -> File* in the context menu of a folder or
  of the panel's empty area and pick the file on your computer. If the folder
  already has a file of that name, the Server refuses: "An item of this name
  already exists here".
* **Replace a Modus file:** delete the old file and upload the new one under the
  same name. A Vidicon schematic is replaced by the
  [Designer]({{ '/en/dev/designer/' | relative_url }}) with its *File -> Publish to
  Server...* command.
* **Create a folder:** choose *Create -> Folder*. A "New Folder" appears; rename
  it.
* **Rename:** choose *Properties*, change Name on the Attributes tab and press
  Apply. Keep the file's extension: the Client tells the kind of schematic by it.
* **Delete:** choose *Delete* and confirm. A folder is deleted with everything in
  it.

Deleting on the Server does not touch the copies on workstations: the schematic
stays in the **Display** menu and opens from the computer. To remove it, delete
the file from the displays folder and sign in to the Client again.

Preparing schematic files is described in
[Displays]({{ '/en/dev/displays/' | relative_url }}), and how they are kept in
[Server files]({{ '/en/dev/server-files/' | relative_url }}).
