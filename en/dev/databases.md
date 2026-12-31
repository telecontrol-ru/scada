---
title: Databases
nav_order: 7.5
parent: Development
permalink: /en/dev/databases/
---

# The Databases window
{:.no_toc}

* TOC
{:toc}

The Databases window lists the Server's archives — the historical databases that
hold values and events. It shows how long each archive keeps its data and whether
values are being written to it.

![The Databases window]({{ '/img/admin-historical-dbs-en.png' | relative_url }})

*The Databases window with three archives; the first columns are in view, the rest are to the right.*

To open the window, choose *More -> Databases*, or Databases in the
[Administration]({{ '/en/client/workbench/' | relative_url }}#administration)
mode. It needs the Configure right.

Creating an archive, choosing its depth, and what happens to the data when an
archive is changed or deleted are described in
[Archiving]({{ '/en/dev/history/' | relative_url }}).

## Columns {#columns}

| Column | What it shows | Can be changed |
|:---|:---|:---:|
| Browse Name, Name | The name is what you choose in an object's properties | yes |
| Depth, days | How many days data is kept; the Server deletes anything older | yes |
| Measurement count | How many objects write values or events to this archive | no |
| Measurements written | How many values have been written since the archive last started on the Server; the count begins again from zero after a restart | no |
| Measurement write queue | How many values are waiting to be written; normally 0 | no |

The window refreshes the last three columns itself, every 5 seconds. If they are
empty, the Server returned nothing about the archive — for example, the archive
process is not running.

A change in a cell is written at once.

> **Caution.** Reducing the depth deletes the excess data at once, and it cannot be
> brought back.

## What writes to an archive {#writers}

* **Data items** with this archive chosen in the Value archive field.
* **Directions and devices** with it chosen in the Event archive field. They write
  events, not values.

The Measurement count includes both.

The window does not list these objects. To see where each object of a group writes,
open the [Element Properties]({{ '/en/dev/element-properties/' | relative_url }})
table for the group and find the Value archive column; the archive can be assigned to
many objects at once there too.

## Checking that an archive works {#check}

| What you see | What it means |
|:---|:---|
| Measurements written grows | The archive is writing values |
| Measurement count is 0 | The archive is not assigned to any object |
| There are objects, but the written count does not grow | The values are not changing or not arriving: check the link to the devices. Or only directions and devices write to the archive |
| The last columns are empty | The archive is unavailable; for a hosted Server, contact Telecontrol |
