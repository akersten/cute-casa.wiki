# Dog Object

The dog object is a node on Flask's `g` object, `g.dog`. The dog object contains singletons that should be accessible to anything with access to the current Flask `g` singleton. The dog object is initialized before the first user request.

| Node | Type | Description |
|---|---|---|
| zdb | Zdb | The ZODB Object Database object. See [[ZDB Root Nodes]]. |
| yoer | _notification.yo.yoer.Yoer | An object to send Yo alerts. |