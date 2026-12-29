---
title: Device watch
nav_order: 14
parent: Client
permalink: /en/client/device-watch/
---

# Device watch
{:.no_toc}

* TOC
{:toc}

The device watch window shows the data exchange with the selected device in
real time.

![]({{ '/img/device-watch-en.png' | relative_url }})

To open the window, select a device in the Hardware panel and choose `Watch`
from its context menu (right mouse button) or from the **Item** menu.

## Two modes

The window answers two different questions about one device, and has a mode for
each. The `Frame trace` context-menu item switches between them; in trace mode
the window title gains "— Frame trace", so the tab says which one is open.

<dl>

<dt>Device log</dt>
<dd>Everything the device reported, as logged. The default mode.</dd>

<dt>Frame trace</dt>
<dd>Protocol traffic only — the lines the driver marked as traffic — with a
decode pane for the selected frame beside the table.</dd>

</dl>

## The table

| Column | Description |
|---|---|
| Time | Event timestamp |
| Dir | Direction: `RX` received, `TX` sent |
| Type ID | ASDU type identifier |
| Cause | Cause of transmission |
| IOA | Information object address |
| Fmt | Frame format: I, S or U |
| N(S)/N(R) | Send and receive sequence numbers |
| Device | Device identifier |
| Event | Description of the communication event |

The decoded frame fields — Type ID, Cause, IOA, Fmt and N(S)/N(R) — are blank
for ordinary log lines. The column set is the same in both modes, because
knowing which log lines are protocol traffic is useful in the log as well.

Events are shown in chronological order. New events are appended to the bottom
of the table, which scrolls to the latest event while the last row is the
selected one.

## Filter

![Filter bar]({{ '/img/watch-filter-bar-en.png' | relative_url }})

*The filter bar above the table*

A filter bar sits above the table. It applies in both modes, and it narrows not
only the visible rows but also what `Save as` writes.

<dl>

<dt>Frame format</dt>
<dd>"All frames", "I-format" — the frames that carry an ASDU, that is the data
itself — or "S/U-format", the acknowledgements and link control. S/U frames
carry no data; they are the ones to look at when working out why the link is
not passing data.</dd>

<dt>Errors only</dt>
<dd>Keeps warnings and worse — usually the reason the window was opened at
all.</dd>

<dt>Search field</dt>
<dd>A substring matched against every column: address, type, cause, the
sequence numbers and the message text.</dd>

</dl>

## Frame decode

![Frame decode pane]({{ '/img/frame-decode-pane-en.png' | relative_url }})

*The decode pane for an IEC 60870-5-104 frame*

In trace mode a decode pane for the selected frame sits to the right of the
table. It shows:

* a header naming the selected frame: direction, time and the frame length in
  bytes
* every captured octet of the frame, in hexadecimal
* the decoded field tree — the APCI, the ASDU and the information objects. The
  columns have no headings: each row gives the field name, its offset and its
  value. The offset ("@6", "@12-19") says which byte of the frame carried the
  field.

The pane decodes **the frame's own octets** rather than the fields the server
already extracted, so it shows exactly what the device sent.

When a capture is truncated, the type identifier is unknown, or the driver is
not IEC 60870-5-104, the pane shows the frame's raw octets without a decode.

Below the tree, a **Mapped node** group resolves the object addresses found in
the frame against the address space, giving each one the signal's name and its
node identifier. An address that is not in the device's address map is marked
"Not in the device's address map" — so it is visible that something arrived
from the device and is bound to nothing. Since Client 2.6.8 the address map
also holds the items the device polls (see
[Address map]({{ '/en/dev/devices/' | relative_url }}#address-map)); in Clients
2.6.0–2.6.4 only a retransmission device had a map, and on a polled device
every address was marked this way.

## Pause, save and clear

The window's context menu carries:

<dl>

<dt>Pause</dt>
<dd>Suspends the event stream; the window title is marked while it is
paused.</dd>

<dt>Save As…</dt>
<dd>Writes the log to a file. What is visible is what is written — the filter
applies to the save as well.</dd>

<dt>Clear</dt>
<dd>Empties the table.</dd>

</dl>

The number of displayed events is limited to 10,000 entries. When the limit is
reached, older records are removed automatically.

