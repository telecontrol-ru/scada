---
title: Summary
nav_order: 7
parent: Client
permalink: /en/client/summary/
---

# Summary
{:.no_toc}

* TOC
{:toc}

A summary is a table with one column per object and one row per time
interval; each cell holds the object's value over that interval, computed
by the chosen [aggregation function](#function). A summary is built from
the Server's archive (see
[Reports and analysis]({{ '/en/client/reports/' | relative_url }})).

![Summary]({{ '/img/summary-en.png' | relative_url }})

The top-left corner of the table, above the time column, names the chosen
aggregation function — "Last" or "Average", say — so it is clear what the
cells hold. A value beyond one of the object's limits is marked with an arrow
and the severity colour: "▲ 142 MW" is above the high limit (amber) or the high
alarm limit (red), "▼" below a low one. Only values in the object's own units
are marked; *Count*, *Time Integral* and *Consumption* are not compared with
the limits. Both arrived in Client 2.6.12.

*A summary of four objects with a 1-hour interval.*

To open a summary, select one or more objects (in the object panel or a
table, say) and choose *Summary* («Сводка») in the object's context menu
or in the **Item** menu («Сигнал»).

Columns can be added or removed through the object panel by toggling the
selected objects.

When the
[`Graph`]({{ '/en/client/graph/' | relative_url }}) or
[`Data`]({{ '/en/client/data/' | relative_url }}) command is launched
from the `Summary` context menu, the selected object and time interval
are reused.

While data is still being requested from the Server, cell values are shown
in grey text, which takes its normal colour as the data arrives. An empty
cell whose data is still loading looks the same as a cell with no change —
see [Printing and export](#print-export).

## Period {#period}

The period is set with the commands of the *Period* submenu in the **Item**
menu: *15 min*,
*Hour*, *Day*, *Week*, *Month*, *Previous day*, *Previous week*, *Previous
month* and *Custom...* — see
[Choosing a period]({{ '/en/client/reports/' | relative_url }}#period). A new
summary starts with the period *Day*, a 1-hour interval and the *Last*
function. The period, interval and function are saved with the window, so a
summary can be kept as a
[report template]({{ '/en/client/reports/' | relative_url }}#templates).

## Rows and empty cells {#rows}

Each row is labelled with the **start** of its interval, in the local time of
the computer running the Client. With a 1-hour interval, the row "10:00"
holds the values from 10:00 to 11:00.

An empty cell means that **the archive holds no recorded change of the value
in that interval**. That is not necessarily missing data: if the value did
not change during the whole interval, the archive holds nothing for it and
the cell stays empty — for the *Last* function too. *Time Average* and *Time
Integral* are the exception: for them the value in force at the start of the
interval is carried over from the previous one, and an interval without
changes shows it (see [Aggregation function](#function)).

## Summary size {#limits}

A summary holds at most 10,000 rows.

If the period contains more than 10,000 intervals, the summary ends at row
10,000, and a notice above the table says so: "The summary is limited to
10000 rows and ends at <time>." («Сводка ограничена 10000 строками и
заканчивается в <время>.»); the printout repeats it in its header. For
example, *Month* with a 1-minute
interval stops about 6.9 days after the start of the month, and a custom
90-day period with a 5-minute interval about 34 days after its start. For a week or a month choose an
interval of 5 minutes or longer, and for anything longer than a month 1 hour
or longer; 1 hour or 1 day is usually enough for a report.

A summary holds at most 1,000 columns. Objects beyond that are not added,
and a notice above the table says so: "The summary is limited to 1000
columns; <number> items were not added." («Сводка ограничена 1000 столбцами;
не добавлено элементов: <число>.»). The same notice appears when a saved
window holds more than 1,000 columns (an earlier Client version could save
one): the first 1,000 are restored.

## Aggregation interval {#interval}

The row length is chosen in the *Interval* submenu — in the summary's
context menu, or in the **Item** menu while the summary window is active:
the commands *1-Minute*, *5 min*, *15 min*, *30 min*, *1-Hour*, *12 hours*
and *1-Day*. Intervals are aligned to local
time: hourly intervals start on the hour, daily ones at midnight. If the
computer's time zone observes daylight saving time, in the summer months the
day boundary (and that of 12-hour intervals) is shifted by an hour from
midnight.

## Aggregation function {#function}

The function is chosen in the *Function* submenu — in the summary's context
menu or in the **Item** menu:

![]({{ '/img/menu-summary-en.png' | relative_url }})

The Server (its archive process) computes the functions from the **changes
recorded in the archive** within the interval. **Invalid values are left
out**: a value flagged invalid, offline, stale or misconfigured is skipped.
When the interval holds no valid value, the cell stays empty (*Count* shows
0).

> **Caution: a 2.5.7 Server computes *Minimum*, *Maximum*, *Average* and
> *Count* the old way.** It counts invalid values too, and over an interval
> whose values are all negative it shows *Maximum* as about 0. The rule above
> is what a version 2.6 Server does. Since Client 2.6.8 the values stay in the
> cells and a notice above the summary says, for example, "Maximum: On a Server
> before version 2.6 the result may be wrong: a maximum below zero is shown as
> about 0, and Bad-quality values are counted too." (for the other three:
> "…the result may be wrong: Bad-quality values are counted too."); Clients
> 2.6.0–2.6.4 gave no warning. While the site runs on a 2.5.7 Server, cross-check these functions
> against the graph or the *Last* column, and do not use *Maximum* for a
> quantity that is only ever negative.

*First*, *Last*, *Count*, *Minimum*, *Maximum* and *Average* work on the
individual recorded points. *Time Average* and *Time Integral* take into
account how long each value was in force: a value holds from the moment it
was recorded until the next recorded change or the end of the interval.

<dl>

<dt>First</dt>
<dd>The first recorded value in the interval.</dd>

<dt>Last</dt>
<dd>The last recorded value in the interval. This is the default.</dd>

<dt>Count</dt>
<dd>The number of valid recorded changes in the interval.</dd>

<dt>Minimum</dt>
<dd>The smallest valid recorded value.</dd>

<dt>Maximum</dt>
<dd>The largest valid recorded value.</dd>

<dt>Average</dt>
<dd>The arithmetic mean of the valid recorded values, ignoring how long each
value was in force. For measurements archived only on change, choose
<i>Time Average</i>.</dd>

<dt>Time Average</dt>
<dd>The time-weighted mean: each value is weighted by how long it was in
force. If, within an hour, the value was 10 for 15 minutes and then 30 for 45
minutes, the time average is 25 while <i>Average</i> is 20.</dd>

<dt>Consumption</dt>
<dd>How much a cumulative counter (an energy meter in kWh, say) grew over the
interval: the interval's last value minus the last value before it (Client
2.6.11 and later). The first row is measured from the last value in the
interval before the period. An interval with no recorded change shows 0 — the
counter did not move. Rows before the first known value stay empty. If the
counter was reset or replaced, that row's consumption is negative.
Consumption is shown in the object's units. The Client computes it from
<i>Last</i>, so it works with any Server, 2.5.7 included.</dd>

<dt>Time Integral</dt>
<dd>The area under the value's curve over the interval — the value times how
long it held, in <b>seconds</b>. For power in kW that is kW·s: divide by 3600
to get energy in kWh. In the example above the integral is 10·900 + 30·2700 =
90,000. Earlier versions called this function <i>Sum</i> and added up the
recorded values; saved windows that used <i>Sum</i> now show the
integral.</dd>

</dl>

**The start of the interval before its first recorded change is
counted.** For *Time Average* and *Time Integral* an interval starts from the
value recorded last before it — even when that was in the previous interval
or before the summary's period. If the value was 40 and changed to 10 at
10:20, the 10:00–11:00 interval counts 40 for 20 minutes and 10 for 40
minutes. An interval in which the value never changed shows the value that
held throughout it. The last value holds to the end of the period, but not
past the present moment. If the last value before the interval is not good,
or the archive has none, the time before the first change is not counted.
Earlier versions did not count the start of the interval before its first
change, and left an interval without changes empty.

> **Caution: with a 2.5.7 Server *Time Average* and *Time Integral* are not
> computed.** A 2.5.7 Server cannot do the first and computes the second
> wrongly (as a plain sum), so the Client leaves the cells of these
> functions empty and shows the notice "Time Average: The Server does not
> support this. It requires Server version 2.6 or later." (or the same for
> *Time Integral*) above the summary. An empty cell here does not mean the
> value did not change. Saved summary windows using *Sum* now compute *Time
> Integral*, so with a 2.5.7 Server they are empty too. While the Client is
> checking the Server's version right after the summary opens, these cells
> are empty with any Server. If the connection to the Server drops while the
> summary is opening, Clients from 2.6.4 on repeat the check; Client 2.6.3 could then
> take a 2.5.7 Server for a 2.6 one and show the 2.5.7 Server's wrong values
> in these cells with no notice — with it, close the summary window and open
> it again. See
> [Known limitations — Before upgrading from 2.5.7]({{ '/en/changes/' | relative_url }}#limits-upgrade).

Cell values are shown in the object's display format and engineering units.
*Count* and *Time Integral* are plain numbers, without the object's units or
format: the integral's unit is the engineering unit times a second.

## Comparing with an earlier period {#compare}

The *Compare with* submenu in the summary's context menu (Client 2.6.11 and
later) sets, beside each object's column, a column of the same object over an
earlier span — same function, same interval, row for row:

* *Day earlier* — one day earlier;
* *Week earlier* — one week earlier;
* *Previous period* — a span as long as the summary's rows, ending where they
  start.

The heading of such a column gives, after the object's name in brackets, the
date and time it starts from ("from …"). Choosing the checked command again
removes the comparison columns. They are not objects of their own: deleting
one removes the object and its comparison column. The comparison is kept with
the window and carried into printing and export.

Comparing months this way is approximate: *Previous period* for a month takes
as many days as the month has rows, not the previous calendar month. For "this
month against last", open a second summary for
[last month]({{ '/en/client/reports/' | relative_url }}#last-month).

## Printing and export {#print-export}

A summary can be [printed]({{ '/en/client/print/' | relative_url }}) and
[exported]({{ '/en/client/export/' | relative_url }}) to CSV. The printout and
the file contain the table and the row labels. The printout opens with a
header: the window title, "Period: <start> – <end>", the aggregation
function and interval ("Maximum, 1-Hour", for example) and "Printed: <time>".
The CSV file does not include the period, the interval or the aggregation
function — note them in the file name.

In both the printout and the CSV file the interval-start column is headed
"Time (interval start)" («Время (начало интервала)»). The printout is not
split into pages by width: a summary
of many objects is squeezed to the width of one page, so its columns become
narrow and their text wraps. For a wide summary choose landscape orientation,
or export it to CSV.

**Wait for loading to finish before printing or exporting.** The printout or
file holds what the table shows when you give the command. A cell whose data
has not arrived yet goes in empty, and cannot be told apart from an interval
with no change. Print or export once no grey values are left and new values
have stopped appearing.
