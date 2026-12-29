---
title: Configuration export and import
nav_order: 8
parent: Development
permalink: /en/dev/excel/
---

# Configuration export and import

The server's configuration can be exported to a file, edited or archived,
and imported back. Accounts holding the Configure right find the commands in the Client's `More`
menu:

![]({{ '/img/menu-excel-en.png' | relative_url }})

- `Export Configuration...` saves the configuration to a file;
- `Import Configuration...` loads a file back into the server.

Both commands work only with a version 2.6 Server. With a 2.5.7 Server the
Client reports "The configuration could not be exported: The Server does
not support this. It requires Server version 2.6 or later." (on import,
"&lt;file&gt; cannot be imported: …" with the same explanation; see
[Before upgrading from 2.5.7]({{ '/en/changes/' | relative_url }}#limits-upgrade)).

## The file

The configuration is saved as a standard OPC UA
[NodeSet](https://reference.opcfoundation.org/specs/OPC-10000-6/full#annex_f_normativeinformation-model-xml-schema): an XML
file in [UTF-8](https://en.wikipedia.org/wiki/UTF-8) that any text or XML
editor can open. A large configuration is saved compressed (`.xml.gz`);
decompress such a file before editing it. Either form can be imported.

The file holds configuration only: current values, history and events are
not part of it. The Client does not export user accounts and roles, and an
import never writes them.

## Import

Before anything is applied, the server checks the file and reports what would
change: how many objects would be added, changed and deleted. The changes are
applied only after you confirm, and they are applied as a whole: if any one of
them cannot be made, the configuration is left as it was and the message lists
what prevented it.

A file holding a whole configuration replaces it: objects the file does not
list are deleted.

If the configuration changed after the file was exported, the server warns you:
importing that file would overwrite the later changes. You can still check and
apply it, but only explicitly.
