---
title: Properties
nav_order: 1.3
parent: Development
permalink: /en/dev/properties/
---

# The Properties window
{:.no_toc}

* TOC
{:toc}

The Properties window shows and changes the parameters of one configuration
element: a data item, a group, a direction, a device, an archive, a format. To
change a parameter of many objects at once, open the
[Element Properties]({{ '/en/dev/element-properties/' | relative_url }}) table.

![The Properties window]({{ '/img/ti-parameters-en.png' | relative_url }})

*Properties of an analog object, the Limits tab.*

## Opening it {#open}

Select the element in the Objects or Hardware panel or in a table and
choose *Properties* in the context menu or in the **Item** menu.

It needs the Configure right; without it the command is not in the menu (see
[Windows and commands by right]({{ '/en/dev/users/' | relative_url }}#permission-matrix)).

## Tabs {#tabs}

Tabs are in alphabetical order. An element shows only the tabs on which it has
parameters.

| Tab | What it holds |
|:---|:---|
| Archiving | A data item's Value archive; a device's or direction's Event archive ([Archiving]({{ '/en/dev/history/' | relative_url }})) |
| Attributes | Browse Name and Name — every element has them |
| Channels | The object's device and channel: the primary input, backup input and output sections |
| Conversion | Scaling of the value received from the device |
| Display | Engineering units and the value's format |
| Filtering | Aperture and dead zone |
| Limits | The limits of an analog object |
| Misc | Parameters that belong to no other group |
| Simulation | The Simulation flag and the Simulation signal ([Simulated signals]({{ '/en/dev/simulation/' | relative_url }})) |

Each object parameter is described in
[Data items]({{ '/en/dev/data-items/' | relative_url }}), and the parameters of
directions and devices in [Equipment]({{ '/en/dev/devices/' | relative_url }}).

A device may have two more tabs, for viewing only: Address map
([how to read it]({{ '/en/dev/devices/' | relative_url }}#address-map)) and Limits — the
limits of the device's analog objects.

## Changing parameters {#edit}

1. Type or choose the new values. You can move to another tab: the changes stay
   in the window. Until they are written, a dot with the tooltip "Unsaved
   changes" stands by the element's name.
2. Press Apply to write the changes to the Server, or Revert to bring back the
   previous values.

Limits can be changed only if you also hold the Control right; without it they
are shown but cannot be edited.

If you close the window without pressing Apply, the Client asks: "“…” has changes
that were not applied. Apply them before closing?"

* Apply — write the changes and close;
* Don't apply — close without writing;
* Cancel — return to the window.

The same question is asked when the main window is closed, when you switch to
another page, create, duplicate or delete a page, and when you sign out.

> **Caution.** The question was added in Client 2.6.8. Clients 2.6.0–2.6.4 lose
> unapplied changes in these cases without warning.

If the element is deleted, its Properties window closes by itself.
