---
title: Formatting
nav_order: 2
parent: Designer
grand_parent: Development
permalink: /en/dev/designer/formatting/
---

# Formatting
{:.no_toc}

* TOC
{:toc}

## The Format bar {#format-bar}

![The Format toolbar]({{ '/img/designer-toolbar-format-en.png' | relative_url }}){: width="393"}

The bar is unavailable until something is selected. From left to right:

- **Fill colour, line colour, text colour** — a click opens the colour picker
  and applies the colour to every selected shape. The strip under the icon
  shows the selection's current colour (chequered when the shapes differ).
- **Line width** (`0`–`9` pixels). Clicking the button re-applies the value
  it shows; the arrow beside it opens the list.
- **Bold, italic, underline**.
- **Text alignment** — left, center, right and top, middle, bottom — one
  button with a list; the button shows the current horizontal alignment.

Every change is one undo step. The bar holds only what is changed mid-drawing.
The style, font and size, line pattern and arrows are set on the *Shape* tab
of the [Properties panel]({{ '/en/dev/designer/properties/' | relative_url }}#shape-tab)
(the style in its header) and in the *Format* menu's dialogs.

## The Format menu dialogs {#dialogs}

The dialogs open from the *Format* menu or the context menu's *Format*
submenu.

| Dialog | What it sets |
|---|---|
| **Line...** | weight, colour, pattern (solid, four kinds of dashes, or no line), transparency, and the begin and end arrows: open and filled, each in three widths |
| **Fill...** | the pattern — solid, a hatch, a grid or a gradient — and the foreground and background colours, each with its transparency |
| **Text...** | font, size, style, alignment and colour of the text |
| **Behavior...** | object type (1-D or 2-D), handles and alignment box, printing, resize mode, group behaviour, double-click action |
| **Protection...** | locks: width, height, move in X and Y, rotate, delete, select, text edit, format; keep aspect ratio |
| **Document...** | page width, height and colour |
| **Layers...** | the document's layers (see [below](#layers)) |
| **Styles...** | the document's styles (see [below](#styles)) |

<img src="{{ '/img/designer-dialog-line-en.png' | relative_url }}" alt="The Line dialog" width="321"> <img src="{{ '/img/designer-dialog-fill-en.png' | relative_url }}" alt="The Fill dialog" width="428">

<img src="{{ '/img/designer-dialog-text-en.png' | relative_url }}" alt="The Text dialog" width="443"> <img src="{{ '/img/designer-dialog-document-en.png' | relative_url }}" alt="The Document dialog" width="300">

### Behavior {#behavior}

![The Behavior dialog]({{ '/img/designer-dialog-behavior-en.png' | relative_url }}){: width="551"}

On the *Object* tab:

- **Object type** — 1-D (a line or connector, with a begin and an end) or 2-D
  (a shape with a box).
- **Selection** — whether to show the object handles and the alignment box;
  **Non-printing** keeps the shape off printed output.
- **Resize mode** — what happens to the shape when the group or page around
  it is resized: *Scale with group*, *Reposition only* or *Use shape
  formula*.
- **Group** (for groups) — whether text editing applies to the group, the
  selection order (group only, group first, members first) and the display.

On the *Action* tab — the **double-click action**: the default (inherited
from the style), none, editing the text, opening the property sheet, a help
topic, or a formula of your own.

## Styles {#styles}

A style is a named set of formatting. Assign it to the selected shapes with
the list of styles in the header of the *Shape* tab of the
[Properties panel]({{ '/en/dev/designer/properties/' | relative_url }}#shape-tab). Styles cascade: a value set in the shape
itself wins over the style, and the style over its parent style. A style assigned
to a group is given to every shape inside it as well.

*Format — Styles...* manages the document's list of styles: *Add* and *Delete*
create and remove a style, and the fields on the right set the name and the
parent of the selected one. The *Line*, *Fill* and *Text* buttons open its
formatting. Those windows also show the values taken from the parent style; only
the ones you change become the style's own, and the rest still come from the
parent. Editing a style does not change values set in a shape itself. The
vertical alignment of text is not set in a style, only in the shape.

A style cannot take itself, or a style that inherits from it, as its parent.
Shapes of a deleted style are left without one. The changes take effect on *OK*
of the styles window and are undone in one step. On the tab of a
master being edited, a changed style becomes [the master's own]({{ '/en/dev/designer/stencils/' | relative_url }}#masters).

## Layers {#layers}

*Format — Layers...* (also *View — Layers...* in the context menu) manages the
document's layers.

![The Layers dialog]({{ '/img/designer-dialog-layer-en.png' | relative_url }}){: width="600"}

| Column | Purpose |
|---|---|
| Name | the layer's name; this is also where it is renamed |
| Visible | hides the layer's shapes without deleting them |
| Print | whether the layer is printed |
| Active | which layer new shapes go to |
| Lock | shapes on a locked layer cannot be selected or moved |

Below the table, *Layer attributes* sets the selected layer's colour and
transparency. *Add* and *Remove* create and delete layers.

To put existing shapes on layers, select them and choose
*Format — Layer Membership...*.

## Document properties {#document}

*Format — Document...* opens *Document Properties*: the page width, height
and colour.

## Arranging {#arrange}

![The Arrange toolbar]({{ '/img/designer-toolbar-arrange-en.png' | relative_url }}){: width="174"}

The *Arrange* bar has three buttons with lists of the same commands as the
*Shape* menu:

| Button | Commands |
|---|---|
| Align | left, right, top or bottom edges, or centres horizontally and vertically — for two or more shapes; the others align to the first selected. *Distribute Horizontally* and *Vertically* — for three or more shapes: the outermost two stay put and the rest move so the gaps between the shapes are equal |
| Order and group | Bring to Front, Send to Back, Group, Ungroup, Regroup |
| Rotate and flip | 90° right and left, flip horizontal and vertical |
