---
title: Graph
nav_order: 6
parent: Client
permalink: /en/client/graph/
---

# Graph
{:.no_toc}

* TOC
{:toc}

The graph view displays historical data against time. The horizontal
axis represents time, the vertical axis represents values, and the main
area shows a trend line built from incoming samples. Invalid values are
rendered with a dashed segment that starts at the corresponding point.

The line shows what was happening to the device:

* a solid line: the value was being read, even if it did not change;
* a break after a hollow dot: there was no connection to the device;
* a dashed line: the value may be outdated, for example because the Server
  did not poll the device for a long time.

## Current value

For each trend line the [legend](#legend) shows the object's current value, and the minimum, maximum and average over the visible part of the graph. When a cursor is placed on the time scale, the value at its position is shown in a separate `@ cursor` column.

## Multiple objects {#multiple}

When several signals are added to one graph window, the client creates
separate graph areas with their own value scales.

One graph window holds at most 10 areas; the next time it is opened (for
example, after the Client restarts) the graph comes back with all its lines.
If you have more objects, open a second graph window for them.

To inspect the same object in tabular form, open
[`Data`]({{ '/en/client/data/' | relative_url }}) from the graph
context menu.

## Context menu

Right-clicking the graph area opens a context menu with these commands:

* **Legend** — show or hide the legend.
* **Dots** — show or hide point markers.
* **Steps** — switch between stepped and linear rendering.
* **Scroll Bar** — show or hide the horizontal scrollbar.
* **Scroll to Now** — jump to the current time and re-enable auto-scrolling.
* **Line Color...** — change the line color.
* **Graph Setup...** — set the color and weight of the selected line.
* **Background Color...** — change the graph background color.
* **Add Pane** — add a new graph pane.
* **Delete Pane** — remove the selected pane.
* **Compare with** — a submenu (Client 2.6.11 and later): *Day earlier*,
  *Week earlier* or *Previous period*. Over every line the same quantity over
  an earlier span is drawn dashed in the same colour, moved onto the shown
  time; the legend adds "(a day earlier)", "(a week earlier)" or "(previous
  period)" to its name. *Previous period* is a span as long as the time scale
  on screen when you choose the command. A comparison line has no current
  value. Choosing the checked command again removes the comparison lines; the
  choice is kept with the window. An export writes a comparison line's values
  in the rows of the time where it is drawn.

## Series inspector

Selecting a trend line fills the
[inspector]({{ '/en/client/workbench/#inspector-series' | relative_url }}):
a "Series" section appears below the element card, carrying the line colours
and the line's current display modes — "Own pane", "Show dots" and "Stepped".
The colour is set by clicking a palette swatch; the display modes are shown
there but toggled from the graph's context menu, described above.

![Inspector with the Series section]({{ '/img/series-inspector-en.png' | relative_url }})

*The inspector with a trend line selected: the element card, the limits and the Series section.*

## Display modes

Stepped mode is enabled by default because it better reflects discrete
signal changes. In this mode the trend is drawn as horizontal and
vertical steps instead of direct point-to-point segments.

Point markers are also enabled by default to make sample timing easier
to inspect. Each stored sample is rendered with a visible marker on the
trend line.

## Legend {#legend}

The legend is shown inside the graph area by default. It displays one
row for each plotted object and provides these columns:

* **Color and name**: a swatch of the line color and the object name
* **Current**: the object's current value
* **Min**, **Max**, **Average**: the minimum, maximum and arithmetic mean over
  the time range visible on the graph. Only good-quality numeric values count:
  bad-quality samples (for example, during a communication loss) are left out.
  The values are recalculated when you scroll or zoom the time scale. If the
  visible range holds no good value, the columns show a dash "—".
* **@ cursor**: the value at the time-scale cursor (see [Cursors](#cursors));
  a dash "—" when no cursor is placed

{: .note }
> The legend's minimum, maximum and average can differ from the
> [summary]({{ '/en/client/summary/' | relative_url }}) for the same interval:
> the legend counts only good-quality values, and only over the visible part
> of the graph.

The legend can be hidden or restored from the context menu.

## Value scale

The vertical scale boundaries are taken from the object scale defined in
its configuration.

Value-scale labels carry as many decimals as the grid step needs: a frequency
with the "0.00" format on a 0.005 grid is labelled 50.005, 50.010 and so on.
Before Client 2.6.12 neighbouring ticks could get the same label ("50.01,
50.01, 50.00").

## Time scale

The visible time range is controlled by the user.

Time-scale ticks are labelled with the time of day ("17:00"), and the tick a
day starts at with the date ("16.04"). The grid is aligned to local time, so
hour ticks fall on whole hours and on midnight. A cursor is labelled with the
date and the time ("16.04 07:02"). Before Client 2.6.12 ticks read like
"15-17:00" (day and time), which looked like a range.

To scroll through history, press and hold the left mouse button in the
graph area and drag left or right. Scrolling to the right is limited by
the current time. Older data is requested from the Server
automatically as new historical ranges become visible.

The time interval can also be changed from the *Period* submenu of the
**Item** menu by selecting a period relative to the current time. To return to the latest
data and resume automatic scrolling as new values arrive, use the
**Scroll to Now** command from the graph context menu.

To zoom, drag on the corresponding scale:

* drag left or right on the time scale to change the time range
* drag up or down on the value scale to change the visible value range

The exact time boundaries can also be set with the *Custom...* command of
the *Period* submenu of the **Item** menu, which opens the *Time Range*
dialog (see [Choosing a period]({{ '/en/client/reports/' | relative_url }}#period)).

![Time Range dialog]({{ '/img/time-range-en.png' | relative_url }})

*The Time Range dialog: start and end dates, and times when the Time box is checked.*

To keep real-time rendering responsive, the number of simultaneously
displayed points is limited to 10,000. If that limit would be exceeded,
the visible time boundaries are adjusted automatically. Over a long period
the graph may therefore not show the whole chosen range; for reports over a
month or longer, use the [summary]({{ '/en/client/summary/' | relative_url }}).

## Cursors {#cursors}

Clicking once on the time scale or value scale adds a cursor at the
selected position. A cursor is a guide line that spans the full graph
area:

* a vertical cursor is attached to a time value
* a horizontal cursor is attached to a value level

The scale shows a labeled cursor handle with the value to which the
cursor is attached.

![]({{ '/img/graph-cursor-en.png' | relative_url }})

After a cursor is created, it follows the mouse pointer until it is
placed with another click. The legend's `@ cursor` column then shows the
graph values at the time-scale cursor position.

Any number of cursors can be added. They stay attached to their scale
values even when the graph is zoomed.

To detach a cursor and make it movable again, click its handle. To
remove a detached cursor, press `Delete`.

## Limits

If the object has configured limits, they are displayed on the graph as
horizontal dashed lines. For analog values this can include all four
alarm thresholds:

* low alarm
* low warning
* high warning
* high alarm

See [Architecture: Limit checks]({{ '/en/architecture/#limits' | relative_url }})
for the underlying configuration behavior.

## Switching to summary

To inspect aggregated data for the same object and period, switch from
the graph window to
[`Summary`]({{ '/en/client/summary/' | relative_url }})
using the object context menu.

## Printing and export {#print-export}

A graph is printed and saved as an image — as it is shown on screen, with
all its panes, lines, legend and cursors — and its values are exported to CSV
and Excel.

* `Print` in the graph's context menu opens the print preview. The graph
  prints on one sheet: a header at the top — the window title, "Period:
  <start> – <end>" and "Printed: <time>" — and the graph below it, scaled to
  the page width with its proportions kept. To print to a PDF file, choose a
  PDF printer in the print dialog ("Microsoft Print to PDF" on Windows, for
  example). See [Printing]({{ '/en/client/print/' | relative_url }}).
* `Export -> Save as Image...` writes the graph to a PNG file the size of the
  graph window on screen.

The printout uses the on-screen colours: with a dark
[appearance]({{ '/en/client/workbench/' | relative_url }}#appearance) the
graph prints on a dark background. For paper, switch to a light colour scheme
before printing.

The `Export to CSV` and `Export to Excel` commands write the values of every
line of the graph over the **time range visible on screen**. The first column
is "Time", followed by one column per line, headed with its name. Each row is
a moment at which at least one line recorded a value; a line's cell is filled
only when that line recorded a value at that very moment — no values are
filled in between. To export another range, scroll or zoom the graph first.
See [Export]({{ '/en/client/export/' | relative_url }}). For values
aggregated by interval use the
[Summary]({{ '/en/client/summary/' | relative_url }}) window.
