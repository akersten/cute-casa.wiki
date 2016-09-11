# Directory Structure

The CuteCasa directory structure centers around Flask's notion of routes. The architectural goal is MVC.

The top-level directories are organized as follows:

* `src` - Contains all the code for CuteCasa
  * `core` is where most of the functionality lives, including **models** for the ZDB objects. Some of the `.py` files in these directories contain both a model and static web functions (e.g. `household.py` has both the model for a `Household` object, as well as methods like `getHouseholdsForUser`).
  * `route` is where the **controllers** live.
* `templates` is where the **views** live.
* `test` has the following subdirectories:
  * `core` contains unit tests for the core (non-route/controller) functionality.
* `static` has the static assets for CuteCasa
  * `js/bin` is where compiled JS files for the views live. The directory structure here is the same as the `templates` folder.
* `deps` contains 3rd-party dependencies that get copied into corresponding `bin` folders within the above structure upon building the project.
  * This is so we can keep configuration for e.g. Sass frameworks easy to build, but decouple the external libraries from the core project.
* `config` contains the database (inside of `secret`) and any other configuration files needed by CuteCasa.

## Non-route paths

It is expected for the subdirectory structure of the following directories to be the same, as they all represent the same routes:

* `templates` 
* `static/js/bin`
* `src/route`

If it is necessary to introduce items that do not correspond to a route in one of these folders, prefix the directories and objects that don't correspond to any particular route with an underscore in their most relevant route folder. E.g. JS for modals lives in a `_modals` directory inside the closest route directory to where the modal is used.