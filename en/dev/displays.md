---
title: Displays
nav_order: 6
parent: Development
permalink: /en/dev/displays/
---

# Electronic schematics
{:.no_toc}

* TOC
{:toc}

## A Modus schematic from drawing to workstation {#workflow}

The steps below lead from an empty sheet to a schematic an operator works with. The
links give the details of each step.

1. **Prepare the objects.** Create the discrete and analog objects that will be on
   the schematic and give each an alias — the Alias field in its properties, for
   example `Q1` for a breaker and `P1` for a power (see
   [Binding objects](#binding)).
2. **Draw the schematic** in the Modus graphical editor and give it a
   [title](#title): the Client's menu lists the schematic by it.
3. **Bind the shapes.** Select a shape, press F11 and type the alias in the
   `ключ_привязки` property: `Q1` for the breaker (a shape with the *положение*
   property), `P1` for the text field (a shape with the *текст* property).
4. **Link the schematics.** For a shape whose double-click should open another
   schematic, set the *гиперссылка* property to that schematic's file name, for
   example `Seti320.sde`.
5. **Save the file** as *sde* or *xsde*. Give every schematic a different name, and
   keep schematics that link to each other in one folder.
6. **Check it on your own workstation.** Keep your working files elsewhere and put
   copies in the displays folder: if the Server already has a file of that name, the
   Client replaces the copy with the Server's when it opens it. Copy the files, sign
   in to the Client again and open the schematic from the **Display** menu. Compare
   every bound shape with a [table]({{ '/en/client/table/' | relative_url }}): the
   same values and positions, a click selects the right object, a double-click opens
   the right schematic. If there is no equipment yet, switch
   [simulation]({{ '/en/dev/simulation/' | relative_url }}) on for the objects.
7. **Upload the schematics to the Server:** *More -> Files*, then *Create -> File*
   (see [Files]({{ '/en/client/files/' | relative_url }}#edit)). Put schematics
   that link to each other by file name in one folder, or all of them at the root.
8. **Open each schematic once on every workstation** from the Files panel. After that
   it appears in the **Display** menu, and an object's *Display* command can find it.

**To change a schematic**, edit your working file in the graphical editor — not the copy
in the displays folder, which the Client replaces when it opens it — delete the old file
on the Server and upload the new one under the same name. On workstations the
schematic has to be closed and opened again.

### When something does not work {#troubleshooting}

| What you see | What to check |
|:---|:---|
| A message instead of the schematic | [When a schematic is not shown]({{ '/en/client/display/' | relative_url }}#not-shown) |
| The schematic is not in the **Display** menu | It has not been opened on this workstation yet: open it from the Files panel |
| An old schematic opens | [Getting the new version of a schematic]({{ '/en/client/files/' | relative_url }}#refresh) |
| A shape does not change and a click does not select it | Whether `ключ_привязки` is set; whether the shape is part of a group |
| A shape is selected but does not change | Only *положение*, *текст* and *значение_базовое* are shown; other properties do not change |
| A text field shows "?" | Whether the alias is misspelt and whether the object has a value. Enter the same expression as a row in a table: it shows the value, or that there is none |
| A switching device is hatched | The value is unreliable or there is no link to the device |
| A double-click does not open the other schematic | Whether the object has unacknowledged events: a double-click then acknowledges them. Whether the file name is right and the schematic is where the link points |
| "Display for item "…" was not found." | The schematic has not been opened on this workstation yet, or the object is not bound to it |

What the colours, hatching and blinking mean is described in
[Live values on a Modus schematic]({{ '/en/client/display/' | relative_url }}#live-values).

## Modus schematics

Displays — files with the `sde` and `xsde` extensions — are **created and
edited in the Modus graphical editor**. The editor is not part of the SCADA
delivery: it is a separate Windows program supplied by its maker, MODUS
([swman.ru](http://swman.ru/)). The SCADA Client **shows** the displays
itself, with its display module; workstations do not need the ActiveXeme
component for that. In version 2.6 the display module is not included in the
Client packages and is supplied separately: without it the Client shows the
message "No display runtime is installed." («Модуль отображения мнемосхем не
установлен.») instead of the display (see
[When a schematic is not shown]({{ '/en/client/display/' | relative_url }}#not-shown)
and [A display module from an earlier build]({{ '/en/client/display/' | relative_url }}#old-runtime)).

Elements bound to SCADA objects with the `ключ_привязки` property (see
[below](#binding)) show the present positions and values in the Client; what
exactly is shown is described in
[Live values on a Modus schematic]({{ '/en/client/display/' | relative_url }}#live-values).

A finished display can be placed in one of two ways:

* copy the file to the displays folder on every client workstation: on
  Windows `%ProgramData%\Telecontrol\SCADA Client`, on macOS
  `~/Library/Application Support/Telecontrol/SCADA Client` (in the user's home
  folder). The Client's `Open Displays Folder` action (Russian UI: «Открыть папку
  мнемосхем») opens it: `Settings -> Settings... -> Displays`;
* upload the file once to the Server, which then serves it to every Client —
  see [Server files]({{ '/en/dev/server-files/' | relative_url }}).

A display added to a workstation's folder becomes available from the
`Display` main menu (Russian UI: «Мнемосхема») after the Client is restarted.

If a display file or object alias is changed, it is enough to close and
reopen the display in the Client.

### Binding objects {#binding}

To bind a discrete or measured object to a display, define an alias for
the object in its Properties window (the Alias field), opened with
`Properties` from the object's context menu. An alias may consist of Latin
and Cyrillic letters, digits and the underscore `_`, with no spaces. Start it
with a letter or `_`: otherwise a [formula]({{ '/en/formulas/' | relative_url }})
cannot refer to it (see Alias under [Data items]({{ '/en/dev/data-items/' | relative_url }})).

After the alias is defined, bind it to a display element. Discrete objects
are bound to elements that have the `положение` ("position") property, and
measured objects to text fields that have the `текст` ("text") property.
These are the editor's own Russian property names and are typed as shown.

In the Modus graphical editor, select the display element and set the
alias as the value of the `ключ_привязки` ("binding key") property in the
element property editor (`F11`).

The value of `ключ_привязки` can be a
[formula]({{ '/en/formulas/' | relative_url }}) over aliases as well as a
single alias — the same as in tables.

For an arbitrary property binding, use an expression such as
`property_name=alias`. Several bindings of one element are separated by `;`.

A `;` or `=` separates bindings, or a property from its formula, only
outside parentheses `( )`, quotes `" "` and a channel reference `{ }`. So
a formula may contain them: `!(TS.1 = TS.2)` and
`текст={MODBUS_DEVICES.1!INT16:40001;swapbytes}` are one binding each.

> **Caution.** When a single word of letters, digits and `_` stands before
> the first `=` outside parentheses, the Client takes it as the property
> name. So write a comparison of an alias without a dot in parentheses:
> `(TS_Q1 = 1)`, not `TS_Q1 = 1` — otherwise the property becomes `TS_Q1`.
> The 2.5.7 Client split the value at every `;` and at the first `=`
> anywhere, so formulas containing these characters work from version 2.6
> only.

Elements combined into a group in the Graphic Editor have not been checked
in the 2.6 Client. If a bound element inside a group shows no value or
cannot be selected with a click, ungroup it.

The 2.6 Client shows bindings of the *положение*,
*текст* and *значение_базовое* properties; a binding of any other property is
kept in the display but not shown in the Client.

A shape's *гиперссылка* (hyperlink) property names the schematic a
double-click on it opens in the Client (when the shape's object has no
unacknowledged events). Give the file name of a Modus schematic (`.sde` or
`.xsde`) relative to the folder holding the schematic itself, for example
`Seti320.sde` or `../Substations/T_1.sde`. The file must be inside the
workstation's schematics folder — copied there or delivered by the Server
(see above); the Client does not open a link leading outside that folder.
For a full path (on Windows, one with a drive letter) the Client looks for a
file of that name in the schematic's own folder. Hyperlinks have not yet been tried on working sites' schematics in version
2.6: check the jumps on your own site's schematics.

The Client draws a breaker's position with the fill colours that the
switching-device table in the schematic's settings defines for a closed and
an open breaker. When the table defines no colour, or a transparent one, the
breaker is filled bright green when closed and red when open. A separator,
as in the Modus graphics editor, does not show its position by colour, and the
separator's rows of the switching-device table do not affect it: one given a
voltage class on the schematic is drawn in that voltage's colour, any other in
black; read a separator's position in a table or the Inspector. Not every
display module draws the voltage colour: if, while a display is open, the
Client's status bar shows the warning "Old display runtime: bad values may not
be marked" («Устаревший модуль отображения мнемосхем: недостоверные значения
могут не отмечаться»), the installed module does not draw it (see
[A display module from an earlier build]({{ '/en/client/display/' | relative_url }}#old-runtime)).

![]({{ '/img/modus-f11-bus.png' | relative_url }})

To bind several properties, separate them with `;`, for example:
`property_name1=alias1;property_name2=alias2`

![]({{ '/img/modus-f11-breaker.png' | relative_url }})

### Display name in the menu {#title}

The Client's `Display` main menu lists a display by its title. The title is
stored in the `sde` or `xsde` file in the Modus graphical editor, through
`Display -> Page properties -> About file...`, in the `Заголовок` ("title")
attribute:

![]({{ '/img/modus-scheme.png' | relative_url }})

The Client reads the title when the display is opened and remembers it on the
workstation. So a new display that has never been opened, and a display
without a title (or with «без имени», "untitled", which the editor sets by
default), is listed by **its file name without the extension**: the file
`Substation 1.sde` appears in the menu as "Substation 1". Give display files
names the operator will recognise in that case too.

An example of the Мнемосхема (Schematic) menu:

![]({{ '/img/menu-scheme-en.png' | relative_url }})

## Vidicon displays {#vidicon}

Vidicon displays — files with the *vds* extension — are made in the
[Designer]({{ '/en/dev/designer/' | relative_url }}), and the Client shows them in
the same `Display` window. A shape takes an object's value through its tags: in
each tag (the shape's *Tag* section) the *Raw* field holds the object's
address, for example `{VIDICON.Share.1\Substation.TS.Breaker 1}`, and the
shape's formulas read the tag's value (`Tag.State`) — that is how a breaker
changes colour and a disconnector moves its blade. The Client subscribes to
each address the way it does to a formula in a table, and re-evaluates the
shape's formulas whenever the value changes. A value field whose formula is
`Tag.<tag name>` shows the value as a table does, with its units.

Vidicon displays are drawn by the same display module as Modus displays; in
version 2.6 it is not included in the Client packages and is supplied
separately (see
[When a schematic is not shown]({{ '/en/client/display/' | relative_url }}#not-shown)
and [A display module from an earlier build]({{ '/en/client/display/' | relative_url }}#old-runtime)).

See [Live values on a Vidicon schematic]({{ '/en/client/display/' | relative_url }}#live-values-vidicon).
