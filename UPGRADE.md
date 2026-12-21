# Upgrade guide

This file lists, one major version at a time, what has to change in a project already using the
plugin.

The plugin stores its configuration in the database, and shop themes call its Twig functions or
override its template: a compatibility break - a renamed option key, a moved Twig hook, a changed
Twig function - can silently hide the banner or change what it loads before consent. Every break
must therefore be written here before it is released, together with the exact steps to carry out.

`v1.0.0` is the first release: there is nothing to upgrade from yet.

## Compatibility changes within 1.x

- **1.3.0 drops Sylius 2.1**, which no longer receives security fixes: the plugin now requires
  Sylius 2.2 or later. Composer keeps a Sylius 2.1 shop on the 1.2 line, which gets no further fix,
  tarteaucitron.js ones included. Upgrade Sylius first, then the plugin; the plugin itself needs
  nothing else.

## Library upgrades within 1.x

Run `bin/console assets:install` after `composer update` to publish the new library files, then
`bin/console cache:clear`: the library version and the asset fingerprints are computed when the
container is compiled.

- **tarteaucitron.js 1.36.0**: the library now asks for consent before loading Crisp (`crisp`
  moved to `needConsent: true`). A shop with Crisp enabled no longer shows the chat until the
  visitor accepts the service.
- **tarteaucitron.js 1.39.0**: fixes a stored XSS
  ([GHSA-mq79-9x3w-997j](https://github.com/AmauriC/tarteaucitron.js/security/advisories/GHSA-mq79-9x3w-997j)):
  HTML written by a user, even sanitized, could make the library load a service the shop never
  enabled. The fix only reaches visitors once `assets:install` has published the new files; a theme
  that loads its own copy of the library has to update that copy.
