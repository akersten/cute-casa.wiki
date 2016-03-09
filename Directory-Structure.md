# Directory Structure

The CuteCasa directory structure centers around Flask's notion of routes. The architectural goal is MVC.

The top-level directories are organized as follows:

* `src` - Contains two folders, `core` and `route`.
  * `core` is where most of the functionality lives, including **models** for the ZDB objects.
  * `route` is where the **controllers** live.
* `templates` is where the **views** live.
* `test` has the following subdirectories:
  * `core` contains unit tests for the core (non-route/controller) functionality.
* `static` has the static assets for CuteCasa
  * `js` is where JS files for the views live. The directory structure here is the same as the `templates` folder.

## Non-route paths

Prefix directories and objects that don't correspond to any particular route with an underscore in their most relevant route folder. E.g. JS for modals lives in a `_modals` directory inside the closest route directory to where the modal is used.