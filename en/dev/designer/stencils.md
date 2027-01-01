---
title: Stencils
nav_order: 3
parent: Designer
grand_parent: Development
permalink: /en/dev/designer/stencils/
---

# Stencils
{:.no_toc}

* TOC
{:toc}

A master is a ready-made symbol (a breaker, a transformer, a disconnector...)
that you place on a schematic as many times as you like. Each schematic keeps
copies of the masters used on it; shared masters are collected in stencil
libraries — *vdc* files.

## The Stencils panel {#panel}

![The Stencils panel]({{ '/img/designer-stencils-en.png' | relative_url }}){: width="262"}

The libraries are a list of headers: *Document* first — the current
schematic's masters — then every open library. Each header shows its number of
masters; clicking a header opens that library (one is open at a time, marked
`▾`; folded ones are marked `▸`). **Drag a symbol onto the schematic** to
place it.

- The search field searches every library at once; while empty it says how
  many masters there are to search (e.g. "Search 42 masters"). During a search
  each header shows its matches, and if the open library has none, the first
  one that does opens.
- The button right of the field switches every library between icons and a
  list that shows each name in full; its icon shows the current view, and the
  choice is remembered.
- In the icon view every symbol has a cell of the same size, and the cells
  fill the panel's width. A name takes at most two lines and is shortened
  with "…" when longer; hover over a symbol to see its full name.

## Stencil libraries {#libraries}

- *File — Open Stencil...* (`Ctrl+Shift+O`) opens a *vdc* library and
  unfolds it.
- *File — Open Default Stencils* (`F3`) opens every library in the folder set
  in *Tools — Options...* (*Stencils folder*).
- Saving a schematic records the list of open libraries in it; they reopen
  the next time the schematic is opened.

## Creating and editing masters {#masters}

- **From the selection**: select shapes and choose
  *Shape — Create Master from Selection*; the Designer asks for a name, and
  the new master appears in the *Document* library.
- **Editing**: double-click a master (or *Edit Master* in its context menu) to
  open it in a tab of its own. Edit the shapes as on any schematic and close
  the tab — the changes go into the master, and every instance on the
  schematic updates. Reopening the same master switches to its open tab. With
  nothing selected in the master's tab, the Properties panel shows the
  master's own properties.
- **Properties...** in the context menu — the master's name, description
  (shown in its tooltip) and icon. The panel draws each symbol from the
  master itself, so it always shows the master as it is now; the icon is
  shown only for a master that draws nothing.
- **Rename...** and **Delete** — in the same menu. Instances of a deleted
  master on the schematic lose their link to it.

Creating, deleting, renaming, editing properties of and editing a
schematic's masters are undone like any other change to the schematic.

Masters from an open *vdc* library are edited the same way — by
double-click; closing the tab writes the changes into the library and **saves
the *vdc* file at once**. Such an edit is not in the schematic's undo history:
it changes the library, not the schematic.

A style changed in a master's tab (*Format — Styles...*) becomes that master's
own when the tab is closed: a copy, such as "Busbar (2)", is added to the
schematic's styles, and the schematic's other shapes keep the old style and do
not change. An instance that has been given a style of its own keeps it too.
Styles and fonts added in the tab are carried into the schematic. A style that
no shape of the master has, and none of their styles inherits from, is not
carried over. For a library's master the styles are added to the library, not to
the schematic. An undo gives the master its old style back and leaves the copy
in the list, where it can be deleted.

## Updating masters from a reference library {#synchronize}

A schematic keeps its own copies of masters, so a master corrected in its
library does not change in schematics already drawn with it.
*File — Synchronize Stencils...* updates them: pick the reference *vdc* (or
*vds*), and every master of the schematic that came from it gets the
reference's current artwork, properties, description and icon.

- **Instances keep their master** and show the new artwork at once; values
  set in the instances themselves are untouched.
- **Nothing is added or removed**: a reference master the schematic never
  used is not added (drag it in from an open library), and a master of your
  own that the reference lacks is left alone.
- **Masters already current are skipped**; the status bar says how many were
  checked and updated, and how many reference masters are not in the
  schematic. If nothing needed updating, the undo history is unchanged.
- **One undo step** restores every updated master.

A reference file that cannot be read is reported and the schematic is left
unchanged.

## Creating a *vdc* library {#vdc}

1. *File — New Stencil Document* opens a blank library sheet.
2. Draw or paste shapes and turn them into masters with
   *Shape — Create Master from Selection*.
3. *File — Save As...* — for a library sheet the *vdc* format is selected by
   default. The library can then be opened in any schematic with
   *File — Open Stencil...*.

To change an existing library, open it as a stencil and edit masters right
in its section of the panel, or open the *vdc* file with *File — Open...* if you need to add,
rename or delete masters.
