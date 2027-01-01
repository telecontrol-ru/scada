---
title: Web client
nav_order: 17
parent: Client
permalink: /en/client/web/
---

# Web client
{:.no_toc}

* TOC
{:toc}

The web client, ObjectSCADA, is a workstation that opens in a browser and needs
no installation. It works with the same Server, the same accounts and the same
rights as the desktop Client (below, the Client).

Not every service includes the web client. If yours does, we send its address
together with the Server's address; you can ask about it at
mail@telecontrol.ru.

{: .warning }
> **The web client cannot yet do everything the Client can.** Before using it at
> an operator's workstation, read [Limitations](#limits). In particular, the
> alarm tone and the system notifications [have to be turned on](#alarm-sound) first.

## Signing in {#sign-in}

1. Open the address you were given in a browser.
2. Clear "Sign in anonymously", enter the user name and password of the account
   you use in the Client, and sign in.

"Open the demo emulator" shows sample data and does not connect to your site.

An engineer or an administrator chooses another Server: "Settings", "Other
server…". If the Server does not answer, everybody has the choice on the sign-in
page itself. No engineer's rights are needed to return to your own Server from the
demo emulator or from another Server: the sign-in window has "Change server…".

To watch several Servers, open each in a browser tab of its own. A tab remembers its
Server over a reload, and a new tab opens the one chosen last. Trees and alarms of
different Servers are not brought together in one tab.

Reloading the page or opening another tab of the same browser does not ask you to
sign in. You sign in again if you closed the browser, if the page was closed for
12 hours, or if 30 days have passed since you signed in. The last applies to a
page that is always open too: at a workstation where it is open round the clock,
sign in again at the shift handover.

{: .warning }
> **Closing the tab does not sign you out.** When you finish, press your name in
> the status bar at the bottom and choose "Sign out". Otherwise the next person
> to open this browser works in your account, with your rights.

For the same reason, do not turn on automatic sign-in on a computer that several
people use.

"Cancel" stops a connection or a sign-in under way.

After several wrong passwords in a row, signing in is closed for 15 minutes, and
for longer if it happens again. If somebody on another network is guessing your
password, you can still sign in from a browser you have used lately. If you forgot your
password, ask your administrator.

If an account may have one session only and has it open elsewhere, you cannot sign
in. Sign out there: press your name in the status bar and choose "Sign out", or
close the Qt client.

### Signing in with an external account {#external-sign-in}

If the sign-in page has a button "Sign in with Google", or with another provider,
you can sign in without a SCADA password. Your rights are those of your SCADA
user, and the journal records your actions under that user.

First the administrator has to link your account at the provider to the SCADA
user:

1. Press the button and sign in at the provider. The sign-in page then says that
   the account is not linked, and shows two values: the provider and the account
   ID.
2. Give both values to the administrator
   ([what the administrator does]({{ '/en/dev/users/' | relative_url }}#external-accounts)).
3. Once the account is linked, press the button again.

If the provider is out of reach, sign in with your SCADA user name and password.
There is no button if your service is not set up for this; you can ask about it
at mail@telecontrol.ru.

## The workspace {#workspace}

![]({{ '/img/web-client-workspace-en.png' | relative_url }})

*The workspace with sample data: the object tree on the left, a graph of three
feeder currents with a limit line and a table in the centre, "Inspector" on the
right, events at the bottom.*

* **The activity bar** on the left switches the side pane: "Objects", "Devices",
  "Windows", for an engineer and an administrator "Files" and "Engineering"
  (object types and configuration tables), and for an administrator
  "Administration" (users, roles, passwords, the audit log and "Nodes", the whole
  address space of the Server).
  Your pages are below them, and "Settings" is at the bottom: it opens over the
  windows and takes no tab.
* **The top line** shows the tabs of the open windows, the search button
  (*Ctrl+K*, or *⌘K* on macOS) and the number of unacknowledged alarms by
  severity. Click a number to open the events pane with the events of that
  severity. On a page split into parts, the tabs stand over each part, and the
  top line names the page, the window and the selected object. "+" beside the tabs
  lists every window you may open and opens the one you choose beside them. At the foot of
  that list you can open the selected object on a graph, in a table, a summary, data or
  the event journal.
* **In the centre** are the windows: graph, table, display and others. A page can
  hold several graphs and tables: "New Graph" and "New Table" in the command
  search open one more. Swipe left or right on the touchpad, or turn the mouse
  wheel with Shift held, to move a graph through time. To return to the present,
  use "Now" in the graph's right-click menu, or choose a period with the
  clock button. The graph and the legend with its values keep themselves up to date.
* **"Inspector"** appears on the right when an object is selected: its value, its
  alarms and the "Control…", "Manual input…" and, for a tag that has limits,
  "Limits…" commands. The source time stands by the value, without the date if it is today's.
  The limits of a tag are listed below, and when the value is beyond one of them, the line
  under the value says which. When several objects are selected in the tree, "Inspector"
  lists them with their values. The "Graph",
  "Table" and "Summary" buttons open the object in those windows; the other
  windows are under the button with three dots. Drag the left edge of "Inspector" to
  change its width; the width is remembered.
* **The events pane** is below the windows.
* **The status bar** is at the very bottom: the connection to the Server and how long its
  last answer took, the name and the role of the user, the number of unacknowledged
  events. When the Server is connected but silent for more than three seconds, the bar
  says "The server does not answer" and for how many seconds, and a record appears in the
  events pane: the data on the screen may be out of date. Hide the bar in "Settings" or
  with the "Status bar" command; it then appears only when something is wrong.

The search (*Ctrl+K*, *⌘K* on macOS) finds commands, windows, and the tags and objects of
the whole Server: a part of the name is enough, and the place of the tag is written on
the right. A tag opens in a graph or in a table, an object in the tree.

The arrow in the heading of "Inspector" and of the events pane folds it into a
narrow strip; click the strip to unfold it. The strip of the events shows how many
events there are and how many are unacknowledged, and "Acknowledge all" works on it
too.

The buttons of a window stand at the right of the line of tabs and belong to the window
that is open; on a phone they are above its contents. Point at an icon to read what it
does and what is chosen now. The clock button chooses the period of a graph, of
"Summary", of "Data" and of the journals; for a "Custom" one, its start and end appear
below the line of tabs. "Summary", "Data" and the journals also have the current and the
previous day, week and month, and for a "Custom" range the "Whole days" check box, with
which only the dates are entered. The funnel opens a search through the rows of the window. A
filter whose icon is blue hides some of the rows. What is needed less often, such as
"Export…", "Print…" and "Clear", is under the button with three dots. The "Data" window keeps itself up to date; with a "Custom" range it shows the
values of that range only.

The icon in the tree tells what a row is: a folder is a group, a cube is an object
made from a type or a device, a wave is a measured tag, an open contact is a state
tag and a label is any other tag. In the "Devices" pane the state of the
connection stands to the right of the name: point at the mark to read it in words.

The "Windows" pane gathers what can be opened: the displays, the reports and the
windows saved to the favorites.

One click opens a report in a temporary tab and a double click in a tab of its own, as
with [a display](#display). The web client shows text, CSV tables, HTML and PDF.
Nothing in an HTML report runs or is loaded from the network, so pictures it links to
are not shown. A report in another format, such as DOCX or XLSX, can be downloaded: with
the button in the line of tabs or with "Download" in the right-click menu.

### Files on the server {#files}

In the "Files" pane an engineer and an administrator see the folders and files of the
server. A report, a display and a saved window (a `.workplace` file of the desktop
Client) open with a click; any other file is downloaded. A file that opens can be
downloaded too, with "Download" in its menu.

- **Create a folder** and **add a file** from this computer: with the buttons at the top of
  the pane, or, inside a folder, with the commands of its menu. If there is a file of that
  name already, the client asks whether to replace it. The size of a file is limited; when
  it is larger than the server takes, the client names the limit.
- **Rename** and **delete**: with the commands in the menu of the file or the folder. A
  folder is deleted with everything in it and cannot be brought back.

To open an object, select it in the tree and right-click for the menu: "Graph",
"Table", "Data", "Summary". Two more commands add the object to the graph or
table that is already open.

Double-click a tag to open it on the graph, and a group or an object to open a table of
all its tags. "Group Table" in the menu of a tag opens such a table for the group the
tag is in. When the open table already has other rows, a group gets a new table, while a
tag is added to the open one.

To select several rows of the tree, click them with *Ctrl* (*Cmd* on a Mac), or with
*Shift* for a range. The right-click menu and dragging then act on all of them.

While a graph, a table or a summary is open, the check box to the left of a tag's name shows
whether the tag is in that window. Select it to add the tag and clear it to remove the
tag. An empty box appears when the pointer is over the row. While a "Tiles" window is
open, objects have boxes too: an object or a tag whose box is selected has a tile of its
own there.

An object can also be dragged onto a graph or a
table: from the tree, from the favorites or from a list. If it has several
tags in it, all of them are added, up to 100 at a time. Clicking a row of a table
shows its tag in "Inspector". Clicking a row of the graph's legend shows
its line there, where you can change its color and look. To hide a column of the
legend or bring it back, right-click its headings. The tag's name is always there.
The "Last" column is hidden at first: it has the last value of the period shown,
which differs from the current one when the graph is moved into the past.

To see the minimum, the maximum and the average over a part of the graph, drag over it
with the left mouse button held, or sideways with a finger on a phone. The range is
shaded, and the legend shows the values of each tag for that time. The legend appears
even when it is hidden. To clear the range, press the cross in the heading of the legend
or Esc, or use the right-click menu. With the keyboard, select a range with
the arrow keys while holding Shift.

The value scale stands on the left. To move it to the right, right-click the graph and
choose "Value axis", then "On the right". The window remembers it.

### Pages and windows {#pages}

A page is a set of windows and their places. The pages stand on the activity bar, and
"+" below them makes a new one. The right-click menu of a page has:

* "Rename…", "Duplicate", "Move up", "Move down" and "Delete page";
* "Icon…": a picture the page shows in place of its number;
* "Return to how it was…": the windows of the open page become what they were when you
  opened it in this browser tab. The client asks first.

The right-click menu of a window's tab has "Rename…", "Add window to favorites…", "Reopen
closed" and "Close". The name of a window is seen in the Client too; leave it empty to get
the usual title back.

The last ten closed windows can be put back with all that was in them: "+" beside the tabs →
"Closed windows". The windows of a deleted page are there too. Reloading the page in the
browser empties the list.

When every window of a page is closed, buttons stand in their place: "Graph", "Table",
"Summary", "Event Journal" and "Display", and below them the window closed last to reopen.

Each page can be opened in a browser tab or window of its own, for example on another
monitor: the title of the tab names the page and the Server. If the browser is closed with
several pages open, the client offers to open them again the next time you sign in: one by
one, or with "Open all". The windows go to their former places if the browser lets them. If it
does not open them all, allow pop-ups for the client's address.

### Tiles {#tiles}

The "Tiles" window shows side by side the objects and tags you added to it. Open it
through the command search (*Ctrl+K*, *⌘K* on macOS): "Tiles". Then drag objects into
it from the "Objects" tree, or select an object in the tree and press "+" ("Add the
selected object") at the right of the line of tabs.

The tile of an object has its name, its state and the first six values of its tags. A
group also shows the tags of the groups inside it, with the name of the group before
the name of the tag. The tile of a single tag has its value. Choose which values are
shown with the "Values on a tile" button: objects of one [type](#object-types) share
the choice, any other object has its own. "Show all values" at the bottom of the window
opens the rest. Clicking a tile shows the object in "Inspector", and the right button
opens the same menu as in the tree. To change the order, drag a tile onto the place of
another one.

| State | What it means |
|---|---|
| Alarm and its severity | The object or one of its tags has an alarm that still lasts or is not acknowledged. The tile is filled with the color of the severity |
| No reliable data | None of the values of the object can be relied on |
| Some values are unreliable | Some values are bad or uncertain, perhaps ones the tile does not show |
| No alarms | There are no alarms and every value is good |

The "×" button removes a tile; the object itself does not change. The tiles,
their order and the chosen values are kept with the window. One window can have at most 100 tiles, and
one object at most 500 tags; from a large group, add the groups inside it. To keep
several sets on a page, open another window with the "New tiles window" command.

The window used to show every object of a chosen type. A window saved then opens with
the same objects. After its first change it keeps that set, and new objects of the type
no longer appear in it by themselves.

### Displays {#display}

Open a display from the "Windows" side pane, under "Displays". Clicking an element
frames it and shows its tag in "Inspector", and the element's name in the status bar.
Any element can be framed, but one that is not bound to a tag has nothing to show in
"Inspector". A click on an empty place drops the selection. Right-clicking an element
opens the menu the tag has in "Objects".

On a Vidicon display the menu also has, at its top, the items the display itself
gives the element: control, manual input, acknowledgement and links to other
displays. They open the ordinary windows, with the same rights and checks. An action
set for a click is done when the element is clicked. An item is unavailable when its
tag is not found on the server, or the object has nothing to acknowledge.

A display writes nothing to an object by itself. Where an item wrote a value at once
in Vidicon, it opens the control window here, and the value is chosen in that window.
Items that select a channel, write a tag's properties or write several values at once
are not shown.

**Finding an object on a display.** Choose "Display" in a tag's right-click menu, or under
the three dots in "Inspector". The web client opens the first display in the list that
has the tag, frames its elements and shows the tag in "Inspector". The first search takes longer, as the web client
reads the displays from the Server. If no display has the tag, or some displays could not
be read, the status bar says so.

**Several elements.** Click them with `Ctrl` held (`⌘` on a Mac): "Inspector" lists their
objects with their values.

**A double click on a Modus display** acknowledges the object's alarms that were shown
when you clicked. With nothing to acknowledge, it opens the display the element links to.
On an SVG display one click follows a link.

**Zoom.** Turn the mouse wheel with `Ctrl` held (without it on an SVG display), or use the
buttons in the tab strip. Drag an enlarged display with the mouse. Click a Vidicon or
Modus display, and the keys `+`, `−`, `0` (fit to the window) and `1` (actual size) work
too.

**Picture.** "Save as an image…" under the three dots saves a Vidicon or Modus display to
a PNG file.

**Faceplate.** If a [faceplate]({{ '/en/client/workbench/' | relative_url }}#inspector-faceplate) has been
prepared for the object's type, "Inspector" draws it below the object card with the
object's current values. The web client and the Client use the same file.

One click on a display's name opens it in a temporary tab: the next display opened
that way takes its place. The name of such a tab is in italics. To keep a display in
a tab of its own, double-click its name or the tab. That way several displays can be
open at once. A display that is open already is not opened again: the web client
brings its tab forward.

### Editing displays {#display-editor}

An engineer and an administrator can change a Vidicon display (a *vds* file) in the
web client itself. Press "Edit display" in the tab strip above the open display, or
choose the command in the display's menu in the "Windows" pane. The display opens in a
tab of its own, "Edit: …". The "+" button at the top of the "Windows" pane, "New
display…", makes a new one; the same command in a folder's menu makes it in that folder.

If these commands are missing, the Server does not keep drafts of displays yet: contact
Telecontrol.

**Editing.** A click selects a shape, another click on a group selects the shape inside
it, and a click with `Shift` or a frame selects several. Drag the selection to move it,
and its handles to resize it. Dragging with `Ctrl` (`⌘` on macOS) makes a copy. Order,
alignment, grouping, rotation and flipping are in the right-click menu. To rotate with
the mouse, choose "Rotate with the handles" there.

| Keys | Action |
|---|---|
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo |
| `Ctrl+X` / `Ctrl+C` / `Ctrl+V` | Cut / copy / paste, into another display too |
| `Ctrl+A` / `Ctrl+D` / `Delete` | Select all / duplicate / delete |
| `Ctrl+G` / `Ctrl+Shift+G` | Group / ungroup |
| Arrows, with `Shift` | Move the selection; with `Shift`, further |
| `Ctrl` + wheel | Zoom |
| `Ctrl+S` | Save the draft |

**The draft.** "Save draft" keeps the work on the Server, where operators do not see
it: they still have the published display. A display has one draft for all engineers, so
the work can go on from another computer. The line above the display says who saved the
draft and when. If somebody else has saved the draft meanwhile, the web client asks
whose changes to keep. New displays that nobody has published yet are in the "Windows"
pane under "Not published yet".
Save the draft before you sign in under another name: unsaved changes are lost then.

**Publishing.** "Publish" replaces the display for everyone. If the display was changed
on the Server after the draft was started, the web client says so before publishing.

{: .warning }
> A display an operator already has open does not change by itself: the new one appears
> when they open it again. Tell the operators about important changes.

"Discard changes…" deletes the draft for everyone, and the published display stays as
it is.

You cannot yet draw a new shape here, add a symbol from a library, bind a tag, or change
a text, a colour or a formula: that is done in the
[Designer]({{ '/en/dev/designer/' | relative_url }}). They share the file: a display
saved in one editor opens in the other.

### A value and its quality {#quality}

The tree, "Inspector", tables and events show a value in the same way: the number,
its unit and a quality mark. The unit is grey and smaller. A tag that has no unit set
shows the bare number.

A unit has two names, a Russian and an English one: “кВт” and “kW”. The web client
shows the one that fits the language of the interface. An administrator enters them in
the "Parameters" window, which "Properties" in the menu of the tag opens, in the fields "Engineering units (Russian)" and
"Engineering units (English)". Without an English name, the Russian one is shown in both
languages.

| Mark | What it means |
|---|---|
| Green circle | Good |
| Half-filled circle | Uncertain |
| Empty circle with "?" | Bad |
| Dashed circle | No value received yet |

Point at the mark to read it in words.

### Table {#table}

Rows can be typed into a table one after another. Click "Add a row" at the bottom
of the table, type a line and press *Enter*: the row is added and the caret stays
in a new empty line. *Esc* ends the typing.

| What to type | What is added |
|---|---|
| The name of an object, or a part of it | The object from the list under the line. The arrow keys choose another. If the object has several tags in it, all of them are added, up to 100 |
| An expression, such as `{Current A} + {Current B}` | A row with the computed value. Put a name with spaces in braces |
| A hyphen, such as `- Pumps` | A separator titled "Pumps". A hyphen alone is a separator without a title |

A hyphen may be a minus as well. If the name of a tag follows it without a space,
the list under the line offers both, "Expression" and "Separator", the expression
first. To be sure of an expression, start the line with "=".

Only the web client shows separators. The Client has an empty row in their place,
and saving the table there loses their titles.

To hide a column or bring it back, right-click the headers and clear or set its
mark. The "Name" column is always there, and the quality mark stays beside the
value even with the "Quality" column hidden. The choice is kept for each table
window. Of the time columns only "Source Timestamp" is shown at first; "Server
Timestamp" and "Change Time" are turned on the same way.

A time of today is shown without the date. Point at a time to see the full date.

**Alarms.** While a tag has unacknowledged alarms, its value in the table blinks and has a
frame in the colour of the severity. The "Event" column has the last message, and before it
in brackets the number of alarms when there are several: "[2] Current above limit".
Double-click the row to acknowledge its alarms. When there is nothing to acknowledge, a
double click opens the tag on a graph. *Enter* does the same on the selected row. A cell of
a sheet that holds a tag blinks in the same way.

**States.** A state tag is named as its format says, "Closed" and "Open" for example. Beside
the name is a square of the colour that the format gives this state.

**Trend.** The "Trend" column draws how the value changed in the last hour. For a tag without
an archive it has a faint straight line.

**Several rows** are selected by a click with *Ctrl* (*Cmd* on a Mac), rows in a run with
*Shift* or the arrow keys with *Shift*, all of them with *Ctrl+A*. A right click then opens a
menu for all the selected rows: acknowledge the alarms, open on a graph, in the event journal
or in a summary, copy, move, delete. *Delete* deletes the selected rows, *Ctrl* with the up or
down arrow moves them, and *F2* edits one row. *Ctrl+C* copies the rows so that they can be
pasted into Excel.

The "Sort" submenu puts the rows in order by name or by channel: by the type of the tag first,
then by the channel of the device it is read from. The rows between two separators are sorted
on their own.

To change the width of a column, drag the right edge of its heading. Double-click that edge to
give all the columns their usual width again. The widths are kept for each table window.

For an administrator, "Element Properties" in the menu of a row opens the
"Configuration" window with the parameters of every element of the group the tag is
in.

### Sheet {#sheet}

A sheet is a table of free cells, for a shift summary for example. Open it through
the command search: "New Custom Table". Type text into a cell, or drag a tag to it
from the "Objects" tree. A cell with a tag shows its current value and the quality
mark.

When you drag an object with several tags, its tags go down the column from that
cell, up to 100. The rows that are missing are added.

A drag never replaces what a cell holds. If there are not enough empty cells,
nothing changes on the sheet, and a line above it says why. To empty a cell,
double-click it, delete the contents and press *Enter*.

### Data {#data}

The "Data" window shows the stored values of a tag; the tab has its name. A window opened
with "Data" in a tag's menu stays with that tag. One opened with the "+" button shows the
tag selected in the tree. "Keep this tag when another is selected" under the three-dot
button changes that. The window remembers its tag, its period and the order of its rows.

The day is written once, over the values of that day, and each value has only
its time. Point at a time to see the full date.

At first there are the source timestamp and the value with its quality mark. The
"Quality" and "Server Timestamp" columns are hidden. Show or hide a column with a right
click on the heading of the table, or with "Columns" under the three-dot button; the
choice is kept with the window. "Export…" and "Print…" take every column, with dates.

Click the "Source Timestamp" heading to put the newest or the oldest values first.

The first 10,000 values are read at once. When the period has more, "Read the rest"
appears above the table; the reading can be stopped. The window holds 500,000 values.
"Export…" and "Print…" take what has been read.

To look closer at a part of the period, select its rows: click the first one, then the
last one with *Shift*. "Open for this time" in the right-click menu opens that time in a
new window: a graph, the data, a summary or the event journal.

### Summary {#summary}

In "Summary" each row is one interval, from a minute to a day, and each column is a tag.
The buttons in the line of tabs choose the period, the interval and what is worked out:
the average, the minimum, the maximum, the last value and more. "Consumption" is how much
the reading of a counter grew in the interval.

The button with an arrow up and an arrow down puts beside each tag its values a day
earlier, a week earlier or in the previous period.

Add a tag with "Summary" in the menu of the tree, by dragging it, or with the check box
in the tree. Remove it with "Remove from the summary" in the menu of the column's
heading. While a summary has no tags of its own, it shows those of the graph. The window
remembers its tags and everything chosen in it.

Rows are selected as in "Data", and open another window for that time in the same way. If
columns are selected by a click on their headings, only their tags are opened.

### Scheduled reports {#scheduled-reports}

The Server builds reports for a day, a week or a month by itself. The "Scheduled reports"
line in the "Windows" pane opens the list. It is shared: every user sees it. Its columns
are explained in [Reports]({{ '/en/client/reports/' | relative_url }}#scheduled).

The commands are in the right-click menu of a report's row:

* "Show results" opens the newest result. Choose an earlier one with the clock button in
  the line of tabs. The numbers were stored when the report was built and do not change.
* "Run now" builds the report for the last complete period. You can go on working
  meanwhile: the result opens by itself.

An engineer or an administrator creates a report with "Create a report" and changes its
settings in the table itself. It is easier to begin with a summary: set it up and choose
"Save as report…" under the three dots. Columns with formulas are left out.

### Favorites {#favorites}

The "Objects", "Windows" and "Files" side panes have a switch at the top, "All" /
"Favorites". "All" shows everything. "Favorites" shows only what you saved: objects
in "Objects"; displays, reports and other files in "Windows" and "Files".

- **To add an object,** press the star beside its name in "Inspector", or choose
  "Add favorite" in its menu in the tree. The star of a favorite is yellow;
  pressing it again removes the object from every favorites folder.
- **To add a file or a display,** right-click it and choose "Add favorite". The
  same menu has "Remove favorite".
- **To gather objects into a list,** switch "Objects" to "Favorites", press "New
  list…", then choose "Add items" in the menu of the list. "Open list" in the
  same menu shows it as a table with current values, which can be saved to a
  file. The menu of the list opens a graph, a table, the event journal or a summary
  of all its items at once. The menu of an item has control, manual input,
  acknowledging and every window to open it in.
- **To save a window whole,** choose "Add window to favorites…" in the "⋯" menu of
  its heading, and give it a name and a folder. The window is saved with all its tags
  and settings, and opens with them. If the page already has the same window, the
  client goes to that one.
- **To add a web page,** open "Favorites by folder" and choose "Add web page…" in the
  menu of a folder or an entry. The address starts with `http://` or `https://`; the
  page opens in a new browser tab.
- **To move an entry,** choose "Move to folder" in its menu.

Favorites and lists are shared with the Client, where the lists are called
"Portfolio". Saved windows are in "Windows", in the "Saved windows" group. Deleting a favorites folder deletes only the entries you see
in that pane.

![]({{ '/img/web-client-display-en.png' | relative_url }})

*A substation display with current values.*

### Export to Excel and CSV {#export}

"Export…" writes a table, the graph, a journal or the summary to a file. Choose the format:

- **Excel workbook, XLSX** — numbers and dates become numbers and dates in the cells; the
  time is local;
- **Text, CSV** — for other programs. You can choose the encoding, the character between the
  columns, the decimal mark and the quotes around text. The time is UTC, as the
  header of its column says; the "Table" writes it as it shows it. Text that Excel would take for a formula has an apostrophe first.

The choice is kept in your profile. No more than 10,000 rows are printed. Open the saved file from the downloads of the browser.

## Alarms and events {#alarms}

Clicking a row of the events pane or of the event journal shows the event and its object
in "Inspector": the message, the severity, when the event was raised and received by the
Server, who acknowledged it and when. If the event is about no object, for example one of
the Server itself, only the event is shown. Only the button acknowledges it, in the row or
in "Inspector".

The buttons in the header of the pane choose which events it shows: "All", "Active"
(the cause of the alarm is still there), "Unacknowledged" or "This window's events",
those about the objects of the open window. The choice is kept with the page. Critical
events have the brightest red.

"Severity from" hides the events of the pane below a severity, from 1 to 1000. It is kept
in the profile, shared with the Client, and the status bar reminds you of it. Alarm
counts, sounds and the event journal are not affected.

Clicking a number of alarms in the top line opens the pane, leaves the events of that
severity in it and selects the newest one that is not acknowledged. The click itself
acknowledges nothing. A filter such as "Severity: high ×" then stands in place of
"Severity from". Press it to bring the other events back; folding the pane removes it too.

When more than ten events are not acknowledged, repeats are folded: the events of one
object with one message take one row, with their number before the message, for example
"×7". The time in the row is that of the last one, and "Acknowledge" acknowledges them all.
Once fewer are left, each event has its own row again. The event journal does the same.

The web client adds records of its own to the list: that it connected, lost the connection
or disconnected, and how commands ended or why they were refused. They are not alarms and
are not sent to the Server, so other workstations do not see them. "Remove" in the row
takes one off the list, and "Remove client records" in the "⋯" menu of the pane takes all.
The same menu has "Export…" and "Print…", which take every event the pane shows. Repeats that are
folded on the screen are written one by one, unless you clear "List repeated events one by one".

The date stands over the events of each day, and a row holds only the time with its
milliseconds. Point at the time to see the full date. The event journal and the audit
log are laid out in the same way.

The "State" column says how the alarm stands now: "Active, unacknowledged", "Active,
acknowledged", "Returned to normal, unacknowledged" (the cause is gone, but nobody has
acknowledged the alarm) or "Returned to normal". All the events of one alarm show the same
state. An event that belongs to no alarm says "Event". In the "Historical" mode of the
event journal the column shows the state recorded with the event.

Click the header of a column to sort the events by it, and again for the reverse order.
When they are not sorted by time, a row shows the full date. Drag the right edge of a
header to set the width. Right-click a header for a menu that moves the column, hides
columns or brings them back; "Restore the usual columns" undoes all of it. The "Message"
column and the "Acknowledge" button are always there. The event journal and the audit log
are set up in the same way, and the layout of each table is kept in the profile.

"Acknowledge" in a row of the events pane acknowledges one event; "Acknowledge
all" acknowledges all of them, or with "Active" or "This window's events" chosen all
that are shown. For more than one it asks first. The event is acknowledged on the
Server, for every workstation.

To acknowledge several events, select their rows: a click with *Ctrl* (*⌘* on macOS)
adds a row or takes it away, a click with *Shift* selects all the rows between. Then
press "Acknowledge selected" in the header of the pane.

In the event journal events are acknowledged in the same way while "Session" is chosen.
Below the journal you see how many alarms are not acknowledged, and "Acknowledge all"
acknowledges those the journal shows on all its pages. An alarm is acknowledged as a
whole, with all its events. Alarms the filters hide stay unacknowledged. In "Historical" mode an event cannot be acknowledged.

"Acknowledge all" is also in the command palette, whatever window is open.

If the account has neither the Control nor the Configure right, the commands are shown
but not available, and the reason is given beside them.

The alarms of one object can also be acknowledged where the object is shown:
"Acknowledge alarms" is in the right-click menu of an object in the tree, on a display
and in a table row, and also in the command palette. The menu has it only while the
object has unacknowledged alarms. On a group it does not acknowledge the alarms of the
objects inside.

### Alarm tone {#alarm-sound}

The web client can sound a tone while there are unacknowledged critical alarms.
**The tone is off to begin with.** "Sound Alarm on Event" in "Settings" turns it
on. At an operator's workstation, turn it on before starting work and check the
computer's volume.

- To have the tone on from the start for everyone who has not chosen, contact
  us: we turn it on for your Server.
- Your own choice is stored with the account and shared with the Client: a tone
  turned off in one is off in the other. In the Client the tone is on to begin
  with, so after working in the Client under the same account it may sound in
  the web client too.

{: .warning }
> **After opening or reloading the page, click it once.** A browser plays no
> sound until the user has done something on the page. A normal sign-in with the
> button is enough; after an automatic sign-in without a click the tone may stay
> silent.

### An alarm while the page is in the background {#alarm-background}

If an alarm arrives while another tab is open or the browser window is minimised,
the tab's title blinks and shows the number of new alarms. It goes back to normal
when you return to the page.

"Settings" has two more ways. Both are off to begin with, and the choice is kept on
this computer only:

- **"System Notification of New Alarms"** — a notification of the operating system
  with the most severe of the new alarms. The browser asks for permission. The
  notification is silent unless the alarm tone is on. Notifications are not
  available on a phone, or at an address without https.
- **"Speak on Alarm"** — one sentence aloud when an unacknowledged critical alarm
  appears, or when there are too many alarms. Like the tone, it is heard only
  after the first click on the page.

For past events, use the event journal: choose "Historical" with the "Events" button in
the line of tabs, then the period, the severity and the source; the search is beside
them. Besides the last minutes, hours and days there are periods of the calendar: today,
this week, this month, and the previous day, week and month. "Stop" or *Esc* ends a long
reading of history; the events that have come stay.

The journal can be limited to objects:

- **"Area"** shows the events of one substation, or of another group of the top level,
  with all that is in it; beside the name is the number of unacknowledged alarms;
- **"Events"** in the menu of an object opens a journal of that object only;
- a signal or a group can be dragged from the tree to the journal, and a signal can be
  ticked in the tree.

The chosen objects are listed above the table, and the cross removes one. "Unacknowledged
only" leaves the events that wait to be acknowledged, and the severity "Other…" sets a
threshold of your own from 0 to 1000. The period, the search, the objects and
"Unacknowledged only" are kept with the page; the severity and the source are not.

Under the button with three dots:

- "Statistics…" — how many events there are of each severity and of each object, and how
  many of them are not acknowledged; "Copy" puts the tables on the clipboard;
- "Export…" and "Print…" — all the events that pass the filters, not only the open page
  of the journal.

![]({{ '/img/web-client-events-en.png' | relative_url }})

*The event journal: severity is shown by row colour and in words.*

## Control {#control}

1. Select the object and press "Control…" in "Inspector" or in the right-click
   menu of its table row. If it cannot be controlled, the reason is given there.
2. Enter the new value. A discrete object has two large buttons instead of the
   field, with the state names set in the project, or "ON" (1) and "OFF" (0) where
   there are none. The present state is marked "now"; nothing is chosen in advance.
3. Review the command: the object's full path, the current value, the command,
   the operator, the time and the stage. The command is sent to physical
   equipment and cannot be undone remotely.

With **one-stage control**, "Review" opens the review, and "Confirm write" sends
the command to the device.

With [**two-stage control**]({{ '/en/client/' | relative_url }}#two-stage),
"Select" first has the device reserve the output circuit without switching
anything. The review appears only after the device has accepted the selection,
and "Send command" sends the command.

* "Cancel", *Esc*, signing out and closing the page release the selection. If it
  could not be released, the web client says so where it can: the device may stay
  selected until its own timeout expires.
* If the message says there was no answer to the command, it may have been
  executed. Check the state of the object before sending it again.
* If the object has a control condition, the window shows it with the present
  values it depends on. While the condition is not satisfied, or its data is not
  valid, the command cannot be sent. If the web client cannot check the condition
  itself, it says so, and the Server decides.
* The web client notes a command that was done in the list of events. "Report a
  successful command" in "Settings" turns these notes off. A command that failed is
  always reported.

### Manual input and locking {#manual-input}

[Manual input]({{ '/en/client/' | relative_url }}#manual-input) sets the object's
value in the system; no command is sent to the equipment. Manual input and
unlocking need the "Control" right.

1. Select the object and press "Manual input…" in "Inspector" or in the right-click
   menu of its table row.
2. Enter the value. For a discrete object press the button of the state you need.
3. To keep values from the device from replacing it, tick "Ignore values from the
   device (lock)". Without the lock the entered value stays until the device
   reports the next one.
4. Press "Write".

The entered value reads "Good, entered by hand" in the quality columns and
"entered by hand" in "Inspector". Beside the value itself, in tables, on
sheets and in "Inspector", is the letter "M". A display has the same letter at the corner of the
element, or a lock instead of it while the object is locked. The mark goes with the next value from
the device.

While the object is locked, "Inspector" says "The object is locked: values from
the device are ignored." Another manual input does not release the lock. To
release it, press "Unlock…" and confirm: the next value from the device replaces
the entered one.

## What else is available {#features}

* Graphs, tables, sheets, summaries and archived data, with export to Excel and CSV.
* Vidicon and Modus displays with live values; they need no separate display
  module.
* [Windows about devices](#devices): connection states, the exchange with a device,
  counters.
* Changing limits, object parameters and retransmission rules, given the rights.
* For an administrator: [managing users](#users) and their roles, the password
  policy, [linking external
  accounts]({{ '/en/dev/users/' | relative_url }}#external-accounts), the audit log, configuration export and import.
* For an engineer and an administrator: object types and [editing displays](#display-editor).

### Managing users {#users}

An administrator opens "Users" and does here what the Client does.

* **Add a user**: press "Add user" at the top of the window, enter the name, the
  password twice and, if needed, a description. A new user has no roles: assign
  them.
* **Roles, disabling, deleting**: select the user. The commands are in the Inspector
  and in the context menu of the row: "Set password…", "Roles…", "Disable account"
  or "Enable account", "Delete".

The built-in account `root` has all rights without roles. It cannot be disabled or
deleted, so "Set password…" is its only command. The Server does not let a service
account be deleted or changed either.

What happens to the user's open sessions is described in [Cutting a user off at
once]({{ '/en/dev/users/' | relative_url }}#cut-off).

### Windows about devices {#devices}

The Devices pane shows the links and the devices with the state of their connection.

An engineer and an administrator add new ones here: press "+" at the top of the pane,
choose what to add and type its name.

* **A link**, IEC 60870-5-104, IEC 60870-5-101 or MODBUS, and **an IEC 61850 device**
  are added at the root.
* **An IEC 60870 or a MODBUS device** is added to a link: select the link in the tree
  first.

A new link or device is disabled. Set the address, the port and the other parameters in
the "Parameters" window, which "Properties" in the right-click menu opens, and clear "Disabled"
there. If you may not add devices, the web client says
why.

* **Device Watch** shows the exchange with one device as it happens. Right-click the
  device and choose Watch. Click an IEC 60870-5-104 frame to see it decoded beside
  the table. The arrow in the corner folds the decoded frame into the "Frame" stripe at
  the right edge, and a click on the stripe brings it back. The tab carries the name of
  the device. It remembers the device and whether the frame is folded: open the page
  again, and it is as you left it. Tags and
  folders do not have this command. The "For a period" mode reads the log of the device
  from the archive in place of the current exchange. "Frame trace" asks the Server to
  record the frames themselves while it is on; the status bar tells whose frames are
  captured. The log can be saved to a file, exported to Excel or CSV and printed.
* **Commands to a device**: "Poll device", "Synchronize clock", "Disable" and "Enable".
  They are in the right-click menu, in "Inspector" and in the command palette. The web
  client asks before it disables a device: the data of a disabled one is not updated, and
  nothing can be controlled through it. On a phone every command asks. The status bar tells
  for half a minute how a command ended, and the "Events" pane for longer. A link can only
  be disabled and enabled. You need the Control or the Configure right.
* **Retransmission** shows which tags the Server sends to an IEC 60870 or a MODBUS
  device and at which addresses. The tree shows only the device itself: right-click it and
  choose "Retransmission table". A link does not have this command. The tab carries the
  name of the device. To see the table of another one, select it in the Devices tree, and
  the tab remembers it. The table shows the tag, its current value with the quality mark,
  the address and the status: "Normal", "Duplicate address" when another rule takes
  the same address, or "Tag not found" when the Server has no such tag. Everybody
  can see the table, and an administrator changes it. While the table is open, the tags in
  the "Objects" tree have checkboxes: tick a tag and it gets a rule with the next free
  address, untick it and the rules of the tag are deleted. To delete several rules, select
  the rows with Ctrl or Shift and press Delete. Another way is to select tags in the tree
  and choose "Create retransmission rules…" in the right-click menu: there you set the
  device, the first address and the step, and the tags already sent to that device are left
  out. To set the other parameters of a
  rule, such as the value format of a MODBUS one, select it and press "Rule properties…"
  in "Inspector".
* **Analog signal formats** (in "Engineering") is the shared list of formats: a name and
  a number of decimal places. To show a tag by one, choose it in the tag's "Parameters",
  in the "Shared format" field. Change the number in the list, and every tag with that
  format shows its values the new way. A format that a tag still uses cannot be
  deleted. An engineer sees the list, and an administrator
  changes it.
* **Device metrics** is a table of all devices: how many messages were received and how
  many times the connection was made again. Open it with the Device metrics command in
  the command search. "Metrics" in the right-click menu of a device, or "All metrics" in
  "Inspector", shows every variable of that one device.
* **Protocol debugger** shows the web client's requests to the Server and the replies. It
  helps to find faults and is open only to an engineer and an administrator. Each request
  tells whether it is done and how long it took. "Save trace" writes the messages shown
  to a file.

### Creating and deleting objects {#edit-objects}

An engineer and an administrator change the set of objects in the tree itself.

**Create one object.** Right-click a group and choose "Create…". Say what to create and
name it. A group takes a group, a discrete or an analog signal; the folders of formats,
simulated signals and history databases take objects of their own; an IEC 61850 device
takes a report control block. If nothing can be created in the object you chose, the web
client takes the nearest group above it. The new object appears selected in the tree, and
an administrator gets its "Parameters" at once.

**Create a series of signals.** In the same window press "Series of signals…", or select a
group and find "Multiple create…" with the command search. Give a name with a
number in it, for example `Breaker {nn}`, the first number, the step and the count, at most
1000. For the signals to have a source at once, choose an IEC 60870 or a MODBUS device and
give the first address and the address step. The table shows every signal beforehand. Those
whose name or NodeId is taken are left out. If some signals could not be created, the window
stays open and says why: press "Create" again and only the missing ones are created.

**Create signals from device data**, for example "the device is online". In the same
window press "From device data…", choose the device or the link and tick its variables.
Each becomes a signal of the group with its source already set.

**Bind an IEC 61850 channel.** Drag a variable or a control object from the tree of the
device:

* to a group: the group gets a signal bound to the channel;
* to a signal: a variable becomes its source, a control object its control channel.

Objects and devices are in different panes: move over the "Objects" button at the left
edge without letting go of the mouse, and the pane changes. The web client asks before it
changes anything.

**Copy.** Select objects and choose "Copy" in the right-click menu or press Ctrl+C (⌘C on a
Mac). Then select a group and choose "Paste…" or press Ctrl+V. The copy gets the
parameters the object had when it was copied, and everything inside it. If the group has
that name already, a number is added to it. The source of a signal stays the same: if the
copy needs another, change it in "Parameters". A link or a device is pasted disabled, so
that one address is not polled twice. The limits are carried over only if you may control.
The alias stays with the original signal.

**Delete.** Select one object or several and press Delete, or choose "Delete…" in the
right-click menu. A group is deleted with everything inside. This cannot be undone.

The tree shows by itself what other users created or deleted.

### Object parameters {#parameters}

An administrator changes the parameters of one object in the "Parameters" window, and those
of all the items of a group in the "Configuration" table: right-click a group and choose
"Element Properties". The "Parameters" window collects changes until you press "Apply". In
the table a double click opens a cell, and it is written at once.

**The source of a signal** is a device and a channel. Double-click the primary input, the
backup input or the output (in the "Parameters" window, press "Change…") and choose the
device, then the name of the signal in it. In place of a device you can give a formula, or
"None".

**The transport of a link** is how it reaches the device: TCP or UDP, as a client or a
server, or a serial port. Give the address and the port; for a serial port, its name, speed
and the other settings. "Default" leaves the choice to the Server.

**The address map and the limits.** An IEC 60870 or a MODBUS device has the "Address map" tab
in the "Parameters" window: which tag stands behind each address, and which addresses are
taken twice. The "Limits" tab shows the limits of all the analog tags of a device or a
group. Both are read-only.

**The look of the table.** A click on a heading sorts the rows, the edge of a heading sets
the width of the column, and the right-click menu moves and hides columns. The look is kept
for your account, one for each kind of objects.

**The history databases** are a table of the same kind. An administrator changes how long
values are kept; the counts of items, written values and waiting tasks refresh by
themselves every 5 seconds.

### Object types {#object-types}

If your site has many pieces of the same equipment, such as pumps or machines,
describe it once as a type and create as many objects from it as you need. Each
object is an ordinary group with ordinary tags: they have history, alarms and
access rights like any others. An engineer or an administrator changes types in
the "Engineering" mode of the activity bar, which shows them as a tree.

1. Press “+” beside the “Object types” heading and name the type, for example
   “Pump”. The tab “Type: Pump” opens.
2. In “Structure”, enter the name of a variable, for example “Current”, and press
   “Add variable”. On the right, set its kind (analog or discrete), its source,
   engineering units in two languages, limits and other settings. Every object of the type gets a
   tag from each variable.
3. Press “Check and apply”, read what will change, and press “Apply”.
4. In the "Objects" pane, open the menu of a group and choose “Create by type…”.
   Give the type, the name, the count, the device, the first address and the
   address step: the window shows which objects will be created.

The source can also be a formula. It and the other settings may hold
placeholders. Each object gets its own value for them:

| Placeholder | What replaces it |
|---|---|
| `{name}` | the object's name when it was created |
| `{device}` | the object's device |
| `{address}`, `{address+2}` | the object's first address; the same plus 2 |

For example, the channel {% raw %}`{{device}!HOLDREG:INT16:{address+2}}`{% endraw %} of an object
whose first address is 100 reads register 102.

When a type changes, its objects change with it:

* A setting you changed by hand on an object's tag stays as it is. Before you
  apply the change, the table shows which settings stay.
* A variable added to the type gives a new tag to all of its objects. If you
  remove a variable from the type, the tags made from it stay as ordinary tags,
  with their history.
* After a type is deleted, its objects stay as ordinary groups with ordinary
  tags.

“Objects” lists the objects of the type and the changes made to them by hand. You
can return one such change to the type, or the whole object, which also brings
back deleted tags. An object can be unlinked from its type: it stays an ordinary
group and no longer changes with the type.

Your changes to a type collect in the tab until you apply them. “Check and apply”
shows a table: the object, the tag, the setting, what it is now and what it will
be. Nothing changes on the Server before you press “Apply”. If somebody else
changes the configuration in the meantime, the tab keeps your changes and asks
you to check them again.

You cannot yet put one type inside another, make a type from an existing group,
or move an object to another type.

## Limitations {#limits}

This work still needs the Client:

**Operator**


* The alarm's state in words ("active", "acknowledged").

**Manager**

* Printing a graph with a heading.

**Engineer and administrator**

* Moving an object to another group in the tree.
* Drawing new shapes on a display, symbols from libraries, binding tags, text and
  formatting: these need the Designer.
