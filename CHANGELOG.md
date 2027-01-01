## Unreleased
[full changelog](http://github.com/sue445/terraform-version-updater/compare/v1.0.5...main)

## [v1.0.5](https://github.com/sue445/terraform-version-updater/releases/tag/v1.0.5)
[full changelog](http://github.com/sue445/terraform-version-updater/compare/v1.0.4...v1.0.5)

* [CVE-2026-56852] build(deps): bump golang.org/x/text from 0.36.0 to 0.39.0
  * https://github.com/sue445/terraform-version-updater/pull/109
* Update dependencies

## [v1.0.4](https://github.com/sue445/terraform-version-updater/releases/tag/v1.0.4)
[full changelog](http://github.com/sue445/terraform-version-updater/compare/v1.0.3...v1.0.4)

* Introduce gosec
  * https://github.com/sue445/terraform-version-updater/pull/103
* Update dependencies

## [v1.0.3](https://github.com/sue445/terraform-version-updater/releases/tag/v1.0.3)
[full changelog](http://github.com/sue445/terraform-version-updater/compare/v1.0.2...v1.0.3)

* Upgrade to Go 1.27 :rocket:
  * https://github.com/sue445/terraform-version-updater/pull/94
* Update dependencies

## [v1.0.2](https://github.com/sue445/terraform-version-updater/releases/tag/v1.0.2)
[full changelog](http://github.com/sue445/terraform-version-updater/compare/v1.0.1...v1.0.2)

* Re-release binary
  * https://github.com/sue445/terraform-version-updater/pull/75

## [v1.0.1](https://github.com/sue445/terraform-version-updater/releases/tag/v1.0.1)
[full changelog](http://github.com/sue445/terraform-version-updater/compare/v1.0.0...v1.0.1)

* Tweak help for `--cooldown-days`
  * https://github.com/sue445/terraform-version-updater/pull/74

## [v1.0.0](https://github.com/sue445/terraform-version-updater/releases/tag/v1.0.0)
[full changelog](http://github.com/sue445/terraform-version-updater/compare/v0.1.8...v1.0.0)

* **BREAKING CHANGES** :bomb:
  * Now uses the GitHub API. We highly recommend setting the `GITHUB_TOKEN` environment variable; otherwise, [IP-based rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api) will apply.
  * Now throws an error when specifying a non-existent version for `--target`.
* Add `--cooldown-days`
  * https://github.com/sue445/terraform-version-updater/pull/73

## [v0.1.8](https://github.com/sue445/terraform-version-updater/releases/tag/v0.1.8)
[full changelog](http://github.com/sue445/terraform-version-updater/compare/v0.1.7...v0.1.8)

* Upgrade to Go 1.26 :rocket:
  * https://github.com/sue445/terraform-version-updater/pull/64
* Update dependencies

## [v0.1.7](https://github.com/sue445/terraform-version-updater/releases/tag/v0.1.7)
[full changelog](http://github.com/sue445/terraform-version-updater/compare/v0.1.6...v0.1.7)

* Upgrade to Go 1.25 :rocket:
  * https://github.com/sue445/terraform-version-updater/pull/45
* Update dependencies

## [v0.1.6](https://github.com/sue445/terraform-version-updater/releases/tag/v0.1.6)
[full changelog](http://github.com/sue445/terraform-version-updater/compare/v0.1.5...v0.1.6)

* Upgrade to Go 1.24 :rocket:
  * https://github.com/sue445/terraform-version-updater/pull/35
* Update dependencies

## [v0.1.5](https://github.com/sue445/terraform-version-updater/releases/tag/v0.1.5)
[full changelog](http://github.com/sue445/terraform-version-updater/compare/v0.1.4...v0.1.5)

* Upgrade to Go 1.23 :rocket:
  * https://github.com/sue445/terraform-version-updater/pull/30

## [v0.1.4](https://github.com/sue445/terraform-version-updater/releases/tag/v0.1.4)
[full changelog](http://github.com/sue445/terraform-version-updater/compare/v0.1.3...v0.1.4)

* Wrap all errors with `errors.WithStack`
  * https://github.com/sue445/terraform-version-updater/pull/25

## [v0.1.3](https://github.com/sue445/terraform-version-updater/releases/tag/v0.1.3)
[full changelog](http://github.com/sue445/terraform-version-updater/compare/v0.1.2...v0.1.3)

* Support both long and short options
  * https://github.com/sue445/terraform-version-updater/pull/20

## [v0.1.2](https://github.com/sue445/terraform-version-updater/releases/tag/v0.1.2)
[full changelog](http://github.com/sue445/terraform-version-updater/compare/v0.1.1...v0.1.2)

* Embed git tag instead of Version
  * https://github.com/sue445/terraform-version-updater/pull/18

## [v0.1.1](https://github.com/sue445/terraform-version-updater/releases/tag/v0.1.1)
[full changelog](http://github.com/sue445/terraform-version-updater/compare/v0.1.0...v0.1.1)

* Embed short commit
  * https://github.com/sue445/terraform-version-updater/pull/17

## [v0.1.0](https://github.com/sue445/terraform-version-updater/releases/tag/v0.1.0)
Initial release
