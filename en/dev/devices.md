---
title: Equipment
nav_order: 2
parent: Development
permalink: /en/dev/devices/
---

# Equipment configuration
{:.no_toc}

* TOC
{:toc}

The equipment window can be opened from the main menu with
`More -> Hardware`.

![]({{ '/img/hardware-tree-en.png' | relative_url }})

## Create devices

Directions are created from the context menu of the Equipment window:
right-click an empty part of the window, with nothing selected, and choose
`Create`:

* `IEC 60870-104 Link` — an IEC 60870-5-104 direction (Russian UI:
  «Канал IEC 60870-104»);
* `IEC 60870-101 Link` — an IEC 60870-5-101 direction;
* `Modbus direction`;
* `IEC 61850 device`.

![]({{ '/img/devices-create-en.png' | relative_url }})

An IEC 60870-5 device is added from the direction's context menu with
`Create -> IEC 60870 device`, a Modbus device with
`Create -> Modbus device`.

A new IEC 60870-5 direction is named "IEC 60870-104 Link" or "IEC 60870-101
Link"; rename it in its properties. A -104 direction is created as a TCP
client to `localhost`, port 2404, a -101 direction on serial port COM1.
Set its Transport to match your site.

![Transport window]({{ '/img/transport-en.png' | relative_url }})

*The Transport window: a TCP client direction with the device's Host and Port.*

A device or direction works only while its Disabled property is No. The
model default for that property is Yes, so check it after creating. The
`Enable` and `Disable` context-menu commands switch it as well.

## Device properties

To edit an element's parameters, open the element context menu and
choose `Properties`. Changed values are written only by Apply (see
[Properties]({{ '/en/dev/properties/' | relative_url }})); in the steps below,
"set in its properties" always means: change the fields and click Apply.

### Alarm on communication loss {#communication-alarm}

Devices and directions of every protocol have the property *Alarm on
communication loss* (Russian UI: «Тревога при потере связи»). Default: No, so a
loss shows in the state of the device but raises no alarm.

With Yes, a loss starts an alarm of critical severity, "Alarm: No communication
with the device", and the return of communication ends it, "Communication with
the device is normal". The alarm stays in the event panel until it has both
ended and been acknowledged.

* If communication is not established within 60 seconds of the Server starting
  or the device being enabled, the alarm is raised as well.
* A loss shorter than one second is not an alarm.
* A MODBUS device is polled only if objects are bound to its channels. Do not
  turn the alarm on for a device nobody polls: there is no communication with
  it, and the alarm would stand all the time.
* When a direction fails, all its devices lose communication, and each of them
  with the alarm on raises its own.
* Disabling or deleting the device ends its alarm ("Alarm monitoring stopped").

### Fields with a list of values {#enum-lists}

A direction's Protocol and Mode, a TIT object's Conversion and a simulation
signal's Type are chosen from a list of values. The Client builds the list
from the type description the Server sends, so the choices are the same on
every workstation; each field's default is given on this page. An
IEC 60870-5 direction's protocol is set by the command that creates it
(`IEC 60870-104 Link` or `IEC 60870-101 Link`).

{: .note }
> If such a list offers no choices at all and the field cannot be changed
> from the Client, the Server processes are not sending the choices in the
> type description. The Client is not the cause: upgrade the Server
> processes.

### Address map {#address-map}

An IEC 60870-5 or MODBUS device has, besides the tabs carrying its own
parameters, an **Address map** tab: a read-only list of addresses with the
columns Signal, Type (`TS` or `TI`), Address and NodeId. It holds the device's
[retransmission](#retransmission) rules and, since Client 2.6.8, the data items
the device polls, with the address taken from the item's Channel field (see
[Data items]({{ '/en/dev/data-items/' | relative_url }})). When a device has
both, a Direction column says Polled or Retransmitted. When two signals of
the same direction share an address, a Status column appears and each of them
reads "⚠ Duplicate address" («Повтор адреса») — change one of the
addresses. The tab appears only
when the list is not empty; IEC 61850 devices have none. The
[frame decode]({{ '/en/client/device-watch/' | relative_url }}) in the device
watch window uses the same map. In Clients 2.6.0–2.6.4 the map held the
retransmission rules only, so a polled device had no tab and its frames'
addresses were not decoded.

![Address map tab]({{ '/img/config-address-map-en.png' | relative_url }})

*The Address map tab in a device's Properties window.*

### Checking the setup {#commissioning}

After creating a direction and a device, make sure data is flowing:

1. Disabled is No on both the direction and the device.
2. The indicator left of the device in the Equipment window shows the
   channel as enabled, not "device not responding". The `Metrics` context
   command shows the channel's service data.
3. The [Watch]({{ '/en/client/device-watch/' | relative_url }}) window shows
   the exchange. For IEC 60870-5, once connected, a general interrogation
   runs: <code>C_IC_NA_1</code> with its activation confirmation, the data, and the
   activation termination.
4. The values of objects bound to the device arrive without the quality
   flags `С` (no communication), `Н` (connection error) and `К`
   (configuration error), which the Client shows in Russian letters — see
   [Quality flags]({{ '/en/architecture/' | relative_url }}#quality-flags).
5. For a controllable object, send a test command and check in Watch that the
   device confirmed it.
   If an IEC 60870-5 device rejects the command — it answers with a cause
   of transmission 44–47 (`UNKNOWN_TYPE`, `UNKNOWN_COT`, `UNKNOWN_DEVICE`,
   `UNKNOWN_ADDRESS` — unknown type, cause, common ASDU address or object
   address) — the Client reports an error naming the cause, for example
   "Wrong IEC 60870-5 information object address". Most often this means the object address in the Client
   does not match the one in the device. Watch shows the device's reply with
   its cause of transmission. If the device answers with a negative
   confirmation under any other cause (for example, it refuses the command
   because of its own interlock), the Client reports "IEC 60870-5 protocol
   error" («Ошибка протокола МЭК-60870»); Watch shows that reply too. The
   Client reports an IEC 61850 device's refusal to carry out a command as
   "IEC 61850 protocol error" («Ошибка протокола МЭК-61850»). For IEC 61850
   devices also check that values
   arrive through every report control block you created, and that a
   select-before-operate (SBO) device's objects have not had two-stage
   control turned off (see [IEC 61850]({{ '/en/protocols/' | relative_url }}#iec-61850)).

## MODBUS devices {#mbDevice}

Supported MODBUS function codes are described in
[Protocols]({{ '/en/protocols/' | relative_url }}#modbus).

MODBUS objects cannot be controlled in two stages: the Server refuses the
select. Set [Two-stage control]({{ '/en/dev/data-items/' | relative_url }}#two-stage-control)
to No on them. The Client sets No on new MODBUS objects by itself; check it on objects created with a 2.5.7 or 2.6.0 Client.

### MODBUS direction parameters

<dl>

<dt>Protocol</dt>
<dd>RTU, ASCII or TCP. Default: RTU. RTU and ASCII are for
serial lines: RTU sends binary frames, ASCII sends text (a frame starts with
«:» and ends with a line break). Choose the variant from the device's
documentation: a device answers only the variant it is configured for.</dd>

<dt>Mode</dt>
<dd>Polling — the SCADA polls the devices (default); retransmission — the SCADA
answers another system's requests.</dd>

<dt>Transport</dt>
<dd>The communication channel: a serial port or a TCP/UDP network, set in the
Transport window opened by the button in the field. A new MODBUS direction
is created without a transport, so always set one: for polling over a network
(Protocol = TCP), Type = "TCP client", Host = the device's IP address, Port =
502 (or the device's port); for a serial line (RTU or ASCII), Type = "Serial
port", Port = the computer's port (for example COM1 or <code>/dev/ttyS0</code>),
and Baud Rate, Bit Count, Parity, Stop Bits and Flow Control as set in the
device. For retransmission see
<a href="#modbus-retransmission">Retransmission over MODBUS</a>.</dd>

<dt>Request delay, ms</dt>
<dd>An artificial delay between the response and the next request. This
is useful for serial devices that switch slowly between transmit and
receive modes. Default: 0.</dd>

<dt>Computer</dt>
<dd>The name of the computer whose process serves the direction and its
devices — for example, the site gateway computer; letter case does not
matter. Empty (the default) — the computer chosen when the Server was set
up; Telecontrol tells you which value to give the site gateway's
directions. When the property changes, the old computer closes the link and
the new one opens it, with no process restart. See
<a href="{{ '/en/server/' | relative_url }}#gateway">Site gateway</a>.</dd>

<dt>Event archive</dt>
<dd>The archive that stores the direction's events, such as loss and restoration
of communication. Exchanged frames are not archived; the
<a href="{{ '/en/client/device-watch/' | relative_url }}">Device watch</a>
window shows them.</dd>

<dt>Disabled</dt>
<dd>Yes — the direction does not run.</dd>

</dl>

### MODBUS device parameters

<dl>

<dt>Address</dt>
<dd>The device (slave) address in MODBUS requests: 1 to 247. Default: 1.</dd>

<dt>Max addresses per read request</dt>
<dd>How many registers or bits in a row one request reads. The larger the
value, the fewer requests a polling cycle takes; but not every device gives as
many as the protocol allows (125 registers, 2000 bits). At least 1. Default: 32.</dd>

<dt>Max unused addresses in a row per read request</dt>
<dd>Unused addresses between the needed ones can be read along with them, to
save a separate request. Enter 0 for a device that does not answer a request
with addresses it does not have. Default: 4.</dd>

<dt>Suspend duration, ms</dt>
<dd>If several devices are polled cyclically and one device stops
responding, polling of that device can be suspended for a while so the
other devices can still be queried on time. Default: 30000.</dd>

<dt>Probe period, ms</dt>
<dd>How often a suspended device is sent a short request for one address, to
notice sooner that it is back. The request is not repeated, its answer is not
waited for long, and it is sent when it does not hold up the other devices of
the line, so on a busy line the probes may come less often. Once the device
answers, the suspension ends. MODBUS TCP only. 0 (the
default) sends no such requests.</dd>

<dt>Transmission retry attempts</dt>
<dd>The maximum number of repeated requests when the device does not
respond; after that, communication loss is reported. Default: 3.</dd>

<dt>Response timeout, ms</dt>
<dd>The maximum wait for a device response, in milliseconds, before the
request is retried. Default: 1000.</dd>

<dt>Poll period, ms</dt>
<dd>How often all tags of the device are read, from the start of one poll to the
start of the next. 0 (the default) polls again and again without a pause. If a
poll takes longer than the period, the next one starts at once, and the missed
ones are not made up for; the device's diagnostics count such polls as "Polls
over period". Commands do not wait for the period.</dd>

<dt>Allowed polling delay, ms</dt>
<dd>How long, over the poll period, the device may go without a complete poll. If the Server takes
longer, an event about the delay is logged and the device's tags are marked
stale. Once polling is restored, a second event gives the start and the duration
of the delay. The time when the device does not answer or is suspended does not
count. If a complete poll of the line takes longer by itself, raise the value:
otherwise its tags stay stale, and an output condition that uses them refuses
commands.
0 turns the check off. Default: 10000.</dd>

<dt>Event archive</dt>
<dd>The archive that stores the device's events, such as loss and restoration
of communication. Exchanged frames are not archived; the
<a href="{{ '/en/client/device-watch/' | relative_url }}">Device watch</a>
window shows them.</dd>

<dt>Disabled</dt>
<dd>Yes — the device is not polled.</dd>

</dl>

## MODBUS register addressing {#modbus-registers}

Each MODBUS register is 16 bits wide and is treated as a single word.
Each word contains two bytes, `Hi` and `Lo`, stored in direct order:
`[Hi][Lo]`.

Two MODBUS registers form a 32-bit double word made of a high word (`Hi`)
and a low word (`Lo`). The MODBUS standard does not fix the order in which a
device sends them; most devices send the high word first: `[Hi][Lo]`.

{: .warning }
> In this version the Server treats the **first** of the two registers as the
> **low** word by default, that is, it expects `[Lo][Hi]`. For a device that
> sends the high word first (`[Hi][Lo]`), add `;swapwords` to every FLOAT,
> INT32 and UINT32 address, for example `FLOAT:30001;swapwords`. Before
> commissioning, compare the value read against a known value on the device.
>
> The address options (`;swapbytes`, `;swapwords`, `;reversewords`) may be
> written in any letter case. The Server does not accept an address with an
> unknown option — a misspelt `;swapword`, for example: the object gets no
> values from the device, and the device log records the warning
> `Wrong variable path`.

Four MODBUS registers form a 64-bit DOUBLE value. By default the Server
treats the first register as the **least** significant word here too. For a
device that sends the most significant word first — the usual order — add
`;reversewords`, for example `DOUBLE:40001;reversewords`. Every other order is
reached by combining the parameters:

| The device sends the words | Address parameters |
|:---|:---|
| most significant first | `;reversewords` |
| least significant first | none |
| most significant first, bytes swapped within each register | `;reversewords;swapbytes` |
| least significant first, bytes swapped within each register | `;swapbytes` |
| in pairs, the pairs swapped (2-1-4-3) | `;swapwords` |

Examples:

* single word: `0x10DE` — `0x10` is the high byte, `0xDE` the low byte
* double word: `0x10DE34A8` — `0x10DE` is the high word, `0x34A8` the low
  word. A `[Hi][Lo]` device sends register `0x10DE` first, then `0x34A8`; for
  the Server to read `0x10DE34A8` from them, the channel address needs
  `;swapwords`.

The protocol uses four logical register groups:

| Register number (dec) | Register address (hex) | Register type | Command | Access |
|:---:|:---:|:---|:---:|:---:|
| `1-10000` | `0x0000-0x270F` | Coils | `0x01 / 0x05` | Read/write |
| `10001-20000` | `0x0000-0x270F` | Discrete Inputs | `0x02` | Read |
| `30001-40000` | `0x0000-0x270F` | Input Registers | `0x04` | Read |
| `40001-50000` | `0x0000-0x270F` | Holding Registers | `0x03 / 0x10` | Read/write |

The Command column gives the functions the Server sends: for reading and,
after the slash, for writing. Holding registers are always written with
`0x10`, even a single register; a coil with `0x05`. The Server does not
send `0x06` or `0x0F` when polling, so a device that accepts only those
cannot be controlled from the SCADA.

Control (writing) works on coils and holding registers. Discrete inputs and
input registers are read-only: a command to such an address fails.

A value is written in the same format and byte and word order it is read
in from that address, `;swapbytes`, `;swapwords` and `;reversewords`
included, so a value
written to a channel address reads back unchanged. In detail:

* integer types round the value to the nearest integer;
* a value that does not fit the channel's type (for example −1 or 70000 for
  UINT16, 300 for UINT8) is not sent to the device: the command fails;
* a write to register bits (`BOOL:40003:5`, `UINT16:40001:9+7`) changes only
  the selected bits: the Server first reads the register with `0x03`, then
  writes it with `0x10`, keeping the other bits as read. If the device itself
  changes the register between the read and the write, that change is
  overwritten. For BOOL, 1 sets all the selected bits and 0 clears them.

The decimal register number is not the same as the hexadecimal address
carried in MODBUS frames. The difference between them is the group
offset.

Depending on the register type, MODBUS values can be interpreted as:

* `BOOL`
* `INT8` / `UINT8` (without a bit range, the low byte of the register is read)
* `INT16` / `UINT16`
* `INT32` / `UINT32`
* `FLOAT`
* `DOUBLE`

### Full MODBUS channel-address format

The full format contains one required field and several optional ones:

```text
[type_data:]NUMBER[:bit[+bitcount]][;swapbytes][;swapwords][;reversewords]
```

Fields:

* `type_data` is one of `BOOL`, `INT8`, `UINT8`, `INT16`, `UINT16`,
  `INT32`, `UINT32`, `FLOAT`, `DOUBLE`. Without it, a register is read as
  `UINT16` (an **unsigned** 16-bit integer) and a coil or discrete input as
  `BOOL`. The number of registers read follows from the data type and is not
  set separately
* `NUMBER` is the decimal register number
* `bit` is the first bit to mask, numbered from 1 (the least significant bit)
  to 16. Bits can be selected only in registers, and only for `BOOL`, `INT8`,
  `UINT8`, `INT16` and `UINT16`. The Server does not accept a coil or
  discrete-input address with a bit (`BOOL:5:3`, for example): the object gets
  no values from the device, and the device log records the warning
  `Wrong variable path`
* `bitcount` is the number of **additional** bits after `bit`, so
  `bitcount + 1` bits are read in all: `INT16:40123:3+2` masks bits 3, 4
  and 5
* `;swapbytes` swaps the `Hi` and `Lo` bytes in every 16-bit register
* `;swapwords` swaps the two 16-bit registers of a FLOAT, INT32 or UINT32
  value; it is needed for devices that send the high word first (see the
  warning under [MODBUS register addressing](#modbus-registers)). For DOUBLE
  it swaps the words in pairs
* `;reversewords` reverses the order of all the value's registers, so the
  first register is the most significant word. For FLOAT, INT32 and UINT32 it
  is the same as `;swapwords`; for DOUBLE it is the way to read the most
  significant word first

Coils and discrete inputs (numbers 1–10000 and 10001–20000) accept only
`BOOL`; the Server rejects an address such as `INT16:123`.

Examples:

* `FLOAT:30001;swapwords` — two input registers `0x0000` and `0x0001`,
  function `0x04`, as an IEEE 754 single-precision float; register `0x0000`
  is the high word (the `[Hi][Lo]` order most devices use)
* `FLOAT:30001` — the same, with register `0x0000` as the low word
  (`[Lo][Hi]`)
* `INT16:41105;swapbytes` — holding register `0x0450`, function `0x03`, as a
  signed 16-bit integer with its bytes swapped
* `UINT32:41105;swapwords` — holding registers `0x0450` and `0x0451`,
  function `0x03`, as an unsigned 32-bit integer; register `0x0450` is the
  high word
* `DOUBLE:40001;reversewords` — holding registers `0x0000`–`0x0003`,
  function `0x03`, as an IEEE 754 double-precision float; register `0x0000`
  is the most significant word
* `UINT16:30001:1+7` — the low byte of input register `0x0000`
* `UINT16:30001:9+7` — the high byte of input register `0x0000`
* `BOOL:40003:5` — bit 5 of holding register `0x0002`, read with `0x03`. A
  write changes only this bit: the register is read with `0x03` and written
  with `0x10`
* `1` — coil 0, read with `0x01` and written with `0x05`
* `10001` — discrete input 0, read with `0x02`
* `30001` — the same as `UINT16:30001`, an unsigned 16-bit integer; for a
  signed one write `INT16:30001`
* `40001` — the same as `UINT16:40001`, read with `0x03` and written with
  `0x10`; for a signed one write `INT16:40001`

### Short MODBUS channel-address format

The short format uses the absolute decimal MODBUS register address
instead of the logical register number:

```text
TYPE_REGISTER:TYPE_DATA:ADDR
```

Fields:

* `TYPE_REGISTER` is one of `COIL`, `DISCINPUT`, `INPUTREG`, `HOLDREG`
* `TYPE_DATA` is one of the supported data types
* `ADDR` is the absolute decimal register address, which is the actual
  hexadecimal address plus one

This format is used when the actual hexadecimal register address is
higher than `0x270F`. `;swapbytes`, `;swapwords` and `;reversewords` are
appended to it as to the full format, and the default word order is the same — the first register
is the low word.

Examples:

* `HOLDREG:FLOAT:10001;swapwords` — holding registers `0x2710` and `0x2711`,
  function `0x03`, as a single-precision float; `0x2710` is the high word
* `INPUTREG:FLOAT:10001;swapwords` — input registers `0x2710` and `0x2711`,
  function `0x04`, as a single-precision float; `0x2710` is the high word
* `HOLDREG:INT32:10001;swapwords` — holding registers `0x2710` and `0x2711`,
  function `0x03`, as a signed 32-bit integer; `0x2710` is the high word
* `INPUTREG:UINT32:10001` — input registers `0x2710` and `0x2711`, function
  `0x04`, as an unsigned 32-bit integer; `0x2710` is the low word
* `HOLDREG:DOUBLE:10001` — holding registers `0x2710` to `0x2713`, function
  `0x03`, as a double-precision float; `0x2710` is the least significant word
  (see the DOUBLE warning above)

The two parameter screenshots below show where these MODBUS channel
definitions are entered for discrete and measured objects:

![]({{ '/img/ts-channel-en.png' | relative_url }})

![]({{ '/img/ti-channel-en.png' | relative_url }})

## IEC 60870-5 devices {#iecDevice}

The supported IEC 60870-5 ASDU identifiers are described in the
[Protocols]({{ '/en/protocols/' | relative_url }}#iec-60870) page.

### IEC 60870-5 direction parameters

Defaults are given in brackets.

<dl>

<dt>Protocol</dt>
<dd>IEC 60870-5-104 or IEC 60870-5-101, set by the command that created the
direction (<code>IEC 60870-104 Link</code> or <code>IEC 60870-101 Link</code>).</dd>

<dt>Mode</dt>
<dd>Polling (default), retransmission or listening. In this version the
direction's behaviour is decided mainly by Data collection and Transport: the
SCADA polls the devices when data collection is on and answers another
system's requests when it is off. Listening applies to IEC 60870-5-101 only.</dd>

<dt>Data collection</dt>
<dd>Yes (default) — the SCADA is the controlling station: after connecting it
sends the devices general interrogation and clock synchronisation commands.
No — it sends neither and answers another system's requests; this is how
<a href="#retransmission">retransmission</a> is set up.</dd>

<dt>Transport</dt>
<dd>The communication channel. The button in the field opens the Transport
window: Type ("TCP client", "TCP server", "UDP client", "UDP server",
"Serial port"),
Host and Port for a network, or the serial-port settings.</dd>

![]({{ '/img/iec-60870-5-transport-en.png' | relative_url }})

<dt>Event archive</dt>
<dd>The archive that stores the direction's events, such as loss and
restoration of communication. Network traffic (the exchanged frames) is not
archived: it can be viewed, analysed and saved to a log file only in the
<a href="{{ '/en/client/device-watch/' | relative_url }}">Device watch</a>
window while it is open. See also
<a href="{{ '/en/dev/history/' | relative_url }}">Archiving</a>.</dd>

<dt>Anonymous mode</dt>
<dd>No (default) — on connecting, the SCADA opens a session for every device
configured under the direction and polls each at its own address. Yes — a
configured device is brought into service only when its first frame arrives,
and right after connecting the SCADA sends one general interrogation to the
broadcast common address 0xFFFF. Frames from addresses with no configured
device are dropped with the warning "Unknown device address".</dd>

<dt>Send window (k)</dt>
<dd>Maximum number of unacknowledged transmitted ASDUs (12).</dd>

<dt>Receive window (w)</dt>
<dd>Number of received ASDUs after which an acknowledgement is sent (8).</dd>

<dt>Transmission retry attempts</dt>
<dd>For IEC 60870-5-104: how many times an unacknowledged frame is
retransmitted on t1 expiry before the connection is closed (0).</dd>

<dt>Connection timeout (t0), s</dt>
<dd>Time allowed to establish the connection (30).</dd>

<dt>Send timeout (t1), s</dt>
<dd>Time allowed for the acknowledgement of a sent ASDU (15). When it (and
the retries) run out, the connection is closed and re-established.</dd>

<dt>Receive timeout (t2), s</dt>
<dd>Time before a receive acknowledgement is sent when no further data
arrives (10). <code>t2</code> must be smaller than <code>t1</code>.</dd>

<dt>Idle timeout (t3), s</dt>
<dd>Idle time after which a test frame is sent (20).</dd>

<dt>Acknowledgement timeout, s</dt>
<dd>Time allowed for the confirmation of a control or setpoint command and of
clock synchronisation (5). An unconfirmed control command fails; an
unconfirmed clock synchronisation drops the connection.</dd>

<dt>Operation timeout, s</dt>
<dd>Time within which a general or group interrogation must finish (20). If
it does not, the connection is dropped and re-established. It does not apply
to control commands.</dd>

<dt>Device address size</dt>
<dd>Size of the common ASDU address in bytes (2).</dd>

<dt>Cause of transmission size</dt>
<dd>Size of the cause-of-transmission field in bytes (2).</dd>

<dt>Object address size</dt>
<dd>Size of the information object address in bytes (3).</dd>

<dt>CRC protection</dt>
<dd>Yes — the SCADA expects two extra checksum bytes at the end of every
received IEC 60870-5-104 frame. This is a non-standard extension; turn it on
only when the equipment requires it (No).</dd>

<dt>Computer</dt>
<dd>The name of the computer whose process serves the direction and its
devices — for example, the site gateway computer; letter case does not
matter. Empty (the default) — the computer chosen when the Server was set
up; Telecontrol tells you which value to give the site gateway's
directions. When the property changes, the old computer closes the link and
the new one opens it, with no process restart. See
<a href="{{ '/en/server/' | relative_url }}#gateway">Site gateway</a>.</dd>

<dt>Disabled</dt>
<dd>Yes — the direction does not run.</dd>

</dl>

The default field sizes are those of IEC 60870-5-104 and are not changed
when an IEC 60870-5-101 direction is created. For -101, set them from the
device documentation; typical values:

| Field size, bytes | 104 | 101 |
|:---|:---:|:---:|
| Information-object address | 3 | 2 |
| Device address (common ASDU address) | 2 | 1 |
| Cause of transmission | 2 | 1 |

### IEC 60870-5 device parameters

Defaults are given in brackets.

<dl>

<dt>Address</dt>
<dd>The device's common ASDU address (1).</dd>

<dt>Switch address</dt>
<dd>The link-layer address of the device for IEC 60870-5-101 (1).</dd>

<dt>Event archive</dt>
<dd>The archive that stores the device's events, such as loss and
restoration of communication with it. Network traffic is not archived; the
<a href="{{ '/en/client/device-watch/' | relative_url }}">Device watch</a>
window shows it.</dd>

<dt>UTC time</dt>
<dd>Timestamp format: Yes — UTC, No — local time (No).</dd>

<dt>General interrogation on startup</dt>
<dd>Whether <code>C_IC_NA_1</code> is sent after the connection is established
(Yes). With No, one general interrogation still runs each time the connection is
established: it confirms the earlier values of the objects. But if the device
does not answer it, the connection is kept; with Yes it is dropped.</dd>

<dt>General interrogation period, s</dt>
<dd>How often the general interrogation is repeated (0). 0 means no periodic
interrogation; only the one after the connection is established runs.</dd>

<dt>Group 1 poll period, s … Group 16 poll period, s</dt>
<dd>Per-group interrogation periods (0 — the group is not
interrogated).</dd>

<dt>Clock synchronisation on startup</dt>
<dd>Whether <code>C_CS_NA_1</code> is sent after the connection is established
(No).</dd>

<dt>Clock synchronisation period, s</dt>
<dd>How often clock synchronisation is repeated (0 — no periodic
synchronisation).</dd>

<dt>Disabled</dt>
<dd>Yes — the device is not polled.</dd>

</dl>

Interrogation and clock synchronisation run only while the direction's Data
collection is on.

An extra interrogation or clock synchronisation is requested with the Poll
Device and Synchronize Clock commands, in the Device submenu of the
device's own context menu — in the Equipment window, for example. Data
objects do not offer them.

### IEC 60870-5 channel-address format {#iec-channel-address}

The channel address of an IEC 60870-5 device's object is the information
object address (IOA): a decimal integer with no spaces or sign, for example
`115`.

In the Channel and Backup channel fields (Russian UI: «Канал», «Канал
(резерв)») only this number is entered. The object receives a value when the
information object address in the device's frame is exactly the number in the
field.

In the Control channel field («Канал (управление)») the address may be preceded
by a command type and a colon: `TYPE:address`. The type is written in upper
case; the Server does not accept an address such as `float:5`, and the
command is not executed.

| Type | Command |
|:---|:---|
| `BOOL` | `C_SC_NA_1` — single command |
| `INT16` | `P_ME_NB_1` — parameter of measured value, scaled value (16-bit integer) |
| `FLOAT` | `P_ME_NC_1` — parameter of measured value, short floating point |

Without a type a TS object is controlled with `C_SC_NA_1` and a TIT object with
`P_ME_NC_1`. Only `C_SC_NA_1` runs in two stages, so for `INT16:` and `FLOAT:`
set the object's
[Two-stage control]({{ '/en/dev/data-items/' | relative_url }}#two-stage-control) to No.
See also [IEC 60870-5]({{ '/en/protocols/' | relative_url }}#iec-60870).

The address must fit the direction's Object address size: with 1 byte 0 to
255, with 2 bytes 0 to 65535, with 3 bytes (the default) 0 to 16777215. The
Server does not check a larger address: an object with one in its Channel
field receives no values, and a command carries only the address's low-order
bytes, so it goes to a different information object.

Examples:

* `115` in the Channel field — the object receives the values of information
  object 115;
* `FLOAT:2001` in the Control channel field — the TIT object is controlled with
  `P_ME_NC_1` at address 2001.

### Retransmission to a dispatch centre {#retransmission}

Example: a dispatch centre (DC) receives SCADA data over IEC 60870-5-104,
with the SCADA as the controlled station — the TCP server the DC connects
to.

1. In the Equipment window, right-click an empty part of the window with
   nothing selected and choose `Create -> IEC 60870-104 Link`.
2. In the new direction's properties set:
   * Name — for example "DC";
   * Transport — in the Transport window: Type = TCP Server, Port = 2404 (or
     the port agreed with the DC), Host = `0.0.0.0` to accept connections on
     every network interface, or the IP address of the network card facing
     the DC. With `localhost`, which a new direction gets, only this computer
     can connect;
   * Data collection = No — the SCADA will not send the DC interrogation or
     clock synchronisation commands;
   * Mode — retransmission;
   * k, w, t1–t3 and the field sizes — as agreed with the DC;
   * Disabled = No;

   and click Apply.

   The ASDU types of retransmission are not configurable: in general
   interrogation and spontaneous traffic alike the SCADA sends TS objects as
   `M_SP_TB_1` (30, single-point information with time tag) and TIT objects
   as `M_ME_TF_1` (36, short floating-point value with time tag). Agree these
   types with the DC.
3. Under the direction, `Create -> IEC 60870 device`. Set its Address — the
   common ASDU address the DC uses for the SCADA — and Disabled = No, then
   click Apply.
4. Select the device and open the `Transmission Table`. The table has no
   command to add a rule: a rule is created when you tick a SCADA object in
   the object tree, and removed when you clear the tick. The table shows the
   columns Object (the SCADA object whose value is sent to the DC), Address
   (the information object address in the DC) and Status; type the address
   straight into the Address column. The table is described in
   [Transmission rules]({{ '/en/client/workbench/' | relative_url }}#transmission).

   With a 2.5.7 Server no rule is created, neither by ticking an object nor by
   the wizard: the Client reports "Insert: The Server does not support this.
   It requires Server version 2.6 or later." (see
   [Before upgrading from 2.5.7]({{ '/en/changes/' | relative_url }}#limits-upgrade)).

   A rule created by ticking an object gets an address straight away: one
   more than the highest address in this device's table, and address 1 for
   the first rule. Gaps in the numbering are not filled, since they may be
   spares agreed with the DC. If the next address does not fit the Object
   address size in the direction's properties (up to 255 for 1 byte, up to
   65,535 for 2 bytes), the rule gets the lowest free address instead. On a
   MODBUS device the next address takes the rules' widths into account: see
   [MODBUS retransmission](#modbus-retransmission).
   Check the address against the one agreed with the DC and correct it in
   the Address column if needed.

   If several rules of a device share an address or, on a MODBUS device,
   their registers overlap, the Status column of each reads "Duplicate
   address": the DC cannot tell apart objects sent under one address, and a
   DC command to that address reaches only one of them. The Server accepts
   such rules. A version 2.6 Server writes a "Duplicate destination address"
   warning for every further rule that takes an address already in use (not
   for the first of them; a rule with no source is not checked) to the
   log of the process that
   serves the receiving device (IEC 104 or MODBUS); it does not warn about
   overlapping registers, and a 2.5.7 Server writes no such warning at all.
   Correct the addresses yourself.

   Many rules with consecutive addresses are easier to create at once: open
   a [Table]({{ '/en/client/table/' | relative_url }}) (or a summary, a
   portfolio) with the objects to send, select their rows and choose
   `Create -> Transmission Rules...` in the context menu. The
   [bulk create]({{ '/en/dev/data-items/' | relative_url }}#bulk-create)
   wizard opens: pick this device in "Receiving device", and check "IOA
   start" and "IOA step" on the pattern step. The wizard fills "IOA start"
   with the device's next free address. A row whose address is already taken
   by a rule of the device or by another row is marked "duplicate address";
   that rule is created too. The wizard creates one rule per selected object,
   in the order of their identifiers.
5. If the site gateway serves the direction, open its port in the
   gateway's firewall to the DC's addresses only (see
   [Gateway port]({{ '/en/server/' | relative_url }}#gateway-port)); arrange
   with Telecontrol for a process in the cloud to accept the DC's
   connections.
6. Check: once the DC connects, the
   [Watch]({{ '/en/client/device-watch/' | relative_url }}) window shows the
   exchange, and the DC's general interrogation returns the object values.

Objects whose values another Server process receives — computed and
simulated objects (computed by `scada-config` by default), objects of devices of another
protocol or on another computer — are read by the IEC 104 process through
`scada-proxy`. So **retransmitting them needs `scada-proxy` running**: while
it is unavailable, such objects send the DC no new values.

**DC commands on such objects go through `scada-proxy` too.** Commands
received from the DC — select, execute, value write and release of
selection — are carried out on the spot for objects of devices of the same
process, and for any other object — computed, simulated, or of a device of
another protocol or on another computer — are passed through `scada-proxy`
to the process that receives the object's value. The DC gets its
confirmation once that process has answered; while `scada-proxy` is
unavailable, the DC gets a negative confirmation.

**A release of selection received from the DC is passed on to the source
device.** If the DC selects an object for two-stage control and then abandons
the command (cause of transmission 8, deactivation), the Server releases the
selection on the source device and confirms the deactivation to the DC with
cause 9 only once the device has answered. If the source device refuses to
release it, the DC gets a negative confirmation and the selection on the
device stays until the device's timeout. When the Server refuses two-stage
control of the source object — for example, an object of a MODBUS or OPC
device, an IEC 61850 object with direct control, or an IEC 60870-5 object
whose command is not a single command (see
[Two-stage control]({{ '/en/client/' | relative_url }}#two-stage)) — there is
nothing to release, and the deactivation is confirmed at once. A select of
such an object gets the DC a negative confirmation, so the DC controls that
object with a command without select. See
[IEC 60870-5]({{ '/en/protocols/' | relative_url }}#iec-60870).

#### Retransmission over MODBUS {#modbus-retransmission}

In MODBUS retransmission the SCADA answers another system's requests as a
slave:

1. In the Equipment window right-click an empty part of the window, with
   nothing selected, and choose `Create -> Modbus direction`.
2. In the direction's properties set:
   * Mode — retransmission;
   * Protocol — TCP for a network, RTU or ASCII for a serial line — whatever
     the other system polls with;
   * Transport — a new MODBUS direction is created without one. For a
     network, in the Transport window: Type = TCP Server, Port = 502 (or the
     agreed port), Host = `0.0.0.0` to accept connections on all network
     interfaces; for a serial line, Type = Serial Port and the computer's port;
   * Disabled = No;

   and click Apply.
3. Under the direction create `Create -> Modbus device` for each slave address
   the other system polls, and set its Address and Disabled = No (and click
   Apply). The SCADA
   answers only these addresses: a request to another address gets no answer,
   with the warning `Device with address N was not found`.
4. Select the device and fill its transmission table as for IEC 60870-5 (see
   above).

A rule's address is a MODBUS register number, numbered as in a channel
address (see [MODBUS register addressing](#modbus-registers)):

| Rule address | Register |
|:---|:---|
| from 1 | Coils |
| from 10001 | Discrete Inputs |
| from 30001 | Input Registers |
| from 40001 | Holding Registers |

In each register table a rule's address lies within 10,000 numbers of the
table's start (40001–50000, for example), so retransmission rules reach only
the registers at addresses 0x0000–0x270F.

* An object in Coils or Discrete Inputs takes **one bit**: 1 when the
  value is non-zero. In registers (Input Registers, Holding Registers) a
  value is sent by default in one 16-bit register as an unsigned UINT16
  integer, rounded to the nearest whole number.
* To send a value of another type, set the rule's Value format property.
  The transmission table and the Transmission rule panel do not show it: in
  the Equipment window expand the destination device, right-click the rule
  and choose `Properties` (Apply writes the change). The Value format is
  the type and the byte- and word-order options written as in a channel
  address, but without the register number: `FLOAT;swapwords`, `INT32`,
  `DOUBLE;reversewords`, `;swapbytes`. A rule at address 40001 with the
  format `FLOAT;swapwords` sends the value the way the channel
  `FLOAT:40001;swapwords` reads it: FLOAT, INT32 and UINT32 take two
  consecutive registers (40001 and 40002), DOUBLE takes four. Put the next
  rule on the first free register after them. An empty format means UINT16
  in a register, or a bit in Coils and Discrete Inputs. A type other than
  BOOL can be given for registers only, and a format names no bit.
* A value the type cannot hold is sent as the nearest one it can: 70,000 in
  UINT16 as 65,535, −5 as 0. The receiver gets no quality flag, so choose a
  type that holds the value's whole range.
* A rule with a wrong format (for example `REAL` or `FLOAT;swapword`) sends
  nothing, and the device log records the warning
  `Wrong MODBUS transmission address`. Its registers are 0.
* When a rule is deleted, moved to another address or given another format,
  the registers it occupied become 0 at once (unless another rule occupies
  them); no process restart is needed.
* On a device with no rules, the first rule created by ticking an object
  gets address 40001, the first holding register; each next one gets the
  first register after all those the device's rules occupy, Value format
  included: after a FLOAT, INT32 or UINT32 rule at 40001 the next gets 40003,
  after a DOUBLE 40005. Changing an existing rule's format does not move its
  neighbours: if a rule at 40002 now lies inside a FLOAT rule at 40001, the
  Status column reads Duplicate address on both — move one of them by hand in
  the Address column. A discrete object in
  a holding register is sent as 0 or 1; to send discrete objects as bits,
  give the first rule address 1 (Coils), and the next ones get addresses in
  that table.
* The [bulk create]({{ '/en/dev/data-items/' | relative_url }}#bulk-create)
  wizard sets no format. For a MODBUS destination its "IOA start" and "IOA
  step" fields mean register numbers: for FLOAT, INT32 and UINT32 rules set
  "IOA step" to 2, for DOUBLE to 4 (the default step is 1), then set the
  Value format on each rule created. The wizard fills "IOA start" with the
  first register after all those the device's rules occupy, and marks
  "duplicate address" on a row that lands on any register of an existing
  FLOAT, INT32, UINT32 or DOUBLE rule.
* The SCADA answers one read request with at most 125 registers or 2000
  bits (coils, discrete inputs), the MODBUS protocol's limit. A request for
  more, a read beyond addresses 0x0000–0xFFFF and an incomplete request are
  answered with a MODBUS exception (code 03 or 02), and the connection stays
  open.
* A write from the receiver to a coil or holding register is passed to the
  rule's object as a command — with the same limits as DC commands above.
  The value is read in the rule's format, so a write to a FLOAT or INT32
  rule must fill all its registers in one request; a write to only one of
  them is not carried out, and the device log records a warning. A write
  at address 0x2710 or above, where no rule can be, is answered with
  exception 02 (Illegal Data Address).

That is how a version 2.6 Server retransmits over MODBUS. **A 2.5.7 Server**
is simpler: a rule has no Value format, and each rule is sent as one
unsigned 16-bit register (the fraction dropped) or one bit; only functions
01–04, 05 and 16 are supported; a request with another function or a
malformed request is not answered with an exception — the Server closes the
connection to the receiver.

## IEC 61850 devices {#iec-61850}

A device is created with `Create -> IEC 61850 device` from the Equipment
window's context menu (right-click an empty part of the window). Its
properties are Host — the device's network address — and Port (default
102), plus Disabled = No (then click Apply); Event archive is the archive
for the device's events, as on other devices. The Computer property is the name of the computer
whose `scada-iec61850` process serves the device, for example the site
gateway computer (letter case ignored); empty (the default) means the
computer chosen when the Server was set up, and Telecontrol tells you the
value for the site gateway. When it changes, the device moves to the other
computer with no process restart; see
[Site gateway]({{ '/en/server/' | relative_url }}#gateway).
Under the device an `IEC 61850 RCB` (report control
block) can be created, with its Address set to the block's MMS address in
the device model, for example `LD0/LLN0$RP$urcbA01` (unbuffered) or
`LD0/LLN0$BR$brcbA01` (buffered). The device model appears in the Model
subtree.

The functional constraint in a block's Address is `RP` or `BR`; the
Server does not subscribe a block with any other. Blocks can be changed on
an enabled device too.

**Without a report control block the device's objects receive no values**:
the Server gets IEC 61850 data only from reports, and an object receives a
value only if its address matches a member of the dataset of one of the
created blocks exactly. For the setup procedure, the supported data
classes and remote control (analogue setpoints APC and step control BSC
included) see
[IEC 61850]({{ '/en/protocols/' | relative_url }}#iec-61850).

The device's clock must run on UTC: IEC 61850 timestamps are sent in UTC
and the Server does not shift them.

An IEC 61850 device takes no
[retransmission](#retransmission) rules: it is not offered in the
Transmission table or in the Multiple Create wizard. Rules created for IEC 61850
devices by earlier versions were never served; on upgrade the Server deletes
them and writes how many to the process log.

Any model node exposes its bindable address through the `Properties`
command in the context menu.

Server objects can also be created by dragging IEC 61850 model objects
into an object group. Dragging a full functional-constraint group
creates all objects from that group. Dragging a model object onto an
existing SCADA object updates the existing binding.

## OPC DA objects (Windows) {#opc}

The tags of the external OPC servers that the `scada-opc` process connects to
(Windows only; see [OPC DA]({{ '/en/protocols/' | relative_url }}#opc)) are
not devices of the Equipment window: an OPC server is not in the Device list,
and in Client 2.6 a tag cannot be dragged onto an object. An object is bound
to a tag by hand, with the tag's address in a channel field:

1. Create a TS or TIT object
   (see [Data items]({{ '/en/dev/data-items/' | relative_url }})).
2. Open the [Element Properties]({{ '/en/dev/element-properties/' | relative_url }})
   table of its group. In the Устройство (Device) column choose «&lt;Нет&gt;»
   (&lt;None&gt;), and in the Канал (Channel) column enter the tag's address in
   braces:

   ```text
   {OPC.ProgID\ItemID}
   ```

   where `ProgID` is the OPC server's programmatic identifier and `ItemID` the
   tag's identifier on that server, separated by a backslash `\`. An OPC
   server on another computer is given with the computer's name:
   `{OPC.\\computer\ProgID\ItemID}`.
3. If the object is to be controlled, enter the same address in the
   Канал (управление) (Channel (control)) column, with
   Устройство (управление) (Device (control)) set to «&lt;Нет&gt;», and set
   [Two-stage control]({{ '/en/dev/data-items/' | relative_url }}#two-stage-control)
   to No: the Server refuses the select of an OPC object.

For example, `{OPC.Vendor.OPCServer.1\Channel1.Device1.Tag1}` is the tag
`Channel1.Device1.Tag1` of the OPC server `Vendor.OPCServer.1` on the same
computer as the `scada-opc` process. Take the ProgID and ItemID from the OPC
server's documentation or configuration and write them exactly as given there.
