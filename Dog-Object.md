# Dog Object

The dog object is a node on Flask's `g` object, `g.dog`. It is populated before every request with references to singletons that were created at program startup. Convenient ZDB objects are also available on `g.dog` in certain contexts.

| Node | Type | Always Set? | Description |
|---|---|---|---|
| zdb | Zdb | Yes | The ZODB Object Database object. See [[ZDB Root Nodes]]. |
| yoer | _notification.yo.yoer.Yoer | No (`None` if the instance's Yo API key isn't set) | An object to send Yo alerts. |
| me | user.user.User | No (`None` if user's `id` is not set in `session` | The ZDB object for the currently logged in user. |
| hh | household.household.Household | No (`None` if `householdId` is not set in `session` | The ZDB object for the currently selected household. |