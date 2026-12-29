# Change Log

## 10.3.0

### New in 10.3.0

* Requires Dart 3.14 or later, as the projects that `angel3 init` creates do
* **Make:** `angel3 make` suggests the latest versions of the packages that the generated code needs

### Fixes in 10.3.0

* **Make:** The RethinkDB service that `angel3 make service` generates uses `angel3_rethinkdb`. It imported `angel3_rethink`, which is not on pub.dev
* **Make:** The MongoDB and JSON file services suggest version 10 of their packages, which was version 8

## 10.2.0

### New in 10.2.0

* **Init:** `angel3 init` offers a Kelicap template, a `kelicap` Web frontend with REST API

## 10.1.0

### New in 10.1.0

* **Init:** `angel3 init` offers a MongoDB template, a REST API of a MongoDB collection with `angel3_mongo`
* **Init:** `angel3 init` offers a RethinkDB template, a REST and WebSocket API of a RethinkDB table with `angel3_rethinkdb`, which pushes its changes to clients
* **Init:** `angel3 init` offers a Sembast template, a REST API of a store in Sembast, an embedded database in one file, with `angel3_sembast`
* **Init:** `angel3 init` offers a Kelicap template, a full-stack application of an Angel3 API and a Kelicap web client, which calls it with `angel3_client`

### Fixes in 10.1.0

* **Init:** The help of `--refresh` says that it downloads the latest templates, as `angel3 init` downloads all of them at once
* **Docs:** The README describes what `angel3 init` does, its templates and options, and every command, and that `angel3 rename` is not available yet

## 10.0.0

### New in 10.0.0

* **Make:** `angel3 make` suggests Angel3 10.x.x (`^10.0.0`) dependencies
* **Init:** `angel3 init` downloads all the templates at once, and reuses them for a day. Use `--refresh` to download the latest version
* **Init:** When the download fails, `angel3 init` uses the cached template
* **Init:** `angel3 init` runs `build_runner` only for the templates that need it, after `pub get`, and skips it with `--offline` or `--no-pub-get`. A failed build is a warning

### Fixes in 10.0.0

* **Init:** The JWT secrets are generated even when a later step fails
* **Init:** A failed or interrupted download no longer leaves a partial template in the cache, or removes the cached one. A cache left half-replaced by an interrupted download is restored
* **Init:** A download that stalls fails after 30 seconds, and uses the cached template if there is one, instead of hanging
* **Init:** An existing project directory is only deleted once the template is available, so a failed download or `--offline` without a cache no longer deletes it
* **Init:** A failed `dart pub get` is reported for every template
* **Init:** A cached template with a modification time in the future is downloaded again, instead of being reused indefinitely
* **Init:** A `pubspec.yaml` that `pubspec_parse` cannot read is still renamed, and an error reading it is reported instead of a warning that the package is misnamed
* **Init:** A failure no longer deletes a directory named `empty` in the current directory
* **Init:** Archive entries can no longer be extracted outside of the template cache
* **Init:** A template whose package is not named `starter_app` is left unrenamed, with a warning, instead of failing
* **Make:** `angel3 make migration` generates a valid `angel3_migration` import

## 9.0.0

* Required Dart SDK > 3.13.0
* Updated to `analyzer` 14.x.x
* Updated dependencies
* Updated templates

## 8.4.0

* Required Dart SDK > 3.9
* Updated to `analyzer` 8.x.x
* Updated `lints` to 6.0.0
* Updated dependencies

## 8.3.0

* Required Dart SDK > 3.6
* Updated to `analyzer` 7.x.x
* Updated `lints` to 5.0.0
* Updated dependencies

## 8.2.0

* Updated to `analyzer` 6.3.x
* Updated repository link
* Updated `lints` to 3.0.0

## 8.1.1

* Updated README
* Updated to logo

## 8.1.0

* Required Dart SDK > 3.1
* Updated README
* Updated to logo
* Updated to `analyzer` 6.2.x

## 8.0.0

* Required Dart SDK > 3.0
* Updated to `analyzer` 5.0.x

## 7.0.0

* Skipped release

## 6.0.0

* Updated Dart SDK to 2.16.x

## 5.0.0

* Skipped release

## 4.0.0

* Changed `pub` to `dart pub`
* Changed `pub build` to `dart build`
* Updated Dart SDK to 2.14.0

## 3.2.0

* Upgraded from `pedantic` to `lints` linter

## 3.1.1

* Fixed NNBD issues

## 3.1.0

* Upgraded to support `analyzer` 2.0.0

## 3.0.1

* Updated help to use `angel3`
* Updated to use `angel3` packages
* Updated screenshot

## 3.0.0

* Fixed NNBD issues
* Updated to use `angel3` packages
* Fixed incorrect import for new project
* Updated screenshot

## 3.0.0-beta.2

* Updated README

## 3.0.0-beta.1

* Migrated to work with Dart SDK 2.12.x Non NNBD
* Replaced `mustache4dart2` with `mustache_template`
* Replaced `inflection2` with `inflection3`

## 2.1.7+1

* Fix a bug where new directories were not being created in
`init`.

## 2.1.7

* Fix a bug where `ArgResults.arguments` was used in `init` instead of the
intended `ArgResults.rest`.
* Stop including `package:angel_model` imports in `make model`.
* Update dependencies in `make` commands.
* Fix `make model` to generate ORM + migration by default.
* Fix `MakerDependency` logic to print missing dependencies.

## 2.1.6

* Fix a bug where models always defaulted to ORM.
* Add GraphQL boilerplate.
* Automatically restore terminal colors on shutdown.

## 2.1.5+1

* Update to `inflection2`.

## 2.1.5

* Add `shared` boilerplates.
* Remove uncecessary `angel_model` imports.

## 2.1.4+1

* Patch `part of 'path'` renames.

## 2.1.4

* The `migration` argument to `model` just emits an annotation now.
* Add the ORM boilerplate.

## 2.1.3

* Fix generation of ORM models.
* A `--project-name` to `init` command.

## 2.1.2

* No migrations-by-default.

## 2.1.1

* Edit the way `rename` runs, leaving no corner unturned.

## 2.1.0

* Deprecate `angel install`.
* Rename projects using `snake_case`.
* `init` now fetches from `master`.
* Remove the `1.x` option.
* Add `make migration` command.
* Replace `{{oldName}}` in the `rename` command.
* `pub get` now runs with `inheritStdio`.

## 2.0.1

* `deploy systemd` now has an `--install` option, where you can immediately
spawn the service.

## 2.0.0

* `init` can now produce either 1.x or 2.x projects.
* Fixed deps for compatibility with Dart2 stable.

## 1.3.4

* Fix another typo.

## 1.3.3

* Fix a small typo in the model generator.

## 1.3.2

* Restore `part` directives in generated models.

## 1.3.1

* Add `deploy nginx` and `deploy systemd`.

## 1.3.0

* Focus on Dart2 from here on out.
* Update `code_builder`.
* More changes...

## 1.1.5

Deprecated several commands, in favor of the `make`
command:

* `controller`
* `plugin`
* `service`
* `test`

The `rename` command will now replace *all* occurrences
of the old project names with the new one in `config/`
YAML files, and also operates on the glob `config/**/*.yaml`.

Changed the call to run `angel start` to run `dart bin/server.dart` instead, after an
`init` command.
