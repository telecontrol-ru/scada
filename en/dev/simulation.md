---
title: Simulated signals
nav_order: 4.6
parent: Development
permalink: /en/dev/simulation/
---

# Simulated signals
{:.no_toc}

* TOC
{:toc}

A simulated signal is a generator of values on the Server. An object switched to
simulation takes its values from it, not from a device. This is how schematics,
graphs, archives and alarms are checked before the equipment is connected, and how
operators are trained.

![The Simulated Signals window]({{ '/img/admin-simulation-en.png' | relative_url }})

*The Simulated Signals window: each signal's waveform, period, phase and update interval.*

To open the window, choose *More -> Simulated Signals*, or Simulated Signals in the
[Administration]({{ '/en/client/workbench/' | relative_url }}#administration)
mode. It needs the Configure right.

> **Caution.** In a table, in the Inspector and on a schematic a simulated value
> looks like a real one. Do not simulate objects an operator is working with, and
> before putting the system into service switch simulation off on every object and
> group (see [Ending simulation](#finish)).

## Signal parameters {#fields}

| Parameter | Default | Purpose |
|:---|:---|:---|
| Type | Random | The waveform (below) |
| Period, ms | 60000 | How long the waveform takes to repeat. Must be greater than zero |
| Phase, ms | 0 | How far the signal runs ahead of the same signal with phase 0 |
| Update, ms | 1000 | How often a new value is produced; at most once every 100 ms |

Keep the update interval well below the period, or the waveform cannot be seen on a
graph.

## Waveforms {#types}

A signal moves between a minimum and a maximum. Over one period:

| Type | How it changes |
|:---|:---|
| Random («Случайный») | A new random value at each update; period and phase have no effect |
| Sawtooth («Пилообразный») | Rises evenly from minimum to maximum over the first half of the period and falls evenly over the second |
| Step («Скачкообразный») | Minimum for the first half of the period, maximum for the second |
| Sine («Синус») | Starts in the middle; maximum after a quarter of the period, minimum after three quarters |
| Cosine («Косинус») | Starts at the maximum; minimum in the middle of the period |

A Server whose configuration has no English names shows the Russian ones in the
list.

What the minimum and the maximum become depends on the object:

* **Analog object** — values run from the object's Logical minimum to its Logical
  maximum. So one signal suits objects with different ranges: a temperature runs
  from −30 to 50 and a current from 0 to 600.
* **Discrete object** — the lower half of the signal gives state 0 and the upper
  half state 1. The step waveform suits periodic switching. Inversion does not
  apply to a simulated value.

The object's limits, aperture and dead zone work in simulation too, so it can be
used to check alarms.

## Switching simulation on {#use}

1. In the context menu of the Simulated Signals window, choose *Create ->
   Simulation signal* and set its parameters.
2. In the object's properties, on the Simulation tab, choose the signal in the
   Simulation signal field.
3. There too, set Simulation to Yes and press Apply.

To switch many objects at once, choose a signal for each of them and set the
Simulation flag on their group: it applies to every object of the group and its
nested groups that has a signal chosen.

To keep several objects from moving together, give them signals with different
periods or phases.

## Ending simulation {#finish}

Set Simulation to No on the object and on every group it belongs to: while the flag
is on for any one of them, the object is simulated. The chosen signal can stay —
without the flag it has no effect.

The Simulation column of the
[Element Properties]({{ '/en/dev/element-properties/' | relative_url }}) table shows
each object's own flag. It does not reflect the flags of groups, so check those too. In the
[Data]({{ '/en/client/data/' | relative_url }}) window the Quality column says
"Simulated" for simulated values. Simulated values written to an archive stay there
beside the real ones.
