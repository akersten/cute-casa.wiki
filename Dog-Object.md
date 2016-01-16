# Dog Object

The dog object is a node on Flask's `g` object, `g.dog`, populated before every request with references to singletons that were created at program startup.

| Node | Type | Always Set? | Description |
|---|---|---|---|
| zdb | Zdb | Yes | The ZODB Object Database object. See [[ZDB Root Nodes]]. |
| yoer | _notification.yo.yoer.Yoer | No (if the instance's Yo API key isn't set) | An object to send Yo alerts. |