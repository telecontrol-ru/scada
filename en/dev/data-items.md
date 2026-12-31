---
title: Data items
nav_order: 4
parent: Development
permalink: /en/dev/data-items/
---

# Data-item configuration
{:.no_toc}

* TOC
{:toc}

Only accounts holding the Configure right (see
[Users]({{ '/en/dev/users/' | relative_url }})) can create, configure,
delete, copy, or move data items and groups.

Each [data item]({{ '/en/architecture/' | relative_url }}#data-items)
can use up to two data sources for hot standby. If the primary source
loses validity, the system switches to the backup source automatically
and switches back when the primary source recovers.

Each data item can also define one control channel. The control channel
may even be the same exchange channel used as the source of the item's
data.

## Control conditions

A control channel can include a logical control condition. While the
condition is true, the Server carries out control commands to the object and
"Execute" is enabled in the Client's Control window (see the Control
condition property below for details and limitations):

![]({{ '/img/ti-remote-control-enabled-en.png' | relative_url }})

Otherwise, control is blocked:

![]({{ '/img/ti-remote-control-disabled-en.png' | relative_url }})

## Transformations and formulas

Incoming values can be:

* inverted for discrete objects
* transformed by a linear scale for measured values
* calculated using a [formula]({{ '/en/formulas/' | relative_url }})

Object configuration is edited through either `Properties` for a single
object or `Element Properties` for an object group. In the Properties window
changed values are written only by Apply; closing the window, switching the page
or signing out with unapplied changes asks whether to apply them since Client 2.6.8, while Clients 2.6.0–2.6.4
discarded them without asking (see [Properties]({{ '/en/dev/properties/' | relative_url }})).

![]({{ '/img/menu-parameters-en.png' | relative_url }})

## Creating objects

Objects can be created only inside an object group, and groups can be
nested inside other groups. The first group is created at the root of the
object tree, All objects («Все объекты»): select it and choose
`Create -> Group`. Objects are created in the selected group with
`Create -> Status signal object` and `Create -> Analogue measurement object`
(Russian UI: «Объект ТС», «Объект ТИТ»).

Single objects or object series are created through the `Create` menu:

![]({{ '/img/menu-create-object-en.png' | relative_url }})

### Bulk create {#bulk-create}

The `Multiple Create…` command opens a wizard that creates a whole set of
objects from one pattern. It has three steps. If the same equipment has several
tags and will change later, [object types]({{ '/en/client/web/' | relative_url }}#object-types) in the web client
suit it better.

<dl>

<dt>Target and type</dt>
<dd>"What to create" — data items, or transmission rules. A rule forwards
an existing object, so rules are created from a window where the source
objects are selected: select the data items' rows in a
<a href="{{ '/en/client/table/' | relative_url }}">Table</a>, a summary or a
portfolio and choose <code>Create -> Transmission Rules...</code> in the
context menu. Opened that way the wizard creates rules only, one per selected
object, in the order of their identifiers. "Receiving device" picks the
device the values are sent to — see
<a href="{{ '/en/dev/devices/' | relative_url }}#retransmission">Retransmission to a dispatch centre</a>;
it lists the devices that have a transmission table. The wizard opened by
<code>Multiple Create…</code> creates data items only.
For data items it also asks for the "Item type"
(discrete or analog), the "Device" that is their source, and a "Source path
template": the channel address on that device, with the same index tokens as
the name template (see below). Each object gets that address in its Channel
field, exactly as if the device and channel had been chosen in its properties
by hand. For an IEC 60870-5 device it is the information object address (for
example <code>1{nn}</code>); for MODBUS it is a MODBUS channel address (for
example <code>HOLDREG:INT16:{n}</code>). Since Client 2.6.8 the Device list
starts with "No device", followed by the IEC 60870-5 and MODBUS devices; the
first device is selected. The Source path template fills in the selected
device's address itself — <code>{n}</code> for IEC 60870-5,
<code>HOLDREG:INT16:{n}</code> for a TIT and <code>DISCINPUT:{n}</code> for a
TS on a MODBUS device — and follows a change of device or item type until the
field is edited by hand. To create objects without a source (for example for
objects with a <a href="{{ '/en/formulas/' | relative_url }}">formula</a>),
choose "No device" or clear the field; it then reads "Empty: the objects are
created without a source". The Name template starts as "Object {n}" and Count
as 12; set your own. In Clients 2.6.0–2.6.4 the list held every device and
direction (IEC 61850 ones included) with no "No device" entry, the Source path
template was <code>Signal{n}</code>, which is no protocol's address, and the
Name template was <code>TS{n} current</code>.
On objects of a MODBUS device and on TIT objects of an IEC 60870-5 device the
wizard sets <a href="#two-stage-control">Two-stage control</a> to No, on TS
objects of an IEC 60870-5 device to Yes; on objects created without a source
it sets nothing, so they keep the default Yes (so do Clients from 2.6.4 on;
Client 2.6.3 set No on objects without a source too).</dd>

<dt>Pattern: naming and addressing</dt>
<dd>The "Name template", "NodeId template" and "Source path template" take
index tokens:
<code>{n}</code> is the index in decimal, <code>{nn}</code> zero-padded to two
digits, <code>{hex}</code> in hexadecimal. Any other text is copied verbatim,
so "TS{n} current" at index 8 yields "TS8 current". The range comes from
"Start index", "Count" and "Index step". Transmission rules also have "IOA
start" and "IOA step" — the addresses the objects are sent under: the first
rule gets the start address and each next one a step more. "IOA start" is
filled with the receiving device's next free address — the one a rule
created by ticking an object would get. "Count" starts at
the number of selected objects, and the "NodeId template" is empty so that
the Server assigns the rules' identifiers itself.

The "NodeId template" sets the new objects' identifiers in OPC UA form. The
Server accepts only numeric identifiers in the object type's namespace:
<code>ns=1;i=…</code> for TS and <code>ns=2;i=…</code> for TIT; it does not
accept string identifiers (such as <code>ns=2;s=…</code>). The field is empty
by default (it shows "Assigned by the Server" in grey): the Server then assigns
free numbers itself, as it does for an ordinary create.

A live preview is built below — a row-number / Name / NodeId / Status grid;
for transmission rules it also has an IOA column (Russian UI: «Адрес») before
Status. The "IOA start" and "IOA step" fields and the IOA column are shown
only when transmission rules are created; when data items are created they
are absent. Status
marks each row "new" or "exists" (such a node is already there), and a rule
also "address out of range"; a "N new, M conflict" summary sits under the
grid. A rule whose
address is already taken by a rule of the receiving device or by another row
is marked "duplicate address", and the summary adds their count. Such rows are
created; the address can be corrected afterwards in the transmission table.</dd>

<dt>Review and create</dt>
<dd>States how many rows will be created out of the total: "Will create N of
M". Conflicting rows are not counted, so running the wizard again over the same
NodeId pattern completes the set rather than duplicating it. With an empty
NodeId template existing objects are not recognised, and running it again
creates them a second time.</dd>

</dl>

Example: create five TIT objects "Feeder current 1" … "Feeder current 5"
reading addresses 101–105 of an IEC 60870-5 device:

| Field | Value |
|---|---|
| What to create | Data items |
| Item type | Analog (TIT) |
| Device | the IEC 60870 device |
| Source path template | `1{nn}` |
| Name template | `Feeder current {n}` |
| NodeId template | empty |
| Start index | 1 |
| Count | 5 |
| Index step | 1 |

For index 1 the template `1{nn}` gives `101`, for index 5 it gives `105`.

The Pattern step, with its live preview:

![]({{ '/img/bulk-create-en.png' | relative_url }})

Once created, the objects' parameters can be edited in the usual way.

### Service objects

A service object is a TS or TIT object whose channel is not a protocol
address but a variable of the device or direction itself: for example,
whether communication with it is up, or how many messages it has received.
Such an object can be shown on displays, in tables and in graphs like any
other.

The `Create -> Service Items...` command (Russian UI: «Создать — Сервисные
объекты...») in the selected group opens the Create Service Items window
(«Создание сервисных объектов»). In the Device field («Устройство») choose a
device or direction, in the list below it one or more of its variables, and
press Create («Создать»): for each selected variable an object with its name
is created in the group, and that device variable is written into its
Channel field. A Boolean variable becomes a TS object, the others TIT objects
(with a display format without a fractional part).

![]({{ '/img/menu-create-object-service-en.png' | relative_url }})

The Client gets the list of variables from the Server. In version 2.6 every
device and direction has Связь (Communication), Включено (Enabled), Принято
сообщений (Messages received), Отправлено сообщений (Messages sent), Принято
байт (Bytes received), Отправлено байт (Bytes sent), Захват кадров (Frame
capture), Число синхронизаций времени (Clock synchronisations) and Число
полных опросов (General interrogations); a direction also has `ConnectCount`
and `ActiveConnections`, and an IEC 60870-5 direction Состояние связи (Link
state), Номер отправки V(S) (Send sequence number V(S)), Номер приема V(R)
(Receive sequence number V(R)), Подтверждено до (Acknowledged up to), Кадров
без подтверждения (Unacknowledged frames), Повторов в окне (Retransmits in
window), Таймаут передачи (t1) истек (Send timeout (t1) expired), Время
оборота, мс (Round-trip time, ms) and Последнее подключение (Last connected).

The same variable can also be chosen by hand: with a device selected, the
Channel field's list offers its variables.

## Deleting, copying, and moving objects

Objects and groups can be deleted through the `Delete` menu:

![]({{ '/img/menu-delete-object-en.png' | relative_url }})

Copying is available through the `Copy` commands:

![]({{ '/img/menu-copy-object-en.png' | relative_url }})

Objects and groups can also be dragged inside the object tree.

## Object properties

Measured-object properties are configured in the object Properties
window:

![]({{ '/img/ti-parameters-en.png' | relative_url }})

{: .note }
> The Properties window is split into tabs in alphabetical order (on a data
> item the first is Archiving, «Архивирование», then Attributes, «Атрибуты»).
> The device and channel fields are on the Channels («Каналы») tab, grouped in sections, and are labelled differently from the names used
> below:
>
> | Section in the window (Russian UI) | Field label in the window | Field in this manual |
> |---|---|---|
> | Primary input («Основной ввод») | Device («Устройство») | Device |
> | Primary input («Основной ввод») | Channel («Канал») | Channel |
> | Backup input («Резервный ввод») | Device (backup) («Устройство (резерв)») | Backup device |
> | Backup input («Резервный ввод») | Channel (backup) («Канал (резерв)») | Backup channel |
> | Output («Вывод») | Device (control) («Устройство (управление)») | Control device |
> | Output («Вывод») | Channel (control) («Канал (управление)») | Control channel |
>
> The same fields can also be set in the group's
> <a href="{{ '/en/dev/element-properties/' | relative_url }}">Element Properties</a>
> table, in the columns of the same names. Client 2.6.8 has no such sections
> on the Channels tab and sets these fields only in the Element
> Properties table.

The main parameter groups are:

<dl>

<dt>Browse Name (Russian UI: «Обозначение»)</dt>
<dd>In the Attributes group: the identifier the Server assigned to the object
when it was created, for example <code>TIT.646</code>.
<a href="{{ '/en/formulas/' | relative_url }}">Formulas</a> and the Control
condition refer to the object by it.</dd>

<dt>Value archive</dt>
<dd>Selects the archive where object values are stored for later analysis
in graphs, summaries, and the event journal. The retention depth belongs to
the archive, not to the object. See
<a href="{{ '/en/dev/history/' | relative_url }}">Archiving</a>.</dd>

<dt>Name</dt>
<dd>The display name used everywhere in the system. Names do not have to
be unique; full object identification is based on the full path through
the parent groups.</dd>

<dt>Control channel</dt>
<dd>The channel address used for a control command in the protocol
format required by the selected device.</dd>

<dt>Control device</dt>
<dd>Selects the device used as the control-data source for remote
commands.</dd>

<dt id="two-stage-control">Two-stage control</dt>
<dd>Enables two-stage control — select, then execute
(<code>SELECT/EXECUTE</code>). If disabled, the command is executed in a single
stage (<code>EXECUTE</code>). Default: Yes.
The value an object needs depends on its protocol and command:
<table>
<thead><tr><th>Protocol and command</th><th>Two-stage control</th></tr></thead>
<tbody>
<tr><td>IEC 60870-5, single command <code>C_SC_NA_1</code> (a TS object without a type override, or the <code>BOOL:</code> override)</td><td>Yes</td></tr>
<tr><td>IEC 60870-5, set-point <code>P_ME_NC_1</code> or <code>P_ME_NB_1</code> (a TIT object without a type override, or the <code>FLOAT:</code> or <code>INT16:</code> override)</td><td>No</td></tr>
<tr><td>IEC 61850, select-before-operate control model (SBO)</td><td>Yes</td></tr>
<tr><td>IEC 61850, direct control</td><td>No</td></tr>
<tr><td>MODBUS</td><td>No</td></tr>
<tr><td>OPC DA</td><td>No</td></tr>
</tbody>
</table>
The SELECT stage is sent only with the IEC 60870-5
command <code>C_SC_NA_1</code> and to IEC 61850 objects whose control model is
SBO; for other IEC 60870-5 commands, for IEC 61850 objects with direct
control, for MODBUS devices and for OPC objects the Server refuses the select, sends nothing
to the device, and the command is not executed — set No on such objects if
they have Yes.
The Server learns an IEC 61850 object's control model from the device itself,
and the configuration does not hold it, so the Client sets Yes on IEC 61850
objects however they are created, dragging from an IEC 61850 device included.
Set No if the device does not support select-before-operate.
If the operator declines to execute after the select (answers no or closes
the confirmation prompt), the Server releases the
selection on the device: for IEC 60870-5 by deactivating the
<code>C_SC_NA_1</code> command (cause of transmission 8), for IEC 61850 with
the Cancel service. If the device refuses
to release the selection, it stays in force until the device's own select
timeout, and the Client says so in the current events panel (see
<a href="{{ '/en/client/' | relative_url }}#two-stage">Two-stage control</a>).
<br><br>
<b>How the Client sets the value.</b>
The Client creates a new object with the value its
device calls for: No on objects that
cannot be controlled in two stages (every object of a MODBUS device, OPC
objects and IEC 60870-5 objects whose command is a set-point rather than
<code>C_SC_NA_1</code>), Yes on the rest. Clients from 2.6.4 on take an IEC 60870-5
object's command from the type override in its Control channel:
<code>INT16:</code> and <code>FLOAT:</code> are set-points (No), <code>BOOL:</code>
is <code>C_SC_NA_1</code> (Yes); without an override a TIT (analog) object
gets No and a TS object Yes. It does so for objects
created one at a time; the <a href="#bulk-create">Multiple Create</a> wizard
does not fill the Control channel, so it decides by device and object type
only: No on MODBUS and IEC 60870-5 TIT objects, Yes on IEC 60870-5 TS objects;
on objects of other devices it sets nothing. The device is the one
named by the Control channel, or by the Channel when no control channel is
set; an object with no channel gets Yes.
When an object's channel moves to another device, or the IEC 60870-5 type
override in its Control channel changes, and the value still equals the one
the Client would have set for the old channel, the Client changes it to the
new channel's value. So a value set by hand is kept only when it
differs from the old device's (Yes on a MODBUS object, say): Yes set by hand
on an object with no channel becomes No when the object is bound to a MODBUS
device, and No on a MODBUS object becomes Yes when it moves to an
IEC 60870-5 single command. A move to an OPC device sets No, and on a move
to an IEC 61850 device the value is kept: only the device knows whether the
object selects.
<br><br>
<b>Note: earlier versions.</b>
Objects created with a 2.5.7 or 2.6.0 Client are not changed
by themselves: check such MODBUS, OPC and IEC 60870-5 TIT objects, and
IEC 60870-5 objects with an <code>INT16:</code> or <code>FLOAT:</code> override,
and set No — now, before the Server is upgraded. Client 2.6.3 did not take the type override (see
<a href="{{ '/en/protocols/' | relative_url }}#iec-60870">IEC 60870-5</a>) into
account: check the value on objects it created with <code>INT16:</code>,
<code>FLOAT:</code> or <code>BOOL:</code>; it also set No on objects the
wizard created without a source (Clients from 2.6.4 on leave them Yes).
The refused select described above is a 2.6 Server's answer. A 2.5.7 Server confirms the
select of MODBUS and OPC objects and of IEC 60870-5 commands other than
<code>C_SC_NA_1</code> without asking the device; on a declined command
Clients from 2.6.4 on report no selection (Client 2.6.3 reported that the device
stays selected although nothing was selected); controlling an IEC 61850 direct-control object through a 2.5.7
Server fails, and the command is not executed (see <a href="{{ '/en/client/' | relative_url }}#two-stage">Two-stage
control</a>).</dd>

<dt>Lock</dt>
<dd>Yes — the object ignores values from the device and keeps the value set by
manual input (quality flag <code>B</code>). Default: No. See
<a href="{{ '/en/architecture/' | relative_url }}#manual-write">Manual input and blocking</a>.</dd>

<dt>Channel</dt>
<dd>Defines either the information-object address in the selected
protocol format or a calculated [formula]({{ '/en/formulas/' | relative_url }})
when no device is selected.</dd>

<dt>Device</dt>
<dd>Selects the primary source device. If no device is selected, the
channel field is interpreted as a formula.</dd>

<dt>Backup channel</dt>
<dd>Defines the information channel or service object for the backup data
source.</dd>

<dt>Backup device</dt>
<dd>Selects the backup source device.</dd>

<dt>Control condition</dt>
<dd>A logical expression that enables or blocks control. It usually
references discrete-object aliases or their designations, such as
<code>TS.1379</code> (see <a href="{{ '/en/formulas/' | relative_url }}">Formulas</a>).
Do not start it with <code>=</code>. The Server checks the condition on every
control command to the object — from the Client's Control window, over
retransmission from a dispatch centre, or from external OPC UA clients. While
the condition is not met or its value is bad, the Server refuses the command,
and the event journal records it as failed. If no value of the condition has
arrived yet (right after start-up, for example), the Server waits up to
2 seconds for one and decides on it; if none arrives, the command is refused.
Manual input is not restricted by the condition. The Control window
checks the same condition in advance and does not let the command be sent.
The condition does not replace an interlock in the device itself. The
condition may refer to a device channel, inside an expression too, such as
<code>{IEC_DEV.1!5} = 1</code>: the Control window and the Server evaluate it
the same way.</dd>

<dt>Stale timeout, s</dt>
<dd>The staleness period in seconds. A value is marked stale when no new value has arrived for longer than this period; it
is measured from the value's source timestamp, and a value without a
timestamp is stale at once. A value set by manual input is never marked
stale. 0 (the default) disables the check.</dd>

<dt>Parameters</dt>
<dd>The display format of a discrete object. For discrete objects, selects the display format used in the UI.
The available formats can be managed from <code>More -&gt; Formats</code>. See <a href="{{ '/en/dev/formats/' | relative_url }}">Discrete signal formats</a>.</dd>

<dt>Inversion</dt>
<dd>Used only for discrete objects to invert the received state.</dd>

<dt id="alarm-state">Alarm state (Russian UI: «Аварийное состояние»)</dt>
<dd>Discrete objects only: the state that is an alarm, for example "Включено
(1)" (on) for a "Pump fault" signal, or "Отключено (0)" (off) for a door
contact that opens with the door. Default: "Нет" (none), so changes of the
object are recorded as ordinary "State change" events and raise no alarm.
With a state set, entering it starts an alarm ("Alarm: Signal is on" or
"Alarm: Signal is off") and leaving it ends the alarm ("Signal is normal"); the
alarm stays in the event panel until it has both ended and been acknowledged.
The state is compared after inversion. An unreliable value, such as one from a
device that lost communication, neither starts nor ends the alarm. If the
signal is already in the alarm state when the property is set or the Server
starts, the alarm is raised at once.
<strong>The alarm carries the object's Severity</strong> (default 10), at which
it is neither coloured nor audible. Give such an object Severity 800 or
higher.</dd>

<dt>Transformation</dt>
<dd>For measured values, defines how incoming data is processed. Default:
None.
  <dl>
  <dt>Linear</dt>
  <dd>Applies offset and scale transformation.</dd>
  <dt>None</dt>
  <dd>Disables transformation.</dd>
  </dl>
</dd>

<dt>Logical minimum and maximum</dt>
<dd>Define the logical value range and the Y-axis range used by
graphs. Defaults: minimum −100, maximum 100. Set the logical range of every
TIT object to its real scale; otherwise graphs show it on a −100…100
scale.</dd>

<dt>Physical minimum and maximum</dt>
<dd>Define the physical value range used in linear scaling. Defaults:
minimum 0, maximum 65535.</dd>

<dt>Alias</dt>
<dd>A unique system-wide alias used in formulas, logical expressions,
tables, graphs, and schematic bindings. Aliases may contain Cyrillic or
Latin letters, digits and the underscore <code>_</code>, but no spaces. For
a <a href="{{ '/en/formulas/' | relative_url }}">formula</a>
to reach an alias, it must start with a letter or <code>_</code>.</dd>

<dt>Severity (Russian UI: «Важность»)</dt>
<dd>A number from 1 to 1000, default 10. The object's events carry it, and it
colours and filters them in the event journal and the current-event
panel.</dd>

<dd>Event rows are coloured by severity:</dd>

* 800 and above: red background ("Critical", alarm)
* 600 to 799: yellow background ("Warning")
* below 600: not highlighted

<dd>An unacknowledged event is marked by a dot in the first column and by
"— pending —" in the acknowledge-time column; the row colour comes from the
severity alone. See <a href="{{ '/en/client/events/' | relative_url }}#severity">Severity</a>.</dd>

<dt>Range limiting</dt>
<dd>Clamps the value to the logical range.</dd>

<dt>Aperture</dt>
<dd>Filtering group, TIT only: the smallest change of value that is accepted;
smaller changes are ignored. In the object's units; 0 (default) means no
filtering.</dd>

<dt>Deadband</dt>
<dd>Filtering group, TIT only: values smaller in magnitude than this are
forced to zero. In the object's units; 0 (default) means unused.</dd>

<dt>Limits</dt>
<dd>Limits group, TIT only: low alarm, low warning, high warning and high alarm
limit. An empty value means the limit is not set. They can be changed here or
with the Limits command — see
<a href="{{ '/en/architecture/' | relative_url }}#limits">Limit checks</a>.
Changing a limit needs the Control right: without it the limits are read-only
in the properties, even with the Configure right.
<strong>WARNING: a limit event gets the object's Severity</strong> (10 by
default), and at that severity it is not highlighted. Give an object with
limits a Severity of 600 or higher for its limit events to show as warnings,
or 800 or higher to show as alarms.</dd>

<dt>Display</dt>
<dd>Controls how a measured value is formatted:
  <dl>
  <dt>Engineering units</dt>
  <dd>The unit suffix shown after the value.</dd>
  <dt>Format</dt>
  <dd>A number pattern the value is displayed with; the default is
  <code>0.####</code>. The number of characters after the point is the number
  of decimal places the value is rounded to. A <code>0</code> after the point
  is a required digit and is always shown; a <code>#</code> is optional, and
  trailing zeros in its place are dropped. The part before the point has no
  effect. Examples: <code>0.####</code> — up to four decimals (10.5 is shown
  with one decimal place, 10 with none); <code>0.00</code> — always two
  (10 is shown as 10.00); <code>0</code> — a whole number. The pattern always
  uses a point, whatever decimal separator the screen shows. It has no effect
  while the object has a shared format.</dd>
  <dt>Shared format</dt>
  <dd>A format from the list that all analog signals share. It has a name and a
  number of decimal places: with two, 10 is shown as 10.00. Changing the number
  changes how every object that uses the format is shown. The engineering units
  always come from the object itself. An administrator keeps the list in the web
  client: "Engineering", "Analog signal formats".</dd>
  </dl>
</dd>

<dt>Simulation</dt>
<dd>Simulation group. Yes — the object takes its values not from the device
but from the simulation signal chosen in the Simulation signal field. Default:
No. An object group has the same flag: when it is on for the group, every
object in it that has a signal chosen is simulated.</dd>

<dt>Simulation signal</dt>
<dd>Simulation group: the signal that feeds the object in simulation. Without
the Simulation flag on (on the object or its group) this choice has no
effect.

Signals are created in the Simulated signals window (<code>More -&gt; Simulated
signals</code>) with <code>Create -&gt; Simulation signal</code>. A signal has a Type — the
waveform (default: random; also sawtooth, step, sine or cosine) —
Period, ms (60000), Phase, ms (0) and Update, ms (1000). What each
waveform does is described in <a href="{{ '/en/dev/simulation/' | relative_url }}">Simulated signals</a>.</dd>

</dl>
