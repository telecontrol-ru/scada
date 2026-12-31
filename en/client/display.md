---
title: Display
nav_order: 2
parent: Client
permalink: /en/client/display/
---

# Display
{:.no_toc}

* TOC
{:toc}

The `Display` window shows Modus schematics (`.sde` and `.xsde` files) and
Vidicon schematics (`.vds` files) stored on the Server. The client draws them with its own display module; the
ActiveXeme component is neither needed nor used. The **Display** menu
lists the available schematics.

> **Caution.** The display module is a separate library which, in version
> 2.6, is not yet included in the Client packages: its licence terms are not
> settled yet, and it is supplied separately. Without it the
> client works, but instead of the schematic the window shows the message
> "No display runtime is installed." («Модуль отображения мнемосхем не
> установлен.») — in that case contact Telecontrol (see
> [When a schematic is not shown](#not-shown)).

Preparing a Modus schematic, binding it to objects and getting it to workstations is
described in
[A Modus schematic from drawing to workstation]({{ '/en/dev/displays/' | relative_url }}#workflow),
and where schematic files come from in [Files]({{ '/en/client/files/' | relative_url }}).

## Live values on a Modus schematic {#live-values}

Some of what follows (hatching, "?", voltage colours, value boards) is drawn
only by the display module's next build — see
[A display module from an earlier build](#old-runtime).

Shapes of a Modus schematic that the designer bound to SCADA objects (the
`ключ_привязки` property — see
[Binding objects]({{ '/en/dev/displays/' | relative_url }}#binding)) show
those objects' present state and update with it:

* **A switching device** (a shape with the *положение*, "position", property)
  is drawn closed or open from the value of its discrete (ТС) object: a
  non-zero value is closed, zero is open. A breaker square is filled with the
  colours the schematic's settings define for a closed and an open breaker;
  when the schematic defines none, bright green when closed and red when
  open. An **отделитель** (separator) is drawn with the same symbol as in the
  Modus graphics editor and, as in Modus, does not show its position: a
  separator with a voltage is drawn in that voltage's colour, any other in
  black. Read a separator's position in a table or the Inspector.
* **A text field** (a shape with the *текст*, "text", property) shows the
  value of its measured (ТИТ) object the way a table does: with its units and
  with a "?" mark on an unreliable value. When there is no value — the
  object is not found, not connected, or has not reported a value yet — the
  field shows "?" alone, not the text its designer drew.
* **A value board** is drawn as the Modus graphics editor draws it — a box in
  its own background colour with no outline and a right-aligned number — and
  shows the bound object's value in it.
* When a value is **unreliable** or the object is not connected, the
  switching device is hatched in the bad-quality colour: its position on the
  schematic is not confirmed at that moment. Until a value arrives, a device
  stays in the position its designer drew.
* When the object has **unacknowledged events**, a frame in the critical
  alarm colour blinks around the shape until the events are acknowledged (by
  double-clicking the shape, see [Working with a schematic](#working), or in
  the event panel).

Shapes that are not bound are drawn as the designer drew them.

The instruments and controls that the Modus graphics editor draws as pictures
(*прибор_настраиваемый*, *прибор_реальный*, *РПН*, *орган_управления*,
*орган_упр_самовозвр*, *кнопка*) are drawn by the next build of the display
module with the same Modus pictures: an instrument's needle shows the bound
object's value, and a switch shows its position. The module takes the
pictures from the Modus stencil — the `Stencils` folder holding `Modus.vdc`,
which is supplied with the module and has to stay beside it. A module from an
earlier build (see [A display module from an earlier build](#old-runtime)),
or one without that folder, draws these shapes simplified.

Some other Modus shapes are drawn simplified or not drawn yet. The list is
under [Known limitations]({{ '/en/changes/' | relative_url }}#limits-upgrade).

> **Caution.** Compared with the 2.5.7 Client, a Modus schematic does **not**
> show a binding of an arbitrary shape property (*property_name=alias* with a
> name other than *положение*, *текст* or *значение_базовое*) or the object's
> limits.

## Live values on a Vidicon schematic {#live-values-vidicon}

Shapes of a Vidicon schematic whose tags name an object's address show that
object's present value and update with it, the way their designer drew them:
a breaker changes colour, a disconnector moves its blade, a value field shows
the value with its units and with a "?" mark on an unreliable value.

If the value is **unreliable** or the object is not connected, the shape is
hatched in the bad-quality colour: its position on the schematic is not
confirmed at that moment. A value field is not hatched: an unreliable value
is marked in it with "?" after the value. When there is no value — the object
is not found, not connected, or has not reported a value yet — the field
shows "?" alone, not the text saved in the schematic.

Until a value arrives, and when an object's value disappears, a switching
device and other shapes, except value fields, look as they were saved in the
schematic; when the connection to the object is lost, they are hatched as
well.

When the object has unacknowledged events, a frame in the critical alarm
colour blinks around the shape until the events are acknowledged in the
event panel.

Fields whose formula uses the address's description or units functions show
the text saved in the schematic while the value is reliable; with an
unreliable value or no value they show "?".

## A display module from an earlier build {#old-runtime}

The display module, not the Client itself, draws the marks for unreliable
and missing values (hatching and "?"), voltage colours and value boards. Every module supplied so far (as of Client 2.6.8)
is an earlier build: it does not draw them, and the changes
arrive with the module's next build. An earlier-built module may show an
unreliable or missing value as a reliable one. The Client checks whether the
installed module can mark unreliable values and, if it cannot, shows the
warning "Old display runtime: bad values may not be marked" («Устаревший
модуль отображения мнемосхем: недостоверные значения могут не отмечаться») in
its status bar while a schematic is open.

An earlier-built module also draws open breakers, disconnectors and ground
switches on binary Modus schematics (`.sde`) as closed while they have no
value or are not bound. No warning covers this: the warning checks only
quality marking, so a module that raises no warning may still draw them so.

While a workstation has such a module, do not rely on the schematic to judge
whether a value is reliable: check values and device positions in a
[table]({{ '/en/client/table/' | relative_url }}) or in the inspector until
the module's next build is supplied. Telecontrol supplies it when it is
released.

## Working with a schematic {#working}

What a click does depends on the kind of schematic.

* **Modus schematics** (`.sde`, `.xsde`). A click on a shape bound to an
  object selects that object: the Inspector shows its value, and its commands
  are in the **Item** menu. When several objects are bound to one shape, the
  first is selected. A double-click acknowledges the selected object's
  events; when there are no unacknowledged events and the shape has a
  *гиперссылка* (hyperlink) property, a double-click opens the Modus
  schematic it names. The schematic is looked for relative to the folder of
  the open one and must be inside the workstation's schematics folder —
  copied there or delivered by the Server; a link leading outside that folder
  is not opened. Hyperlinks have not yet been tried on working sites'
  schematics in version 2.6. Bound shapes inside a Graphic Editor group have
  not been checked in version 2.6 — see
  [Binding objects]({{ '/en/dev/displays/' | relative_url }}#binding).
* **Vidicon schematics** (`.vds`) — opened from the same **Display** menu. A
  click on a shape bound to an object selects that object — its commands are
  in the **Item** menu, and the Inspector shows its value. A click with
  *Ctrl* held (*Cmd* ⌘ on macOS) adds the shape to the selection; the
  Inspector then lists the selected objects with their values. When the
  schematic gives a shape a link, a click or a double-click on the shape opens
  the schematic the link names. A double-click acknowledges the object's
  alarms only where the schematic sets it; acknowledge other events in the event
  panel. To have
  the event panel show only the schematic's objects' events, choose *This
  view's events* in it. From Client 2.6.12 there are no "Measurements" and
  "Recent events" panels under the schematic: the Inspector and that event
  panel choice replace them. The
  shapes show live values on the schematic itself — see
  [Live values on a Vidicon schematic](#live-values-vidicon). Above a
  Vidicon schematic are the zoom buttons ("-", "+", "Fit", "100%") and an
  "Export" button (tooltip "Export image"), which saves the schematic as it
  is shown now to a PNG file.

Clicking a shape that has no object behind it, or empty space on the
schematic, clears the selection: the **Item** menu commands, the Inspector and
acknowledgement then apply to no object — not to the one selected before
either.

Right-clicking a shape of a Vidicon schematic opens a menu. At its top are the
items the schematic itself gives the shape: control and manual input open the
object's ordinary window, with the same rights and checks, acknowledgement
acknowledges the object's alarms, and a link opens another schematic. A click on
the shape does the same where the schematic sets it. An item is unavailable when
its tag is not found on the server, or the object has nothing to acknowledge.

A schematic writes nothing to an object by itself. Where an item wrote a value at
once in Vidicon, it opens the control window here, and the value is chosen in that
window. Items that select a channel, write a tag's properties or write several
values at once are not shown.

The menu items and links need the next build of the
display module — see [A display module from an earlier build](#old-runtime). Modus
schematics have no context menu in version 2.6.

To command an object from a schematic, click the shape, then choose the command in the
**Item** menu («Сигнал») or press *Control…* («Управление…») in the
Inspector.

## Schematics on another vendor's OPC UA server {#foreign-server}

From release 2.6.11 the Client also opens Vidicon schematics (`.vds`) when it
is connected to another vendor's OPC UA server. Such a server has no SCADA
Server file store, so the schematic is not uploaded to it but copied into the
workstation's displays folder. The *Open Displays Folder* action (*Settings →
Settings... → Displays*) opens that folder; on Windows it is `C:\ProgramData\Telecontrol\SCADA Client`,
on macOS `~/Library/Application Support/Telecontrol/SCADA Client` in the user's
home folder. Put the file directly in that folder, not in a subfolder. The
schematic appears in the **Display** menu at the next sign-in to the Client.

Bind the schematic's elements to that server's objects in the Designer,
connected to the same server: drag the object from the Tags panel and the
Designer writes a reference such as `{nsu=urn:plant;s=Plant.Temperature}` (see
[The Data tab]({{ '/en/dev/designer/properties/' | relative_url }}#data-tab)).
The reference names the namespace by its URI, not by its number, so the
schematic shows the same object even if the server numbers its namespaces
differently. How such a reference is written in a formula is described in
[Object references]({{ '/en/formulas/' | relative_url }}#references).

## Open the display for a selected object {#goto-object}

When an object is selected in the object panel or in a table, the user
can open the display that contains that object with the `Display`
command in the object's context menu or in the **Item** menu. The command is
available when the client is connected to the Server.

When the command is executed, the system searches for a Modus schematic that
contains the selected object (when several do, one of them is opened).

If a matching display is already open, the existing window is activated.
Otherwise, a new display window is opened.

On the schematic, the shape bound to the object is selected — the same as
clicking it.

The client finds a schematic by the objects bound to its shapes, and it
learns them when the schematic is opened and remembers them on the
workstation. A schematic that has not yet been opened on this workstation may
not be found — open the schematics you need from the **Display** menu once.

If no display contains the selected object, the client shows "Display for item
"…" was not found." («Мнемосхема для сигнала «…» не найдена.»).

## When a schematic is not shown {#not-shown}

Instead of the schematic the window may show one of these messages:

<dl>

<dt>"No display runtime is installed."</dt>
<dd>The client's display module (on Windows, the file
<code>display_runtime.dll</code>; on macOS, <code>libdisplay_runtime.dylib</code>
inside the application) is missing next to the client executable, so
the client works but cannot draw schematics. The second line of the message
gives the reason. The module is a separate library which, in version 2.6,
is not yet included in the Client packages and is supplied separately. The
operator cannot fix
this — contact Telecontrol. Restart the client once the module is in
place.</dd>

<dt>"No display document is assigned to this window."</dt>
<dd>The window was saved without a schematic file. Close it and open the
schematic again from the <b>Display</b> menu.</dd>

<dt>"Cannot open document: …"</dt>
<dd>The schematic file is damaged or in an unsupported format; the reason
follows the colon. Report it to whoever designs the schematics.</dd>

</dl>
