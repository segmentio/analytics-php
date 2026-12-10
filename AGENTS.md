# analytics-php

PHP client library for Segment (`segmentio/analytics-php` on Packagist). The package lives in
`lib/` (namespace `Segment\`) and tests in `test/`. Requires PHP `^7.4 || ^8.0`.

## Commands

Run from the repo root with Composer (see `composer.json` scripts and `.github/workflows/ci.yml`):

- Install: `composer install`
- Test: `composer test` (runs `./vendor/bin/phpunit --no-coverage`)
- Test with coverage: `composer coverage`
- Lint (parse errors): `composer lint`
- Coding standards: `composer check` (`./vendor/bin/phpcs`); auto-fix with `composer cf`

CI runs coding standards, lint, tests and a production-install build check. The `Makefile`
targets are legacy; prefer the commands above.

## Releasing

See `RELEASING.md`. The version lives only in `lib/Version.php`.
