# ZDB Root Nodes

ZDB root nodes are objects (usually BTrees) that are accessible as an attribute of the `g.dog.zdb.root` object.

## Root Nodes

| Node | Type | Description |
|---|---|---|
| globalSettings | _shared.GlobalSettings | Global CuteCasa instance settings. |
| households | BTree | The collection of household objects. |
| users | BTree | The collection of user objects. |