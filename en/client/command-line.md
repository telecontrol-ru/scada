---
title: Command-line options
nav_order: 18
parent: Client
permalink: /en/client/command-line/
---

# Command-line options
{:.no_toc}

* TOC
{:toc}

Command-line options switch on the Client's debugger, detailed logs and telemetry
export. Everyday work does not need them: add them when support asks you to, and
remove them after the check.

## Starting the Client with an option {#how}

* **Windows.** In the properties of the Client's shortcut, in the Target field, add
  the option after the program path, separated by a space and outside the quotes:

  ```
  "C:\SCADA Client\client.exe" --debug
  ```

* **macOS.** Quit the Client and run in Terminal:

  ```
  open -a "Telecontrol SCADA Client" --args --debug
  ```

An option applies only while that Client is running. Several options can be given,
separated by spaces. A value follows an `=` sign, for example `--locale=en`.

The Client skips an unknown option without a message. If an option has no effect,
check its spelling.

## General {#general}

| Option | What it does |
|:---|:---|
| `--debug` | Adds *Debugger* and *Debug Information* to the **Help** menu (see [Debugger]({{ '/en/client/debugger/' | relative_url }})) |
| `--locale=<language>` | The interface language: `ru` or `en`. It has no effect once a language has been chosen in the [settings]({{ '/en/client/workbench/' | relative_url }}#settings) |

Without `--locale` and without a choice in the settings, the Client uses the
operating system's language.

## Detailed logs {#logging}

These options add records to the Client's log. The logs are in
`%LOCALAPPDATA%\Telecontrol\SCADA Client\logs`, and on macOS in
`~/Library/Logs/Telecontrol/SCADA Client`.

| Option | What is recorded |
|:---|:---|
| `--log-service-read` | Reading of values and properties |
| `--log-service-browse` | Reading of the object tree |
| `--log-service-history` | Reading of value and event history |
| `--log-service-event` | Incoming events |
| `--log-service-model-change-event` | Notifications that configuration elements were created or deleted |
| `--log-service-node-semantics-change-event` | Notifications that the properties of elements changed |
| `--log-alias-service` | Looking objects up by alias |

The `--log-service-…` options work only with the Telecontrol server type, that is,
with a version 2.5.7 Server. With the OPC UA type, which the Client uses for the
hosted Server, they record nothing: look at the requests in the
[debugger]({{ '/en/client/debugger/' | relative_url }}).

> **Caution.** A log with these records grows quickly and holds site data — names,
> values, events. Switch on only the options you need, and before sending a log
> consider who receives it.

## Telemetry {#telemetry}

The Client can send data about its own work to a monitoring system that accepts
OTLP over gRPC. By default nothing is sent.

| Option | What it does |
|:---|:---|
| `--otlp-endpoint=<host:port>` | Switches export on, to the address given, for example `localhost:4317`. What is sent is the Client's performance figures, information about its requests to the Server, and its log records |
| `--otlp-export-interval-ms=<ms>` | How often the performance figures are sent; 60000 by default. An invalid value is replaced by the default |

Give only the address of your own monitoring system: log records may hold site data.

## Options that change nothing {#no-effect}

The Client accepts these so that old shortcuts keep working; you can remove them
from a shortcut.

| Option | Why it is not needed |
|:---|:---|
| `--excel` | Excel export is available without an option when Excel is installed on a Windows computer |
| `--verbose-logging` | Has no effect; for detailed records use the options under [Detailed logs](#logging) |
