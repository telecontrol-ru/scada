---
title: Formulas
nav_order: 5
parent: Development
permalink: /en/formulas/
---

# Formulas
{:.no_toc}

* TOC
{:toc}

Any Telecontrol SCADA data item can use a mathematical expression as
its data source. Formulas are used in
[data-item configuration]({{ '/en/architecture/' | relative_url }}#data-items)
(the Channel field, when no device is selected), in the Control condition,
in [tables]({{ '/en/client/table/' | relative_url }}) and in
[user tables]({{ '/en/client/sheet/' | relative_url }}).

## Object references {#references}

A formula refers to an object in one of three ways.

<dl>

<dt>Alias</dt>
<dd>For example <code>u35_s1</code>. The alias is set in the object's properties
(see <a href="{{ '/en/dev/data-items/' | relative_url }}">Data items</a>). For a
formula to reach it, an alias must start with a letter or <code>_</code> and
contain only letters, digits and <code>_</code>. Write it exactly as it was
set, including letter case.</dd>

<dt>Designation</dt>
<dd>For example <code>TIT.646</code> or <code>TS.1379</code>. This is the identifier the
Server assigns to an object when it is created: a Latin namespace name
(<code>TIT</code> for TIT objects, <code>TS</code> for TS objects), a dot and a number. It is
shown in the Browse Name field (Russian UI: «Обозначение») of the Attributes
group in the object's Properties window. That field can be edited, but a
formula refers to the identifier, not to the field's text, so go by the
original value. The namespace name is Latin; its letter case does not
matter.</dd>

<dt>Device channel</dt>
<dd>For example <code>{IEC_DEV.1!115}</code> — information object address 115 of
IEC 60870 device number 1. Inside the braces goes the device identifier
(<code>IEC_DEV.1</code>), a <code>!</code> and the channel address in the protocol's
format. This is how an object's source is written when Device and Channel are
selected in its properties, and a formula may use it like any other
reference.

A device identifier is a Latin namespace name, a dot and a number:
<code>IEC_DEV.n</code> for an IEC 60870-5 device, <code>MODBUS_DEVICES.n</code> for a
MODBUS device, <code>IEC61850_DEV.n</code> for an IEC 61850 device. The Server
assigns it when the device is created and shows it in the Browse Name field
(Russian UI: «Обозначение») of the Attributes group in the device's
Properties window (with the same caveat as for an object's designation: go
by the original value).

Inside the braces the channel address is written exactly as in the Channel
field, and it may contain <code>:</code>, <code>;</code>, <code>/</code> and <code>$</code>: for example
<code>{MODBUS_DEVICES.1!INT16:40001;swapbytes}</code> or
<code>{IEC61850_DEV.1!LD0/GGIO1$ST$Ind1}</code>. The reference ends at the first
closing brace <code>}</code>, so the address itself cannot contain one.</dd>

<dt>An object on another vendor's OPC UA server</dt>
<dd>For example, <code>{nsu=urn:plant;s=Plant.Temperature}</code>. This is how an
object from a namespace the SCADA model does not know is written: after
<code>nsu=</code> comes the namespace URI, a <code>;</code> and the object's identifier on
that server — <code>i=</code> and a number, <code>s=</code> and a string, <code>g=</code> and a
GUID, or <code>b=</code> and a Base64 value. The reference names the namespace by its
URI, not by its number, so it finds the same object even if the server numbers
its namespaces differently. An object in the standard OPC UA namespace is
written without <code>nsu=</code>, for example <code>{i=2258}</code>. A <code>;</code> inside
the URI is written as <code>%3B</code>. The reference ends at the first closing
brace <code>}</code>, so an object whose string identifier contains one cannot be
named this way. The Client understands this reference from release 2.6.11 —
in tables, user sheets and Vidicon schematic bindings (see
<a href="{{ '/en/client/display/' | relative_url }}#foreign-server">Schematics on
another vendor's OPC UA server</a>); rather than typing it, get it in the
Designer by dragging the object from the Tags panel. The Server resolves it in
an object's formula only if the other vendor's server is connected to the
SCADA Server; Telecontrol sets up that connection.</dd>

</dl>

Braces take an identifier only, never an object name: `{Heater temperature}`
and `{u35_s1}` are not references. A Cyrillic `ТИТ.1` is neither a
designation nor a channel reference — it is found only if an alias with that
exact text exists.

A device-channel reference works both as the whole formula and inside an
expression, such as `{IEC_DEV.1!115} * 2` or the control condition
`{IEC_DEV.1!5} = 1`: the Client and the Server resolve it the same way.

### A leading `=`

* In a [table]({{ '/en/client/table/' | relative_url }}) a leading `=` is
  allowed and dropped.
* In a [user table]({{ '/en/client/sheet/' | relative_url }}) a leading `=`
  is required: without it the cell content is plain text.
* In an object's Channel field and in the Control condition, do not write
  `=`: a formula such as `=TIT.1` is rejected as invalid.

## Operators

| Operator | Meaning | Precedence |
|:--:|---|:--:|
| `^` | power | highest |
| `*`, `/` | multiplication, division | |
| `+`, `-` | addition, subtraction | |
| `=`, `<`, `>`, `<=`, `>=` | comparison: 1 if true, otherwise 0 | lowest |
| `-x` | negation | binds to the nearest operand |
| `!x` | logical NOT | binds to the nearest operand |

Operators of equal precedence are applied left to right. Parentheses group.

There is no "not equal" operator: `!=` and `<>` are errors. Instead of
`a != b` write `!(a = b)` or `not(a = b)`. Without spaces `a!=b` reads
differently: a `!` after a letter is taken as part of the name, so the formula
refers to a non-existent object `a!` and the object gets the [К] flag.

Unary `-` and `!` apply to the nearest operand only: `!a = b` means
`(!a) = b`, and `-x^2` means `(-x)^2`. Use parentheses when you mean
otherwise.

Logical values are `true` and `false` (1 and 0). Any non-zero value counts
as true.

Example: `TIT.1 + TIT.2` — the sum of the TIT objects designated `TIT.1`
and `TIT.2`.

## Functions

Function names, `true` and `false` may be written in any letter case:
`sin`, `Sin` and `SIN` are the same.

| Function | Description |
|:--:|---|
| `sin(x)` | sine |
| `cos(x)` | cosine |
| `tan(x)` | tangent |
| `asin(x)` | arcsine |
| `acos(x)` | arccosine |
| `atan(x)` | arctangent |
| `atan2(y, x)` | arctangent of `y/x` |
| `abs(x)` | absolute value |
| `not(x)` | logical NOT |
| `sqrt(x)` | square root |
| `sign(x)` | sign of a number: -1, 0 or 1 |
| `min(x1, x2, ...)` | minimum |
| `max(x1, x2, ...)` | maximum |
| `and(x1, x2, ...)` | logical AND |
| `or(x1, x2, ...)` | logical OR |
| `bitxor(x, y)` | exclusive OR: 1 if exactly one argument is true |
| `if(x, a, b)` | `a` if `x` is true, otherwise `b` |

Angles for trigonometric functions are specified in radians.
`...` means an arbitrary number of parameters.

If the value of any object in a formula is missing, the formula has no
value either.

## Examples

* `TIT.1 + TIT.2` — the sum of two TIT objects by designation;
* `u35_s1 * 1.05` — the object with alias `u35_s1`, increased by 5 %;
* `{IEC_DEV.1!115} * 1000` — channel 115 of device `IEC_DEV.1`, rescaled
  (in an object's Channel field);
* `if(or(rec1_current > 3, rec2_current > 3), rec3_current, 0)` — aliases
  `rec1_current`, `rec2_current`, `rec3_current`;
* `and(!TS.1379, !TS.1380, !TS.1382)` — true when all three TS objects
  are in state 0;
* `!(TS.1 = TS.2)` — true when the two TS objects differ.

![]({{ '/img/ti-formula-en.png' | relative_url }})

`TIT.637`, `TIT.638` and `TIT.639` are the designations the Server assigned
to these TIT objects when they were created.

## A formula that refers to its own object {#self-reference}

An object's formula may refer to the object itself, directly or through the
formulas of other objects. This is how an object holds its state. For example,
the formula of the object `TS.3`

`if(TS.1, 1, if(TS.2, 0, TS.3))`

sets it to 1 when `TS.1` is true, resets it to 0 when `TS.2` is true, and keeps
the previous value the rest of the time.

* **Give it an initial value.** While the object has no value, the formula has
  none either, so it does not start by itself. Enter a value once with
  [Manual input]({{ '/en/client/' | relative_url }}#manual-input), without the
  lock.
* **After unreliable data, repeat the manual input.** When the value of one of
  the formula's objects becomes unreliable, for example because the connection to
  a device is lost, so does the result. The result is part of its own formula, so
  it stays unreliable after the connection returns, until a manual input.
* **Do not build counters or smoothing this way.** The formula `TIT.1 + 1` on the
  object `TIT.1` itself never comes to a constant value: it grows for as long as
  the Server runs. How fast it is recalculated depends on the Server, not on time.

If an object calculated from itself is recalculated too often, the Server slows
it down: its value changes at most 100 times a second. Other objects are not
affected.

## Limits {#limits}

A formula that is too large is treated as invalid:

* parentheses, functions and the signs `-` and `!` may be nested inside one
  another to about 200 levels;
* one chain of operators, such as `a + b + c + …`, or the parameter list of one
  function may have about 1000 elements.

Split a long formula into several objects and refer to them. The Client checks
these limits from version 2.6.12.

## Errors

If a formula in a table is invalid, the Client reports "Invalid
expression." and does not keep the formula. If an object's formula cannot
be parsed, or one of its references is not found, the object gets no value
and carries the quality flag `К` — not configured or a configuration error (see
[Quality flags]({{ '/en/architecture/' | relative_url }}#quality-flags)).
