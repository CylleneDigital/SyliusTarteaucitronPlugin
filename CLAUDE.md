# CLAUDE.md

Guide for coding agents working on this repository. It complements, without repeating them:

- [`README.md`](README.md) - what the plugin does, installation, configuration, public contract
- [`CONTRIBUTING.md`](CONTRIBUTING.md) - bringing up the environment, QA commands, PR conventions
- [`docs/`](docs/) - technical documentation ([`docs/README.md`](docs/README.md) is the index)
- [`docs/adr/`](docs/adr/README.md) - decision records: why the plugin is built the way it is. A
  change that takes or reverses a decision adds a record; an accepted record is never edited

This file only holds what reading the code will not tell you.

The plugin targets Sylius 2.2 and 2.3, Symfony 7.4 and 8 (8 with Sylius 2.3 only), PHP 8.2+. It
performs the free, self-hosted tarteaucitron.js install: the library is **vendored**, never loaded
from a CDN ([0001](docs/adr/0001-library-vendored-and-self-hosted.md)).

## Where things live

| Path | Role |
|---|---|
| `src/Consent/` | **Domain** - init options catalog, trackers, CNIL checks (`ComplianceCheck`), library limits (`OptionConflicts`), JSON encoding. No Sylius dependency, only constants of the plugin's own entity |
| `src/Consent/Init/` | `InitOptionCatalog` (every back-office `tarteaucitron.init()` option), `IntegrationOptions` (theme-level options, from the `integration:` bundle configuration) |
| `src/Tracker/` | Built-in services, one class per tarteaucitron job key, picked up by the prototype in `config/services/trackers.php` |
| `src/Sylius/` | Provider of the consent configuration for the current channel, factory, channel resolution for the back office |
| `src/Twig/` | Shop runtime (`tarteaucitron_*` functions, public API) and admin runtime (internal) |
| `src/Csp/` | CSP nonce providers (fixed, NelmioSecurityBundle, or the host's service) |
| `config/services/*.php` | Service definitions - PHP only, Symfony 8 no longer loads XML |
| `config/twig_hooks/` | Shop hook (`sylius_shop.base.head`) and back-office page hooks, globbed by the extension's `prepend()` |
| `templates/shop/tarteaucitron.html.twig` | The official install snippet: globals, library, `init()`, service jobs |
| `public/tarteaucitron/` | **Vendored library** - only replaced by `bin/update-tarteaucitron.sh`. `css/sylius-fix.css` is ours |
| `public/admin/` | Back-office stylesheet and script (no inline JS on the page, [0019](docs/adr/0019-no-inline-script-in-back-office.md)), versioned with `?v=` |
| `src/Migrations/` | The plugin's single migration, written against the DBAL `Schema` API, registered through `migrations_paths` |
| `docs/adr/` | One decision record per file, indexed in `docs/adr/README.md` |
| `tests/Unit/`, `tests/Integration/` | Domain without a kernel / kernel tests: container wiring, shop template rendering, form, controller over HTTP, repository |
| `features/`, `tests/Behat/` | Behat scenarios, contexts, pages; configuration in `behat.dist.php` |
| `tests/TestApplication/` | Throwaway Sylius application - test and dev configuration, plus a fixture (`src/Fixture/`) that seeds a tarteaucitron configuration per channel |

## Commands

The QA commands are in [`CONTRIBUTING.md`](CONTRIBUTING.md). What it does not say:

- The console is the test app's proxy: `vendor/bin/console` (no `bin/console` at the root).
- The public directory served by the test app is `vendor/sylius/test-application/public`; the
  plugin's files reach it through `assets:install`, so re-run it after touching `public/`.
- `composer.lock` is not versioned and `composer.json` has no `config.platform`: CI resolves each
  job with its real PHP version.
- `@javascript` scenarios need a Chrome with remote debugging on `127.0.0.1:9222` and the test
  application served **in the test environment** at `BEHAT_BASE_URL`.
- The integration suite needs the migrated test database: the repository, form and controller
  tests write to it inside a transaction rolled back at the end (`WebTestCase` with
  `disableReboot()`, so every request shares that connection).
- Code coverage is only measured in CI, on the Sylius 2.3 / PHP 8.4 / Symfony 8 / MySQL job (pcov).

## Known pitfalls

- **Behat 4 reads neither YAML configuration nor annotations.** Hence `behat.dist.php`,
  `tests/Behat/Resources/suites.php` and `#[Given]` attributes. Sylius 2.2 still declares its
  own contexts in annotations: CI requires Behat 3 for that line (`build.yaml`), and the Sylius
  suites are not imported (2.2 ships them in YAML).
- `tests/TestApplication/config/services_test.php` imports Sylius' Behat services as PHP when the
  file exists (2.3+) and as XML otherwise: Symfony 8 cannot load the XML one.
- **Sylius 2.3.0 on MariaDB with DBAL 4** skips its own migrations (`isMySql()` is false for
  `MariaDBPlatform`, fixed in 2.3.1 by Sylius#19272), so `sylius_channel` never exists and the
  plugin migration fails on its foreign key. Sylius 2.2 stays on DBAL 3. The CI MariaDB job
  resolves 2.3.1 or later, declared as such (`serverVersion=11.4.0-MariaDB`).
- **Sylius 2.2 mappings fail `doctrine/orm` 3.7 validation** (`ShipmentUnit#shipment`). Sylius
  2.2.11 declares a conflict with ORM 3.7 (Sylius#19251), but it does not protect the 2.2 line:
  without a cap, Composer resolves `~2.2.0` to an older 2.2 (2.2.9) with ORM 3.7. CI caps the ORM
  below 3.7 before Sylius 2.3, the plugin's own constraint stays open
  ([0036](docs/adr/0036-no-dependency-cap-for-an-upstream-bug.md)). A local `vendor/` resolved
  before 3.7 does not show it.
- **`tests/TestApplication/package.json` raises `@symfony/stimulus-bridge` to `^4.0.2`**: the test
  application's `preinstall` merges it into its own `package.json`. The 3.x loader requires
  `webpack/lib/dependencies/LoaderDependency`, gone since webpack 5.112, and a front
  build that resolves both fails (`yarn install` runs without a lockfile).
- **`friends-of-behat/symfony-extension` stays at `^2.6.2`**: 2.7 needs PHP 8.3, and Composer
  (CI and Dependabot alike) resolves the PHP 8.2 lines with 2.6.2. Do not raise it to `^2.7` while
  `php` is `^8.2`.
- **Sylius' `order` fixture is off in the test app** (`order: false`): it fetch-joins product
  translations in the order's locale only and saves an empty `en_US` one, so orders in `fr_FR`
  fail at random. Products only belong to `FASHION_WEB`, so orders cannot move to `B2B_WEB`.
- **Intermittent Behat 502 in CI** ("Symfony Local Web Server: unable to fetch the response from the
  backend: unexpected EOF"): the PHP-FPM worker behind `symfony server:start` segfaults
  (`child exited on signal 11`, PHP 8.3, after ~100 s and many requests), whatever the page; the
  `es_ES` catalogue was ruled out. `build.yaml` turns OPcache off on the build action and prints the
  server logs on failure. If it comes back without OPcache, the next lead is the PHP build itself.
- Dependabot's Composer log shows `ERROR` stack traces on every run: it tries to widen constraints
  to majors needing PHP 8.4 and gives up. Only a failed run or a missing expected PR matters.
- **PostgreSQL ids**: every supported Sylius generates ids from sequences there; the migration
  creates sequences instead of identity columns, otherwise the drift check fails.
- **tarteaucitron.js wires its buttons 500 ms after inserting them**: a Behat click before that is
  lost. With the ad-blocker detection on (`integration.adblocker`, on in the test environment),
  the library builds its panel late; the template creates `tarteaucitron.job` so the library does
  not crash before wiring anything when no service is enabled
  ([0005](docs/adr/0005-shop-snippet-follows-the-official-install.md)). Other library limits:
  [`docs/domain/init-options.md`](docs/domain/init-options.md#library-limits-tarteaucitronjs-1400).
- The library only opens the banner when an enabled service needs consent: banner scenarios enable
  `youtube`.
- **tarteaucitron.js DOM traps for tests**: `#tarteaucitronPersonalize2` is the "accept all"
  button and `#tarteaucitronCloseAlert` opens the panel ("Personalize"); the banner title
  (`middleBarHead`) is CSS `::before` content, absent from `innerText`; `.tarteaucitronOpenPanel`
  elements are wired once, on the window `load` event, so one added later does nothing.
- **The admin route accepts `PUT` on purpose**: once the configuration has an id, Sylius' form
  template posts `_method=PUT`, and the form only submits when the methods match.
- A service switched on in the back office with a required parameter left empty is **not**
  emitted on the shop (no job, no category in the panel)
  ([0009](docs/adr/0009-service-with-empty-required-parameter-not-emitted.md)).
- The dev fixtures create two channels: Sylius then resolves the channel by host name, so
  `SYLIUS_FIXTURES_HOSTNAME` must match the host the shop is browsed on; `?_channel_code=B2B_WEB`
  switches channel in dev.
- `tests/TestApplication/src/.gitignore` ignores everything but `Fixture/`.
- Asset URLs carry a content fingerprint (`?v=`), but the copy in `public/bundles/` only changes
  with `assets:install`. The fingerprints, the library version and its languages are computed when
  the container is compiled (`VendorLibrary`): a `DirectoryResource` recompiles it in debug, a
  production cache needs `cache:clear` after a library upgrade
  ([0021](docs/adr/0021-library-facts-computed-at-compile-time.md)).
- **`UniqueTrackerTypePass` sets the tracker registry's arguments** (the service has none in
  `config/services/tracker.php`): a locator of the trackers whose job key is known at compile time,
  plus an iterable for those needing constructor arguments. A tracker added another way than by the
  tag never reaches the registry ([0008](docs/adr/0008-one-tracker-per-job-key-duplicates-refused.md)).
- **The repository's service id is its class name**: DoctrineBundle indexes tagged repositories by
  service id and `EntityManager::getRepository()` asks for the class, so an alias does not do. The
  `cyllene_digital_sylius_tarteaucitron.repository.configuration` id is the alias.
- **`IDX_TAC_SERVICE_CONFIGURATION` is not redundant** with `uniq_tac_service_type`: the ORM schema
  tool adds the foreign key index first and would recreate it under a generated name (drift).

## Invariants not to break

- **Never patch the vendored library.** Upgrade it with `bin/update-tarteaucitron.sh`;
  `VendorLibraryParityTest` and `VendorInitOptionsParityTest` then say what the plugin must expose
  ([0002](docs/adr/0002-vendored-library-never-patched.md),
  [0003](docs/adr/0003-every-upstream-option-exposed-or-listed-as-a-gap.md)).
- **Back office or `integration:`**: an option a shop admin tunes per channel goes in
  `InitOptionCatalog`; an option that depends on the theme, or breaks the banner when wrong, goes
  in `IntegrationOptions` ([`docs/development/adding-an-init-option.md`](docs/development/adding-an-init-option.md),
  [0006](docs/adr/0006-channel-options-in-back-office-theme-options-in-configuration.md)).
- **CNIL warnings never block saving**, and `OptionConflicts` (library limits) stays separate from
  `ComplianceCheck` (CNIL guidance) ([0024](docs/adr/0024-back-office-notices-guide-never-block.md)).
- **Every value written into JavaScript** goes through the `|tarteaucitron_json` filter /
  `InlineJson`, never Twig `json_encode`. `ShopTemplateRenderingTest` renders the real template
  with hostile values to hold it ([0016](docs/adr/0016-javascript-values-encoded-by-inline-json.md)).
- **Choices are stored as strings**, but tarteaucitron.js compares some values strictly:
  `InitOptionsMapper::jsChoice()` turns any choice stored as `'true'` / `'false'` into a boolean
  (`serviceDefaultState`). A new boolean-like choice must use those two strings, or the library
  silently ignores it ([0013](docs/adr/0013-choices-stored-as-strings.md)).
- **The form DataMappers are the only source of the fields' data**: the fields added in
  `PRE_SET_DATA` take no `data` / `mapped` option (`Form::setData()` maps right after that event)
  ([0029](docs/adr/0029-form-generated-from-the-option-catalog.md)).
- **Schema changes ship as a new migration in `src/Migrations/`**, written against the DBAL
  `Schema` API and kept free of drift on MySQL, MariaDB and PostgreSQL (CI runs `down()` / `up()`
  then the drift check). Never ask the host application to run `doctrine:migrations:diff`
  ([0014](docs/adr/0014-schema-change-is-a-new-migration.md)).
- Init option keys are stored in the database and the shop Twig functions are public: the public
  contract ([`docs/architecture/public-contract.md`](docs/architecture/public-contract.md)) only
  breaks in a major version, with an entry in `UPGRADE.md`
  ([0031](docs/adr/0031-small-public-api-stored-keys-are-the-contract.md)).
- **No `CHANGELOG.md`**: the GitHub release notes are the changelog, `UPGRADE.md` says what a shop
  has to do.
- **The Flex recipe is not in this repository** (it lives in `symfony/recipes-contrib`,
  `cyllene-digital/sylius-tarteaucitron-plugin/1.0/`): a change to the bundle configuration keys or
  defaults, to `config/routes.yaml` or to the install steps (assets, migration) must be carried over
  to it through a pull request there, and to the manual steps of the README `Installation` section.
  Its configuration file stays fully commented, root key included, with `null` rather than `~`: the
  recipes-contrib checks reject an empty root key and any `: ~`, even in a comment.
- **Maintainer procedures stay out of the repository** (release, upstream watch, GitHub settings):
  public docs serve shop admins, integrators and contributors only.

## Keeping the docs in step

The same facts live in several places; change one, change them all:

- the CI steps: `.github/workflows/build.yaml`, `CONTRIBUTING.md` and `docs/testing/unit-tests.md`;
- the shop template: `templates/shop/tarteaucitron.html.twig`, copied verbatim in
  `docs/shop/injection.md` and walked through in `docs/architecture/overview.md` and `docs/diagrams/shop-render-sequence.md`;
- the Behat counts (scenarios, `@javascript`): `README.md`, `CONTRIBUTING.md`,
  `docs/testing/unit-tests.md`;
- the public Twig functions and bundle keys: `docs/architecture/public-contract.md` and
  `docs/shop/twig-functions.md`;
- the vendored library version: the `README.md` compatibility table, `docs/images/banner.svg`
  (a `<text>` line, missed by a grep over `*.md`), the "Library limits" heading of
  `docs/domain/init-options.md` (its anchor is linked from `README.md` and this file) and the
  checksum example in `docs/integration/assets.md`;
- the supported Sylius versions: `composer.json` (`sylius/sylius`, `sylius/test-application`), the
  matrix in `.github/workflows/build.yaml` and its copies in `CONTRIBUTING.md` and
  `docs/testing/unit-tests.md`, the `README.md` compatibility table and "Status" section,
  `docs/architecture/overview.md`, the same `<text>` line of `docs/images/banner.svg`, and the top of
  this file. Dropping a line also takes an `UPGRADE.md` entry, and a search for its number in the
  comments of the code, the workflows and the docs.

## What does not belong here

Shop-specific consent policies, theme styling and hard-coded third-party scripts stay in the
project using the plugin. This repository carries the Sylius wiring around the free tarteaucitron.js
library, nothing else ([0037](docs/adr/0037-scope-limited-to-the-free-library-wiring.md)).
