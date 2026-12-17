# Changelog

## [1.2.0](https://github.com/CruGlobal/secrets-lambda-extension/compare/v1.1.0...v1.2.0) (2026-12-17)


### Features

* add an exec mode that runs a command with the parameters in its environment, with no shell ([167bbae](https://github.com/CruGlobal/secrets-lambda-extension/commit/167bbaee28fef96d5f6e225ba08ec9dba945c54f))


### Bug Fixes

* **deps:** build with Go 1.27.5 to clear stdlib CVEs ([#29](https://github.com/CruGlobal/secrets-lambda-extension/issues/29)) ([a51c7a7](https://github.com/CruGlobal/secrets-lambda-extension/commit/a51c7a730e9c5a9cd1cb3d1cdbc72d2a4ab0fb3d))
* fail when the exports file can't be fully written ([167bbae](https://github.com/CruGlobal/secrets-lambda-extension/commit/167bbaee28fef96d5f6e225ba08ec9dba945c54f))
* stop the wrapper when it can't read the exports file ([167bbae](https://github.com/CruGlobal/secrets-lambda-extension/commit/167bbaee28fef96d5f6e225ba08ec9dba945c54f))

## [1.1.0](https://github.com/CruGlobal/secrets-lambda-extension/compare/v1.0.3...v1.1.0) (2026-11-09)


### Features

* load only the parameters named in SECRETS_PARAMETERS ([#21](https://github.com/CruGlobal/secrets-lambda-extension/issues/21)) ([53a38b7](https://github.com/CruGlobal/secrets-lambda-extension/commit/53a38b78d5c8c2b446b9cd9e53b0dfac9057fe46))

## [1.0.3](https://github.com/CruGlobal/secrets-lambda-extension/compare/v1.0.2...v1.0.3) (2026-10-30)


### Bug Fixes

* **deps:** build with Go 1.27.3 to clear stdlib CVEs ([#18](https://github.com/CruGlobal/secrets-lambda-extension/issues/18)) ([604105a](https://github.com/CruGlobal/secrets-lambda-extension/commit/604105afc501510624af15d427fcd6aafe511251))
* skip parameters that are not valid shell identifiers ([#16](https://github.com/CruGlobal/secrets-lambda-extension/issues/16)) ([483d92e](https://github.com/CruGlobal/secrets-lambda-extension/commit/483d92e8f6024932f3a4c400d793bb6e18ba2f39))

## [1.0.2](https://github.com/CruGlobal/secrets-lambda-extension/compare/v1.0.1...v1.0.2) (2026-07-23)


### Bug Fixes

* make BUILD_NUMBER optional ([#14](https://github.com/CruGlobal/secrets-lambda-extension/issues/14)) ([3d25f84](https://github.com/CruGlobal/secrets-lambda-extension/commit/3d25f84185c8f0f92e8005924a50a791d192b5f7))

## [1.0.1](https://github.com/CruGlobal/secrets-lambda-extension/compare/v1.0.0...v1.0.1) (2025-07-10)


### Bug Fixes

* ListTagsForResource: ThrottlingException ([#7](https://github.com/CruGlobal/secrets-lambda-extension/issues/7)) ([fb91863](https://github.com/CruGlobal/secrets-lambda-extension/commit/fb918632818c24481ed145db7aca11dfe78e7644))

## [1.0.0](https://github.com/CruGlobal/secrets-lambda-extension/compare/v1.0.0...v1.0.0) (2025-06-26)


### Features

* TODO usage ([335dd84](https://github.com/CruGlobal/secrets-lambda-extension/commit/335dd84a41fddc68922f7e37fa977e7f85217386))


### Bug Fixes

* update Readme and output error on failure. ([7fb6312](https://github.com/CruGlobal/secrets-lambda-extension/commit/7fb63129e9e1b78e14562049392fc72eab8afecc))


### Miscellaneous Chores

* release 1.0.0 ([3e9ee48](https://github.com/CruGlobal/secrets-lambda-extension/commit/3e9ee48fb02f493483981933cf18e6c2061d5718))
* Update Usage, create tmp dir, escape secret values ([2deb60b](https://github.com/CruGlobal/secrets-lambda-extension/commit/2deb60b4650b39e324735a810917178a2cb8a458))

## [1.0.0](https://github.com/CruGlobal/secrets-lambda-extension/compare/v1.0.0...v1.0.0) (2025-06-26)


### Bug Fixes

* update Readme and output error on failure. ([7fb6312](https://github.com/CruGlobal/secrets-lambda-extension/commit/7fb63129e9e1b78e14562049392fc72eab8afecc))


### Miscellaneous Chores

* Update Usage, create tmp dir, escape secret values ([2deb60b](https://github.com/CruGlobal/secrets-lambda-extension/commit/2deb60b4650b39e324735a810917178a2cb8a458))

## [1.0.0](https://github.com/CruGlobal/secrets-lambda-extension/compare/v1.0.0...v1.0.0) (2025-06-25)


### Features

* TODO usage ([335dd84](https://github.com/CruGlobal/secrets-lambda-extension/commit/335dd84a41fddc68922f7e37fa977e7f85217386))


### Miscellaneous Chores

* release 1.0.0 ([3e9ee48](https://github.com/CruGlobal/secrets-lambda-extension/commit/3e9ee48fb02f493483981933cf18e6c2061d5718))

## 1.0.0 (2025-06-25)


### Features

* TODO usage ([335dd84](https://github.com/CruGlobal/secrets-lambda-extension/commit/335dd84a41fddc68922f7e37fa977e7f85217386))
