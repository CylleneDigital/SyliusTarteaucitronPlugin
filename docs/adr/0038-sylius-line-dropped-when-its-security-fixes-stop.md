# 0038. A Sylius line is dropped once it no longer receives security fixes

- Status: accepted
- Date: 2026-12-21

## Context

Sylius 2.1 no longer receives security fixes: the advisories published since November 2026 are fixed
in the later lines only. Composer refuses by default to resolve a version affected by an advisory,
so a 2.1 shop can only be installed or updated by turning that protection off, and so could the
plugin's own checks. Keeping the line also means carrying code that no other line needs.

## Decision

The plugin supports the Sylius lines that still receive security fixes. A line that no longer does
is dropped in the next minor version of the plugin, by raising the Sylius requirement. Sylius 2.1 is
the first one. Dropping a line is not a break of the public contract, and does not wait for a major
version.

## Consequences

- The plugin is checked on versions Composer accepts to install, without lifting its protection.
- A shop on a dropped line keeps the last version of the plugin that accepts it: Composer does not
  offer the next ones. It gets no further fix, those of the vendored library included, until it
  upgrades Sylius.
- The minimum PHP version does not move with it: it follows the oldest line still supported.

## Related

- [0031. A small public API: stored keys are the contract](0031-small-public-api-stored-keys-are-the-contract.md)
- [0036. The plugin does not cap a dependency for an upstream bug](0036-no-dependency-cap-for-an-upstream-bug.md)
