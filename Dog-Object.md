# Dog Object

The dog object is a node on Flask's `g` object, `g.dog`, populated before every request with references to singletons that were created at program startup.

| Node | Type | Description |
|---|---|---|
| zdb | Zdb | The ZODB Object Database object. See [[ZDB Root Nodes]]. |
| yoer | _notification.yo.yoer.Yoer | An object to send Yo alerts. |