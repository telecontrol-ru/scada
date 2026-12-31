---
title: Client
nav_order: 7
has_children: true
permalink: /en/client/
---

# Client
{:.no_toc}

* TOC
{:toc}

## Limitations of version 2.6 {#limitations}

Before working at an operator workstation, read the Client limitations
collected under
[Known limitations — Working with the Client]({{ '/en/changes/' | relative_url }}#limits-client):
in particular, the alarm tone is off for every new account. The limitations of the whole release are collected under
[Known limitations]({{ '/en/changes/' | relative_url }}#known-limitations).

The 2.6 Client connects to Telecontrol's hosted Server with the "OPC UA"
server type (see [Connection to the Server](#connection)). At sites that stay
on a 2.5.7 Server (see [Server 2.5.7 and on-site
installations]({{ '/en/server/' | relative_url }}#legacy)), the 2.6 Client is
connected to the 2.5.7 Server. The Client works this way from release 2.6.3: Clients of earlier releases
cannot perform two-stage control with a 2.5.7 Server. The 2.6 Client has not
yet been tried against a working 2.5.7 Server. What does not work with
a 2.5.7 Server, and how it differs from what this page describes, is listed
under [Known limitations — Before upgrading from 2.5.7]({{ '/en/changes/' | relative_url }}#limits-upgrade); on this
page the differences for [two-stage control](#two-stage) and
[shift handover](#shift-change) are noted separately.

{: .warning }
> **With a 2.5.7 Server the alarm tone is off at first sign-in.**
> The first time each account signs in on each computer, including right
> after the Client upgrade, the alarm tone is off: switch it on and ask the
> engineer to raise a test alarm. This is needed once — at the account's
> first sign-in on that computer, not at every shift handover (see
> [The alarm tone]({{ '/en/client/alarms/' | relative_url }}#tone) and
> [Shift handover](#shift-change)). On macOS this tone is the only audible
> alarm.

## Main areas

The graphical client is the main operator application. It provides access to diagrams, tables, graphs, event windows, configuration tools, and data export functions.

Main client window:

![]({{ '/img/workbench-window-en.png' | relative_url }})

The main window contains the title bar, the main menu and a status bar.
Operators work with multiple views inside pages and
can switch between open windows without leaving the application. The window's
regions are described in detail on the
[Operator workbench]({{ '/en/client/workbench/' | relative_url }}) page.

## Menus

The menu bar provides these main groups of commands:

* **Display**: open available schematic displays
* **Table**: *New Table*, *New Custom Table*, *New Data Table* and *Group
  Table*, followed by the tables saved to [Favourites](#favorites)
* **Graph**: *New Graph*, which opens a new graph window, followed by the
  graphs saved to [Favourites](#favorites)
* **Item**: the commands that apply to the selected object or device and to
  the active window — the same as the context menu
* **More**: open the current-events panel (*Events*) and the *Event Journal*,
  the object, hardware and file panels, engineering and configuration import
  or export tools, and *Connect to Server...* / *Disconnect from Server* (see
  [Connection to the Server](#connection))
* **Page**: create, rename, duplicate, delete and switch pages
* **Window**: rename, close, restore, and favorite open windows. Its *New*
  item (available while at least one window is open) opens **another main
  window** of the client, in the same session and under the same account.
  Closing one of several main windows does not end the session: the client
  ends it only when the last main window is closed (see
  [Shift handover](#shift-change))
* **Settings**: *Settings...*, which opens the settings screen, and *Change
  Password...*, with which a user changes their own password (see
  [Changing a password]({{ '/en/client/workbench/#set-password' | relative_url }}))
* **Help**: open online documentation or show client version. A client
  started with the command-line option `--debug` also has *Debugger* and
  *Debug Information* here; see
  [Debugger]({{ '/en/client/debugger/' | relative_url }}) and
  [Command-line options]({{ '/en/client/command-line/' | relative_url }})

The settings screen groups the settings into categories:

* **Appearance** — Language, Colour scheme and Style.
* **Events & alarms** — *Sound Alarm on Event*, *Speech*, *Show Events on Arrival*,
  *Hide Events on Acknowledge*, *Flash Main Window on Event*. See
  [Alarm annunciation]({{ '/en/client/alarms/' | relative_url }}).
* **Control** — *Control Confirmation* (on by default; only an administrator
  can switch it off) and *Control Success Message*. See [Control](#control).
* **Workspace** — *Status Bar*, per client window.

> **Caution.** The status bar is the only place that shows whether the client
> is connected to the Server. Do not turn it off on an operator workstation,
> in any of its main windows.

* **Displays** — *Show Modus topology*, which draws the topology layer over
  Modus displays, and the *Open Displays Folder* action.

See [Settings]({{ '/en/client/workbench/#settings' | relative_url }}) for the
screen itself. *Ctrl+K* opens the
[command palette]({{ '/en/client/workbench/' | relative_url }}#palette):
search for commands and signals by name.

## Status bar

The status bar carries no alarm count: unacknowledged events by severity are
shown by the severity tiles "Critical N", "Warning N" and "Unacknowledged N"
in the context strip along the top (see
[Workbench]({{ '/en/client/workbench/' | relative_url }})). The status bar shows:

* the current-events panel's severity threshold, "Panel filter: severity ≥ N"
  («Фильтр панели: важность ≥ N»), shown only while the panel is filtered. It
  hides events from that panel only: the severity tiles, the tone, the spoken
  announcement, window flashing and *More → Acknowledge All* take every event
  into account. It is changed from the current-events panel's context menu,
  *Severity → Custom...*; see
  [Severity threshold]({{ '/en/client/alarms/' | relative_url }}#threshold)
* the active user name
* the connection state: "Connected" or "Disconnected"
* the Server round-trip time, "Server: N ms" ("No response" while
  disconnected)

## Pages and windows

The central workspace is divided into pages. A client session can have
multiple pages, but only one is visible at a time. Pages are switched from
the list in the `Page` menu, or with the page buttons on the
[section rail]({{ '/en/client/workbench/#activity-bar' | relative_url }}).

The `Page` menu holds its commands in this order:

1. `New` — create a page;
2. `Duplicate` — copy the page with its content;
3. `Rename` — rename the page;
4. `Delete` — delete the current page, kept last behind a separator.

*Page → Delete* asks for confirmation first (No is the default button). The deleted page's windows go
to the recycle list of closed windows and can be restored from the `Window`
menu. The recycle list keeps the 10 most recently closed windows, so a page
with more windows than that cannot be restored in full.

Windows and panels can be arranged freely inside a page. They can be
docked side by side, stacked as tabs, or restored from the `Window`
menu after accidental closure. The recycle list keeps the 10 most
recently closed windows.

The `Window -> Add to Favourites` command stores a window together with its
content under a user-defined name and folder. Favorited graphs and
tables also appear at the bottom of the corresponding `Graph` and
`Table` menus for quick reopening.

## Connection to the Server {#connection}

The Client connects to Telecontrol's hosted Server with the "OPC UA" server
type, in the security mode "Sign and encrypt" (or "Most secure available"),
under a named account; the Client verifies the Server certificate by its
SHA-256 fingerprint, which Telecontrol gives. The "Telecontrol" type
(port 2000) is not used with the hosted Server. The Server address and the
certificate fingerprint come with the service; how to sign in is described
under [Client login]({{ '/en/getting-started/' | relative_url }}#client-start),
and what connecting over OPC UA changes, under [Connecting
Clients]({{ '/en/server/' | relative_url }}#client-connection). The user
profile is kept on the Server with the "OPC UA" type too (see [Shift
handover](#shift-change)).

The status bar shows the connection state, "Connected" or "Disconnected", with
the round-trip time "Server: N ms" beside it. When an answer takes longer than
3 seconds, the time gains a "no response" marker and the event panel gets the
warning "The server has not answered a ping for N ms…" («Сервер не отвечает на
опрос уже N мс…»); when the Server answers again, the panel shows "The server
is answering again." («Сервер снова отвечает.»).

**Losing the connection.** When the connection to the Server drops — including
when the Server is restarted or stopped — the client
adds a warning to the event panel ("Connection to server … lost. …
Reconnecting in N seconds.", «Соединение с сервером … потеряно. … Повторное
подключение через N с.») and reconnects by itself: the first attempt after
5 seconds, then every 30 seconds until the connection is back. Once it is, the
event panel shows "Connection to server established. Login successful."
(«Соединение с сервером установлено. Вход выполнен.»).

> **Caution.** One connection-lost warning does not sound the tone or the
> spoken announcement, but each of them stays unacknowledged: it shows in the
> "Warning" tile and counts towards the "more than ten unacknowledged events"
> condition (see [Which events raise the
> alarm]({{ '/en/client/alarms/' | relative_url }}#escalation)). Acknowledge
> these messages in the event panel. While the status bar reads "Disconnected", no new
> values or events arrive from the Server and control commands are not carried
> out — do not act on the values on screen.

**Connecting by hand.** *More → Disconnect from Server* and *More → Connect to
Server...* end the session and open the sign-in window. Only one of them is
available at a time: the first while connected, the second while disconnected.
The sign-in window these commands open always waits for a name and password
(see [Automatic sign-in](#auto-login)).

**Session ended from another workstation.** If someone signs in with the same
account on another computer and ends your session (see
[Shift handover](#shift-change)), the client says so in the event panel
("Disconnected from server … These credentials are being used to log in from
another workstation.", «Отключено от сервера … С этими учётными данными
выполнен вход на другом рабочем месте.») and does **not** reconnect by itself —
otherwise it would end the session on the other workstation in turn. The
message is an error: it is critical and turns on the tone and the spoken
announcement.

## Shift handover {#shift-change}

Each operator works under their own account: the event journal records who
acknowledged an event and whose action caused it, and the workstation's
settings and pages are kept in the user's profile. The profile is saved on
this computer, and the client also saves it on the Server when it closes and
loads it from the Server at login, so pages and settings follow the account to
another computer. The profile is kept this way with both server types,
"OPC UA" and "Telecontrol"; Client 2.6.8 kept it on this computer only with
the "OPC UA" type.

The first time an account with no profile on the Server signs in, the client
opens the default profile: the previous operator's pages, portfolios and
settings on this computer do not carry over to the new account. Only the
position and size of the main windows are taken from the computer.

To hand over a shift without closing the client:

1. The outgoing operator reviews the client's own messages in the events
   panel and tells the incoming operator about anything still open — for
   example, that a device may have been left in the selected state. Since
   Client 2.6.8 unacknowledged client messages stay in the events panel and the
   journal after disconnection, for the incoming operator too; in Clients
   2.6.0–2.6.4 they were deleted and the incoming operator did not see them.
2. The outgoing operator makes sure the status bar reads "Connected" and
   chooses *More → Disconnect from Server*. The client saves their profile on
   the Server, ends the session and opens the sign-in window.
3. The incoming operator enters their own name and password in the sign-in
   window.
4. The client closes the outgoing operator's pages and opens the incoming
   operator's profile: their pages, portfolios, alarm tone, speech and
   severity threshold. If the incoming account has no profile on the Server yet, the
   default profile opens. Whatever the incoming operator changes is saved into
   **their** profile. The "Control Confirmation" setting is not kept in the
   profile: it is on again at every sign-in.

The sign-in window this command opens always waits for input: the outgoing
operator's stored password is not filled in there (see
[Automatic sign-in](#auto-login)).

> **With a 2.5.7 Server the profile is not kept on the Server.** The client
> keeps the profile in a file on this computer, one for each SCADA account,
> so the incoming operator gets their own pages and settings, not the
> outgoing operator's. An account that has not signed in on this computer
> before starts from the default settings and takes only the window placement
> from the workstation. That includes right after the Client upgrade: the
> earlier shared profile is carried over to no named account, so every account's pages,
> portfolios, favourites, severity threshold and window layouts start afresh.
> Before upgrading, note which pages and portfolios the operators need, so
> they can be rebuilt. **The default settings have the alarm tone off**: the
> incoming operator switches it on, and the engineer raises a test alarm —
> once, at the account's first sign-in on that computer (see
> [The alarm tone]({{ '/en/client/alarms/' | relative_url }}#tone)). Another
> computer keeps its own profile. The "Control
> confirmation" setting is not kept in the profile and is on at every
> sign-in.

A shift can also be handed over by closing the client:

1. "Sign in automatically next time" must be off at this workstation —
   otherwise the client signs the outgoing operator's account in by itself at
   start. If it is ticked, the incoming operator holds *Ctrl* (on macOS,
   *Option*) while starting the client, or presses *Cancel* while the sign-in
   is in progress, **clears the box**, and only then signs in — otherwise the
   client stores the incoming operator's password instead (see
   [Automatic sign-in](#auto-login)).
2. The outgoing operator makes sure the status bar reads "Connected" and
   closes **all** of the client's main windows (if several were opened with
   *Window → New*). When the last one is closed, the client saves the
   profile on the Server, ends the session and exits.
3. The incoming operator starts the client again and enters their own name
   and password in the sign-in window. The client's own messages are lost when
   it closes — pass anything open on by word of mouth.

> **Caution.** Closing one of several main windows does **not** end the
> session: the remaining windows keep working under the outgoing operator's
> account. Before leaving, check the taskbar for other client windows.

The profile is written to the Server only when the client exits and on *More
→ Disconnect from Server*. If saving it fails (for example, because there is
no connection to the Server), the client asks before it ends the session, in a
"Profile Save" («Сохранение профиля») box: "Failed to save the profile to the
server; it is kept on this computer only. Try again? Choose No to continue
without the server copy." *Yes* tries the save again — press it once the
connection is back. *No* ends the session without the Server copy: changes to
pages and settings stay on this computer only. So hand over while the status
bar reads "Connected".

If the sign-in window is closed, the client stays disconnected with the
outgoing operator's pages still on screen; sign in with *More → Connect to
Server...*. If that sign-in is a different account — or it follows a
disconnect whose sign-in window was closed — the client opens the signed-in
account's profile in the same way. When the same account signs in again
after a dropped connection, the open windows stay as they were.

If the account is not allowed several sessions at once (an account created in
version 2.6 allows only one; see
[User configuration]({{ '/en/dev/users/' | relative_url }})) and is already in use
on another computer, signing in asks "The specified username is already in use
by another session. Disconnect the open session and continue?". Answering yes
ends the session on the other computer, whose client then stays disconnected.
No is the default button in this prompt: *Enter* leaves the session on the
other workstation alone and does not sign in.

### Automatic sign-in {#auto-login}

The "Sign in automatically next time" box in the sign-in window stores the
name and password on this computer. While it is ticked, the sign-in window
does not wait for input **when the client starts**: the client signs the last
account straight in. The sign-in window opened by *More → Disconnect from
Server* and *Connect to Server...* always waits for input: the stored password
is not filled in there. Clearing the box and signing in also makes the client
forget the stored password.

> **Caution.** Never tick this box on a shared operator workstation. With it,
> the incoming operator works under the outgoing operator's account: events
> are acknowledged and commands issued in somebody else's name.

The stored password is kept in the operating system's protected store, not
in the client's settings: on Windows it is encrypted by Windows (DPAPI) for
the user account and written to the registry under
`HKEY_CURRENT_USER\Software\Telecontrol\Workplace` (value
`PasswordProtected`); on macOS it is kept in the user's keychain (the
Keychain Access app, item "Telecontrol SCADA Client"). Only the same user
account can decrypt it (on Windows, also on other computers if that account's
profile roams). Still, anyone who signs in to the computer
under that account also signs in to SCADA, so tick the box only on a
computer you trust. A password stored unencrypted by an earlier client version is moved
into the protected store the first time the new version starts, and removed
from the settings. After a client update, macOS may ask whether to allow it
access to the "Telecontrol SCADA Client" keychain item; click Always Allow,
or automatic login will ask for the password.

How to sign in under another account, or clear the box:

* **Hold *Ctrl* while starting the client** (on macOS, *Option* ⌥) — the
  sign-in window appears with the box cleared and no password. Sign in under
  your own account: the client then remembers that automatic sign-in is off.
* **Press *Cancel* in the sign-in window while automatic sign-in is in
  progress.** The sign-in stops and the window waits for input; a second
  *Cancel* closes the window (at start, the client too). The box **stays
  ticked**: clear it before signing in, or the client stores the password of
  whoever signs in and goes on signing that account in automatically.

#### Forbidding automatic sign-in on a workstation {#auto-login-policy}

From Client 2.6.12 an administrator can forbid automatic sign-in on a shared
operator workstation, for every user of the computer. The sign-in window then
does not show the "Sign in automatically next time" box, always waits for
input at start, and deletes a password stored earlier. The setting is a
computer-wide value that a user without administrator rights cannot change:

* **Windows** — a `REG_DWORD` value `DisableAutoLogin` set to `1` under
  `HKEY_LOCAL_MACHINE\Software\Telecontrol\Workplace`;
* **macOS** — the file
  `/Library/Application Support/Telecontrol/SCADA Client/policy.json`
  containing `{"DisableAutoLogin": true}`.

To allow automatic sign-in again, delete the value or the file.

## Commands {#commands}

The commands for the selected object or device are in its context menu (right
mouse button) and in the **Item** menu. A command that does not apply to
the selection is greyed out, and hovering it shows why. Commands the account has
no right to are not in the menu; see
[Windows and commands by right]({{ '/en/dev/users/' | relative_url }}#permission-matrix).

*Copy*, *Paste* and *Delete* also run from the keyboard: *Ctrl+C*, *Ctrl+V*
and *Delete* (*⌘C* and *⌘V* on macOS). *Delete* asks for confirmation from the
keyboard too, with No as the default button. A key acts only when its command applies to the selection; in a
text field or a table, *Ctrl+C* still copies the text of the cells.

**Keys on macOS.** This manual names keys as on Windows. On macOS press *⌘*
instead of *Ctrl* in shortcuts: *Ctrl+K* is *⌘K*, and selecting several rows
with *Ctrl*-click is *⌘*-click. The *Delete* key on a Mac laptop keyboard is
*fn+⌫*.

### Object commands

For the selected object you can open related views or perform actions such
as:

* [Graph]({{ '/en/client/graph/' | relative_url }})
* [Table]({{ '/en/client/table/' | relative_url }})
* [Display]({{ '/en/client/display/' | relative_url }}) — opens the Modus
  schematic that contains the object, or switches to it if it is already open.
  The object's shape is selected on it
* [Data]({{ '/en/client/data/' | relative_url }})
* [Summary]({{ '/en/client/summary/' | relative_url }})
* [Event journal]({{ '/en/client/events/' | relative_url }})
* group table
* *Acknowledge* — acknowledges all of the object's unacknowledged events
* *Unlock* — removes the object's blocking (available only while the object
  is blocked; see [Manual input](#manual-input))
* *Control...* — a control command (see [Control](#control))
* *Manual Input* (see [Manual input](#manual-input))
* *Limits...* («Уставки»): opens the limits of a measured (ТИТ) object; offered
  only on measured objects and only with the Control privilege (see
  [Limits](#limits))

If a matching window is already open for the same object, the client
switches to it instead of opening a duplicate.

### Device commands

For the selected device you can open:

* [Device watch]({{ '/en/client/device-watch/' | relative_url }})
* [Device metrics]({{ '/en/client/device-metrics/' | relative_url }})

You can also:

* enable communication with the device (*Enable*)
* disable communication with the device (*Disable*)
* in the *Device* submenu, *Poll Device* (makes the Server run a forced full
  poll of the device) and *Synchronize Clock* (makes the Server synchronize the
  device clock with the Server clock)

> **Caution.** *Disable* asks for confirmation first, naming the device;
> declining changes nothing. The command changes the configuration: the
> device stays disabled — across Server
> restarts and for every workstation — until *Enable*. The Control privilege
> (the "Dispatcher" level) is enough for it. While the device is disabled the
> Server does not communicate with it, and all of its objects carry the [С]
> (no connection) flag. Before confirming *Disable*, check the device name in
> the prompt, and remember to enable it again. No is the default button in the
> prompt, so *Enter* does not disable the device.

![A confirmation prompt]({{ '/img/message-box-en.png' | relative_url }})

*A Client confirmation prompt. The default button has a frame around it, and
that is the one the Enter key presses, so check which button it is first.*

A forced poll and clock synchronization are offered on devices only, not on
data objects: select the device itself, for example in the equipment panel.

For retransmission projects, the client edits a destination device's
retransmission table — the rules by which selected objects are forwarded to
upper-level systems. Open it with *Transmission table* («Таблица
ретрансляции») on the selected destination device. The table is filled by
selecting objects in the object tree; the addresses of the retransmitted
objects are then set in it. See
[Transmission rules]({{ '/en/client/workbench/#transmission' | relative_url }}):

![]({{ '/img/client-retransmission-en.png' | relative_url }})

### Common commands {#common-commands}

Common commands include printing the active window, opening the event window,
and *Acknowledge All*. In the context menu of the event journal and the event
panel it acknowledges only the events that window shows, after its area,
severity and object filters. In the *More* menu and the
[command palette]({{ '/en/client/workbench/' | relative_url }}#palette) it
acknowledges every unacknowledged event the client receives and every client
message, after a confirmation. Other windows' context menus do not carry it. Events below the
event panel's
[severity threshold]({{ '/en/client/alarms/' | relative_url }}#threshold) are
acknowledged too: the threshold hides them from the panel only (see
[Event panel](#events-panel)).

> **Caution.** *More → Acknowledge All* acknowledges **every** Server event
> the client has received — across the whole system, not only the objects in
> the active window. The client first asks "Acknowledge all N unacknowledged
> events? Every alarm on the whole system is acknowledged, for every
> workstation."; "No" is the default answer. Acknowledgement is recorded on the
> Server, so those events stop being unacknowledged at every other workstation
> too. Acknowledge from the [event panel](#events-panel) or the event journal,
> where the command acts only on the events shown.

## Control {#control}

A telecontrol or teleadjustment command is issued with *Control...* in the
object's context menu or the **Item** menu, or with the *Control…* button in the
[Inspector]({{ '/en/client/workbench/' | relative_url }}#inspector). It needs
the Control privilege.

The command opens the "Control" dialog: the object's name, "Current value:"
and "New value:". For a discrete (TS) object the new value is picked from the
list of states (the state opposite the current one is proposed); for an analog
(TI) object it is typed as a number. The "Execute" button sends the command.
The *Enter* key does not send it: the dialog's default button is "Cancel".

The dialog's first line names the object together with the groups and device
it belongs to, for example «ПС Северная : Q1 : Силовой выключатель».

Until the operator changes the "New value:" field, the proposed value follows
the object's present state: if the state changes while the dialog is open, the
proposal changes with it. Always set the new value explicitly — pick the state
in the list or type the number — even when the proposal is what you want.

A fractional number may be typed with either a decimal point or a decimal
comma: `12.5` and `12,5` are the same.

The "Control" dialog shows the present value with its quality marks: "?"
after a bad value, and the flag letters in square brackets before the value —
С no connection, У stale, Н connection failure, К configuration error,
Р manual input and the rest, the same letters as in the object tree and
tables, all inside one pair of brackets, for example `[СУ]` (see [Reading values and colours](#quality-legend)). The Inspector
labels a value "Bad" when it is bad, and also when the device connection is
lost or there is a connection failure or a configuration error, and labels a
stale value "Uncertain" — the same words as the table's "Quality" column. If the brackets before the value hold С, Н, К or У, the equipment's present
state is unknown.

If the object has a control permission condition, the dialog has a
"Condition:" row. It reads "Satisfied" or, when the condition is not met,
what is required and what the inputs read now, for example "Required:
TIT.211 > 70; now: Temperature T1 (TIT.211) = 58 °C", and updates live.
While the condition is unsatisfied (or its value is bad), "Execute" is
disabled.

The Server checks the same condition on every command, including one that
arrives over retransmission or from an OPC UA client, and refuses the command
while the condition is unsatisfied. If the condition becomes unsatisfied
while the dialog is open, the client reports that the command failed.

> **Caution.** The condition is no substitute for an interlock in the device
> itself.

### Before a control command {#control-checklist}

1. Check the object and its path on the first line of the "Control" dialog
   (the window title just says "Control" and does not name the object).
2. Make sure the "Current value:" line has no brackets holding С, Н, К or У
   before the value (for example `[С]` or `[СУ]`) and no "?" after it (see [Reading values and colours](#quality-legend)).
3. Make sure the status bar reads "Connected".
4. In the [command review](#control-confirmation), check "Object:",
   "Present:" and "Command:" once more before pressing "Send command".
5. If the command ended in an error, check the object's present state before
   retrying (see [Command result](#control-result)).

### Command confirmation {#control-confirmation}

The *Control Confirmation* setting (*Settings → Settings... → Control*) is on by
default and is on again at every sign-in. While it is on, before a command goes to the equipment the client
shows a confirmation box: the object with its path, "Present:" and
"Command:" — the present and the commanded values —, the operator, the time,
the command's stage and the warning "This control command is sent to physical
equipment and cannot be undone remotely.".

The present value in the confirmation box carries the same quality marks
as in the "Control" dialog: flag letters in square brackets before the value
and "?" after a bad value. Check them before confirming.

The box's default button is "Cancel": pressing *Enter* **cancels** the
command. To send it, choose "Send command". Only an administrator can turn
confirmation off.

> **Caution.** With *Control Confirmation* off, the command goes to the
> equipment as soon as "Execute" is pressed (not on *Enter*), with no prompt at all, and in
> two-stage control the execute stage follows the select stage automatically,
> with no pause for the operator. Do not turn this setting off at an operator
> workstation.

### Two-stage control {#two-stage}

When an object has [two-stage control]({{ '/en/dev/data-items/' | relative_url }})
enabled, the command reaches the device in two stages, as defined by
IEC 60870-5 (SELECT/EXECUTE):

1. **Select.** On "Execute" the client sends a select command at once, without
   a prompt. The device reserves its output for the requested value but
   switches nothing yet.
2. **Operator confirmation.** The [command review](#control-confirmation)
   is shown only after the select succeeds, which is why its "Stage:" row reads
   "Stage 2 of 2: the device has accepted the selection and is waiting for the
   command." Its other rows and the warning that the action cannot be undone
   remotely are as in one-stage control.

   Not every device can select. For IEC 60870-5 only a single command
   (<code>C_SC_NA_1</code>) is selected; for other IEC 60870-5 commands, such
   as set-point commands, for IEC 61850 objects with direct control or with
   none (`status-only`), for **every** MODBUS object and for OPC objects a
   2.6 Server refuses the select and sends nothing to the device (a 2.5.7
   Server behaves differently, see below). Instead of the command
   review the Client then shows an error box: "Two-stage control is not
   available for this object: its device cannot select a command. Nothing was
   sent to the device. Ask the engineer who configures the project to turn off
   two-stage control for this object." The control window stays open, and nothing is left selected.
   Such an object is controlled in one stage: the engineer who configures the
   project (with the Configure right) sets its
   [two-stage control]({{ '/en/dev/data-items/' | relative_url }}) to No.
   The Client sets No by itself on new MODBUS, OPC and IEC 60870-5
   set-point objects; Clients from 2.6.4 on take an object with an `INT16:` or
   `FLOAT:` type in its control channel, or a TIT object with no type given,
   for a set-point.
   If the device itself refuses the select, the error box starts with
   "Preparation for control failed" and ends with "The command was not
   executed."

3. **Execute.** "Send command" sends the execute command, and the device
   switches the circuit it already reserved.

"Cancel", or closing the command review, sends
no execute command and releases the selection on the device (for IEC 60870-5
by deactivating the command, for IEC 61850 with the Cancel service). The
selection is also released when the control window is closed (with *Esc* or
the window's close button) while the select stage is still running: if the
device accepts the select after all, the Client sends the release at once. If
the device refuses the release, no error box is shown — the operator has already
moved on — but the Client adds a message of its own to the current events
panel: "Release of selection: &lt;object&gt; - &lt;reason&gt;. The device may stay
selected until its own selection timeout expires." The selection stays armed
until that timeout. The message is always shown, whatever the setting for
reporting successful control. When the select was refused (see step 2),
there is nothing to release, and no message is given.

**With a 2.5.7 Server** the Client performs two-stage control the way the
2.5.7 Client did.

* For MODBUS and OPC objects and IEC 60870-5 commands other than a single
  command, a 2.5.7 Server confirms the select without sending anything to
  the device: there is no error box from step 2, the command review
  appears although the device selected nothing, and the select stage is a
  formality. The review's "Stage:" row then reads "Stage 2 of 2: the command
  goes to the device as soon as you send it." The engineer sets
  [two-stage control]({{ '/en/dev/data-items/' | relative_url }}) to No on
  such objects.
* Control of IEC 61850 objects through a 2.5.7 Server is not carried out:
  the Server answers it with an error (or the device refuses the select),
  and no command reaches the device.
* On "Cancel", when the command review is closed, and when the control
  window is closed, the
  Client does **not** release the selection — a 2.5.7 Server cannot. On a
  device that really selects, the selection stays armed until the device's
  selection timeout expires, and until then the device refuses a new select
  from any workstation.

The Client says so in the current events panel: "Release of selection:
&lt;object&gt; - A Server before 2.6 cannot release a selection. The device stays
selected until its own selection timeout expires." (in the Russian
interface: «Отмена выбора: &lt;объект&gt; - Сервер версии до 2.6 не может
отменить выбор. Устройство остаётся в состоянии выбора до истечения
собственного тайм-аута выбора.») The message is a Client error: it is
critical, sounds when the alarm tone is on, and stays in the panel until it
is acknowledged. The message is also given when the control window was
closed while the Client was still waiting for the answer to the select
("Preparing to control...") and the device then accepted the select; if the
select was refused, there is no message. For the objects in the first
point, where nothing is selected on the device, Clients from 2.6.4 on give no such
message (Client 2.6.3 did — acknowledge it there; it has no effect).

One-stage control is a single value write and uses neither stage; the
command review ("Stage:" — "One stage: …") is shown before that write.

### Command result {#control-result}

While the command runs, the dialog's status line shows "Preparing to control..."
or "Controlling...".

* **Success.** The dialog closes. The
  [Event journal]({{ '/en/client/events/' | relative_url }}) gets the Server's
  "Control - Done" event («Управление - Выполнено»). When the *Control Success
  Message* setting is on (it is by default), the event panel also shows a
  Client message naming the signal and the value sent, ending "Operation
  completed successfully".
* **Failure.** A message box titled "Control" (or "Manual Input") shows the
  reason, for example "Not enough rights to perform the operation". The
  control dialog stays open so the command can be retried. The event journal
  records a "Control - Failed (…)" event with the error code in brackets, for
  example "Control - Failed (Bad_Timeout)" («Управление - Ошибка
  (Bad_Timeout)»). When the Server refuses the select of
  [two-stage control](#two-stage), the event journal shows a "Preparing to
  control" event («Подготовка к управлению») followed by "Preparing to
  control - Failed (Bad_NotSupported)".

> **Caution.** A failure does not always mean the command was not carried out.
> On a timeout (`Bad_Timeout`) or a connection lost mid-command the device may
> have received and executed the command while the answer never reached the
> Server. Before retrying, check the object's present state — in the
> "Control" dialog, the Inspector, the [object panel](#object-tree) or a
> table: make sure the brackets before the value hold none of С, Н, К or У, the value
> is good, and it has not already become the commanded one. A schematic is
> not enough for this check: it does not show these flags.

The same setting turns on messages for other successful operations —
configuration edits, object creation, password changes, unblocking. A failure
is always reported, whatever the setting.

Success messages are client information messages ("Local Event"): they stay
unacknowledged in the event panel until the operator acknowledges them, but
the severity tiles do not show them and they
sound neither the tone nor the spoken announcement. Acknowledge them like any
other event — otherwise they hold the event panel open.

### Manual input {#manual-input}

*Manual Input...* (in a data item's context menu and the **Item** menu) opens
the "Manual Input" dialog: "Current value:", "New value:" and a "Lock:"
checkbox labelled "Ignore values from the device". A line under the object's
name reminds the operator: "The value is entered into the system by hand; no
command is sent to the equipment." The "Write" button writes the value. No confirmation box is shown
for manual input, whatever the *Control Confirmation* setting. As for control,
it needs the Control privilege: without it neither *Manual Input...* nor
*Unlock* appears in the menu.

On a successful write the dialog closes. When the *Control Success Message*
setting is on (it is by default), the event panel shows a client message:
"Manual Input", the signal's name, the value written and "Operation completed
successfully". A failure is always reported in a message box titled "Manual
Input", whatever the setting.

A manually entered value carries the [Р] (manual) quality flag.

* **Without blocking**, the entered value holds until telemetry next arrives
  from the device, which overwrites it.
* **With blocking** ("Lock:" ticked), the Server ignores telemetry from the
  device and the manual value stays. The object carries the [Б] (blocked) flag.

When the dialog opens, "Lock:" shows whether the object is blocked now.
Clearing the box during manual input does **not** remove the blocking: to
remove it, choose *Unlock* in the object's context menu (available only for a
blocked object). After that, device telemetry is authoritative again, and the
journal records a "Lock removed" event («Блокировка снята»).

### Limits {#limits}

Setting limits («Уставки»):

![]({{ '/img/limits-en.png' | relative_url }})

The minimum/maximum range of the warning limits must not extend beyond the
minimum/maximum range of the alarm limits.

A limit can be typed with a comma or a point ("10,8" or "10.8"). An empty
field clears the limit. If a field is not a number, the client says «Уставка
задана не числом.» (a limit is not a number), writes nothing and keeps the
window open. Before Client 2.6.12 such a limit was silently written as 0.

## Object panel {#object-tree}

The object panel is used to browse the object hierarchy, open related
views, and execute object operations. It is available from
`More -> Items`.

The tree starts at the top-level objects and groups: no separate root row
is drawn, because the panel's own title already names what it contains.

The panel shows objects grouped by hierarchy. Values and quality flags
appear to the right of object names, with a quality badge to the left of the
object's name. For what the colours, badges and letters mean see
[Reading values and colours](#quality-legend).

Groups show the communication state of the device assigned to that
group. The device is assigned in the group's parameters, in administration
mode:

![]({{ '/img/devices-en.png' | relative_url }})

The toggle at the left side of each object or group controls whether the
object is included in the current view. Clicking a group's toggle includes
every object under it; a group's toggle is ticked when the current view holds
all of its objects.

Double-clicking an object opens its graph, a group opens a table for all
objects in that group, and a device opens
[Device watch]({{ '/en/client/device-watch/' | relative_url }}). But if the
current view is of the same kind — a table is open and you double-click a
group, or a graph is open and you double-click an object — no new window
opens: the objects go into the current view.

* **Without *Ctrl*, a group replaces the table's contents**: the table you
  assembled is cleared and holds only the group's objects.
* On a graph, the object goes into the first empty pane, or into the selected
  pane if none is empty.
* With *Ctrl* held, objects are added to the current view without removing
  anything, including a view of another kind (for example, an object into an
  open table).

Right-clicking opens a context menu with the operations that apply to the
selected object or group of objects.

In administration mode, objects can be dragged between groups with the left
mouse button held down.

## Reading values and colours {#quality-legend}

The same marks are used in the object tree, tables, the Inspector and the
event journal.

<dl>

<dt>Grey value text</dt>
<dd>In the object tree: the value is bad. Normal text colour means the value is good.</dd>

<dt>A "?" after the value</dt>
<dd>The value is bad, for example <code>41 °C?</code>. It does not mark a lost
connection or a stale value — for those, see the letters in square
brackets.</dd>

<dt>Letters in square brackets before the value</dt>
<dd>Quality flags, shown with their Russian letters, all inside one pair of
brackets: for example <code>[СУ]</code> is no connection and stale,
<code>[РБ]</code> manual input and blocked. The letters: Н connection failure,
К configuration error, С no connection (only one of these three is shown, in
that order: a connection failure hides a lost connection); Р manual input,
2 backup channel (from Server 2.6; only one of these two is shown: a manually
entered value does not show the backup-channel flag); then Б blocked,
У stale, В limit violation. The full list is in
<a href="{{ '/en/architecture/' | relative_url }}#quality-flags">Quality flags</a>.</dd>

<dt>The "Quality" column in a table</dt>
<dd>The value's quality in words (the Russian client shows the Russian
labels):
<ul>
<li>an empty cell — the value is good: the column is filled in only when
something is wrong with the value;</li>
<li>"Uncertain" («Неопределённо», amber) — the value is stale, the
<code>[У]</code> flag; the row's cell text is amber too;</li>
<li>"Bad" («Недостоверно», red) — the bad flag, or no connection
<code>[С]</code>, a connection failure <code>[Н]</code> or a configuration
error <code>[К]</code>; the row's cell text is red too;</li>
<li>"No data" («Нет данных») — no value has arrived yet.</li>
</ul>
Unlike the "?", this column does take a lost connection and staleness into
account. The "Control" dialog and the command review show them as the
letters С, Н, К, У in the brackets before the value, and the Inspector in the
same words as this column (see
<a href="#control-checklist">Before a control command</a>).</dd>

<dt>The dot beside a value in the object tree</dt>
<dd>A dot is drawn only beside a value that is not good: amber — the value is
stale (uncertain), red — bad. A good value has no dot. An unacknowledged event
on the object is marked not by the dot but by the value cell's blinking
background. No dot is drawn until a value has arrived, and groups have none —
a group shows its device's connection state instead.</dd>

<dt>The quality label in the Inspector</dt>
<dd>"Good" (in the ordinary text colour) or "Bad" (red) beside the current value. "Bad" is shown for a value
carrying the bad flag, and also with a lost device connection ([С]), a
connection failure ([Н]), a configuration error ([К]) or a stale value
([У]).</dd>

<dt>Row colour in the journal and the event panel</dt>
<dd>The event's severity: red is "Critical" (800 and above), yellow "Warning"
(600–799), and other rows are in the ordinary colour. Only an alarm that is
waiting to be acknowledged and still active is filled; once acknowledged, and
in archive records, the row has no fill and its text carries the severity
colour. An unacknowledged event is marked with "●" in the first column, and
the "State" column names its state in words. See <a href="{{ '/en/client/events/' | relative_url }}#severity">Severity</a>.</dd>

</dl>

Yellow means different things in different places: a blinking background on
the value cell in the object tree is an unacknowledged event on the object, a
row fill in the journal is the "Warning" severity, and amber value text or
quality badge is the "Uncertain" quality.

## Equipment panel

The equipment panel is available from `More -> Hardware`.

### Device states

The panel shows the device hierarchy, starting at the top-level items (no
separate root row is drawn). To the left of each device is a link-state mark that
differs in shape as well as colour: a filled disc for "Online", a half-filled
disc for "Disabled", and a ring with "?" inside for "Offline". Hover over the
device's name to see the state in a tooltip. While a device's state is unknown,
it has no mark:

![]({{ '/img/hardware-tree-en.png' | relative_url }})

To see service information about a device's communication channel, select the
device, right-click it and choose *Metrics* («Метрики»); see
[Device metrics]({{ '/en/client/device-metrics/' | relative_url }}):

![]({{ '/img/device-metrics-en.png' | relative_url }})

### Watch

To watch the live data-exchange traffic with a device, select the device,
right-click it and choose *Watch* («Наблюдение») from the pop-up menu. See
[Device watch]({{ '/en/client/device-watch/' | relative_url }}).

### IEC 61850 devices {#iec-61850}

The equipment panel also shows the data model of IEC 61850 devices. When
communication with an IEC 61850 device is established, its data
model appears as a `Model` subtree under the device node:

![]({{ '/img/iec-61850-model.png' | relative_url }})

See
[Protocols]({{ '/en/protocols/' | relative_url }}#iec-61850) and
[Development]({{ '/en/development/' | relative_url }}) for the
engineering details behind this view.

## Event panel {#events-panel}

The live event panel ("Current Events") shows the Server's current
unacknowledged events and the client's own messages. Events below the
[severity threshold]({{ '/en/client/alarms/' | relative_url }}#threshold) are
not shown in it.
A list above the events chooses which to show. *All events* (the default)
shows every object's events. *This view's events* keeps only the events of the
objects the active workspace window shows — the rows of an open table, say, or
the lines of a graph — and follows the active tab as it changes. While this
view's events are shown the panel's title reads «События: это окно» (Events:
this view). The
status strip's alarm counts cover every event whichever toggle is chosen. If
the active window shows no objects (a schematic display, in this version), the
list is empty. The choice is saved with the page. It arrived in Client 2.6.12.

Double-clicking an event opens it in the
[Inspector]({{ '/en/client/workbench/' | relative_url }}#inspector) and does
not acknowledge it. Operators acknowledge with *Acknowledge* in the context
menu, or the Inspector's *Acknowledge* button. Several events can be acknowledged together by selecting
them with `Shift` (a range) or `Ctrl` (single rows). There is no keyboard
shortcut for acknowledgement.

*Acknowledge All* in the context menu acknowledges only the events the panel
shows: events hidden by the severity threshold, the area or the object list
stay unacknowledged. A collapsed group of repeated alarms is acknowledged
whole. When nothing shown is waiting, the command is unavailable.

With *Show Events on Arrival* on, the panel opens by itself when a new
unacknowledged event arrives, and *Hide Events on Acknowledge* closes it again
once the last one is acknowledged. Both are on the *Settings → Settings... →
Events & alarms* screen; they, the alarm tone and the severity threshold are
covered on the
[alarm annunciation page]({{ '/en/client/alarms/' | relative_url }}).

The event-row context menu exposes commands for the event itself and, if
the event is linked to an object or device, the corresponding object or
device commands as well.

## Files panel

The files panel provides access to Modus and Vidicon schematic files stored on
the Server:

![]({{ '/img/files-en.png' | relative_url }})

Files can be organized into folders. The context menu supports creating
folders, uploading files, deleting entries, and renaming files or
folders through the `Properties` command.

More, including the copies kept on the workstation, is in
[Files]({{ '/en/client/files/' | relative_url }}).

## Main views

The main operator-facing views:

* [Graph]({{ '/en/client/graph/' | relative_url }})
* [Table]({{ '/en/client/table/' | relative_url }})
* [Summary]({{ '/en/client/summary/' | relative_url }})
* [Data]({{ '/en/client/data/' | relative_url }})
* [Event journal]({{ '/en/client/events/' | relative_url }})
* [Display]({{ '/en/client/display/' | relative_url }})
* [User table]({{ '/en/client/sheet/' | relative_url }})
* [Device watch]({{ '/en/client/device-watch/' | relative_url }})
* [Device metrics]({{ '/en/client/device-metrics/' | relative_url }})
* [Debugger]({{ '/en/client/debugger/' | relative_url }})
* [Portfolio]({{ '/en/client/portfolio/' | relative_url }})
* [Export]({{ '/en/client/export/' | relative_url }})
* [Printing]({{ '/en/client/print/' | relative_url }})
* [Reports and analysis]({{ '/en/client/reports/' | relative_url }})

## Favorites {#favorites}

A window is added with *Window → Add to Favourites* or from its title's
context menu. A saved window opens from the *Favourites* panel, and graphs and
tables also from the bottom of the *Graph* and *Table* menus.

In the Add to Favourites window the «Имя» (Name) field holds the window's
title, which you can change. Type the folder the window goes into in the
«Группа» (Folder) field, or pick it in the list below it: the list shows the
existing folders, and the one you pick fills the field.
With «Группа» empty the window is added without a folder; a new folder name
creates the folder.

![The Add to Favourites window]({{ '/img/add-favourites-en.png' | relative_url }})

*The Add to Favourites window.*

![]({{ '/img/favorites-en.png' | relative_url }})

## Device watch {#device-watch}

See [Device watch]({{ '/en/client/device-watch/' | relative_url }}).

