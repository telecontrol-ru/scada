---
title: Element Properties
nav_order: 1.6
parent: Development
permalink: /en/dev/element-properties/
---

# The Element Properties table
{:.no_toc}

* TOC
{:toc}

The Element Properties table shows the parameters of every element of a group, a
direction or another section of the configuration at once. It is the convenient
place to set channels, names and other parameters of many objects in a row. The
parameters of a single element are changed in the
[Properties]({{ '/en/dev/properties/' | relative_url }}) window.

![The Element Properties table]({{ '/img/ti-element-parameters-en.png' | relative_url }})

*The table of an object group: a row is an object, a column a parameter.*

> Do not confuse it with the [Table]({{ '/en/client/table/' | relative_url }})
> window, which shows the objects' present values, not their parameters.

## Opening it {#open}

Select an object group or a direction and choose *Element Properties* in the
context menu:

![]({{ '/img/menu-parameters-elements-en.png' | relative_url }})

It needs the Configure right.

## What the table holds {#rows}

* **Rows** are the elements directly inside the selected section. The contents of
  nested groups are not shown: open the table for the nested group. The row
  header holds the element's identifier.
* **Columns** are Browse Name, Name and the parameters of every kind of element
  that can be created in this section. When an element has no such parameter, the
  cell is empty and cannot be edited.

What each parameter means is described in
[Data items]({{ '/en/dev/data-items/' | relative_url }}) and
[Equipment]({{ '/en/dev/devices/' | relative_url }}).

The *Sort* submenu of the context menu sets the order of the rows: *None*, *Alias*
or *Channel*. The choice is remembered and applies to all such tables.

## Changing parameters {#edit}

Double-click a cell and type or choose the value.

> **Caution.** The value is written to the Server as soon as you finish editing
> the cell. There are no Apply and Revert buttons as in the Properties window: to
> bring back the previous value, enter it again.

Limits can be changed only by a user who also holds the Control right: without it
the Server refuses.

### Filling by dragging {#fill}

To set a value in several rows, select the cell and drag the selection by its
lower-right corner, as in Microsoft Excel. If the cell's text ends in a number,
the number changes by itself: it grows when you drag down and falls when you drag
up. That sets, for example, channels 1, 2, 3 and so on in one action. To write
the value of the first selected cell to every row unchanged, hold *Ctrl* (*⌘* on macOS).

Check every row you filled: they have already been written.

### Context-menu commands {#menu}

* *Rename* opens the current cell for editing.
* *Copy*, *Paste* and *Delete* act on the **objects** of the selected rows, not on
  the text of the cells. *Delete* removes the objects from the configuration after
  you confirm.
* *Create* adds an element to this section.

![]({{ '/img/menu-parameters-elements-copy-en.png' | relative_url }})

*Ctrl+C* (*⌘C*) copies the text of the selected cells, for example to paste it into
a spreadsheet. Loading parameters from a file is described in
[Configuration export and import]({{ '/en/dev/excel/' | relative_url }}).
