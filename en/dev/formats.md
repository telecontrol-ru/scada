---
title: Formats
nav_order: 4.3
parent: Development
permalink: /en/dev/formats/
---

# Discrete signal formats
{:.no_toc}

* TOC
{:toc}

A format sets the words and the colour that show the two states of a discrete
object: for example, "Open" and "Closed", or "Normal" and "Alarm". One format can
be assigned to any number of objects.

![The Formats window]({{ '/img/admin-formats-en.png' | relative_url }})

*The Formats window: the labels and colours of each format's two states.*

To open the window, choose *More -> Formats*, or Formats in the
[Administration]({{ '/en/client/workbench/' | relative_url }}#administration)
mode. It needs the Configure right.

> The number of decimal places of analog objects is not set here but in the
> object's properties, in the Format and Shared format fields (see
> [Data items]({{ '/en/dev/data-items/' | relative_url }})).

## Format fields {#fields}

| Field | Purpose |
|:---|:---|
| Browse Name, Name | The name is what you choose in an object's properties |
| Label 0 | The text of state 0 (off) |
| Label 1 | The text of state 1 (on) |
| Colour 0, Colour 1 | The colour the value is written in in the [Table]({{ '/en/client/table/' | relative_url }}) window |

The labels appear wherever the Client shows the object's value, and in the control
window as the names of the two commands, so fill in both. An object without a format
shows "Off" or "On".

A colour is chosen from a list: Transparent, Black, White, Red, Green, Blue,
Yellow, Cyan, Crimson or &lt;Default&gt;. With the default colour, state 1 is
written in red and state 0 in the ordinary text colour; an object without a format
looks the same. Choose colours that can be read in both the light and the dark
scheme: black text cannot be seen on a dark background, nor white on a light one.

> On schematics, the colours of switching devices come from the schematic itself,
> not from the format (see
> [Displays]({{ '/en/dev/displays/' | relative_url }})).

## Creating and assigning a format {#create}

1. In the context menu of the Formats window, choose *Create -> Format*.
2. Set the name, the labels and both colours. In the table each change is written
   at once; in the [Properties]({{ '/en/dev/properties/' | relative_url }}) window,
   with the Apply button.
3. Open the properties of a discrete object and choose the format in the
   Parameters field. To assign it to many objects, fill the Parameters column in the
   [Element Properties]({{ '/en/dev/element-properties/' | relative_url }}) table.
4. Check both states: label 0 must match the off state. If the labels are swapped,
   check whether the object needs Inversion.

Changing a format changes how **every** object it is assigned to looks. If only
some of the objects need a different look, create a separate format for them.
