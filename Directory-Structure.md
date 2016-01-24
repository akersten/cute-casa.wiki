# Directory Structure

The CuteCasa directory structure centers around Flask's notion of routes. Each of the following top-level directories should have a similar tree structure below them representing subroutes.

* `src`
* `templates`
* `test`
* `static/js`

## Non-route paths

Prefix directories and objects that don't correspond to any particular route with an underscore in their most relevant route folder. E.g. notification utilities live in `src/_notification`, and Bill objects (used for both Shared Bills and Utility Bills) live in `src/billing/_bills.py` (even though `src/billing` is a route with `src/billing/billing.py` handling requests to these routes).