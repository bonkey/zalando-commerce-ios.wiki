Travis-CI is used as the main continuous integration platform for the frameworks.

It's pretty stable and fast for open-source projects, that's why it has been selected over [[Buddybuild]] even when it lacks some of its features (see [Comparison](#buddybuild-vs-travis-ci))

<!-- MDTOC maxdepth:6 firsth1:1 numbering:0 flatten:0 bullets:1 updateOnSave:1 -->

   - [Build phases](#build-phases)
      - [Environment preparation](#environment-preparation)
      - [Cache](#cache)
      - [`script`](#script)
      - [`after_script`](#after_script)
      - [`before_deploy`](#before_deploy)
      - [`deploy`](#deploy)
   - [Command-line util](#command-line-util)
   - [Merge check integration](#merge-check-integration)
   - [Buddybuild vs. Travis CI](#buddybuild-vs-travis-ci)
   - [References](#references)
      - [Travis CI documentation](#travis-ci-documentation)

<!-- /MDTOC -->


## Build phases

To simplify [Travis's configuration file](../blob/master/.travis.yml), all the steps are kept in separated [[tasks|Calypso-script#travis-ci-related]].

### Environment preparation

Each build creates separated build environment, installs required toolset
and clones specific commit from the repository.

[Travis Settings](https://travis-ci.org/zalando-incubator/zalando-commerce-ios/settings)

Additionally it:

1. Sets environmental variables ([[more|Calypso-script#build-related]]):

    ```bash
    export ZC_SKIP_SWIFT_LINT=true
    export ZC_SKIP_XCPRETTY=false
    ```
1. Installs required Ruby version from `.ruby-version` with default gems set
1. Installs required gems from `Gemfile.lock`. If any other build passed with same version of the file – it pulls cached set for it

### Cache

Cache could be used to store artifacts between builds.
Formerly it kept `Carthage` folder, but since it's
checked in directely to the repository it only keeps
`bundler` files.

### `script`

```yaml
script:
- bundle exec ./calypso.rb xcodebuild test 3
```

_The main build and test task._

It builds and run all tests from the default scheme (defined in [`consts.rb`](../blob/master/lib/calypso/consts.rb): _UI+UnitTests_).

Because standard Xcode UI tests tend to failure without any reason it executes tests multiple (3) times unless they pass.

### `after_script`

```yaml
after_script:
- bundle exec ./calypso.rb codecov upload
```

_Runs after the main task is finished (no matter if it was successful)._

Uploads code converage reports generated from Xcode tests to [[Codecov]].

### `before_deploy`

```yaml
before_deploy:
- bundle exec ./calypso.rb carthage build
```

_Runs only if deploy will be fired._

Builds zip package with [[prebuild carthage frameworks|Carthage-publication#precompiled-binaries]].

### `deploy`

```yaml
deploy:
  provider: releases # 1
  skip_cleanup: true # 2
  api_key:
    secure: [edited] # 3
  file: ZalandoCommerceSDK.framework.zip #4
  on:
    repo: zalando-incubator/zalando-commerce-ios
    tags: true # 5
```

_Deploys precompiled Carthage binary to GitHub Releases. Only if the build was triggered from a git tag_

1. `provider: releases` – defines GitHub Releases as deployment method
1. `skip_cleanup` – doesn't clean output of former steps (needed to keep the result of `before_deploy` script)
1. `api_key.secure` – contains encrypted [Personal Access Token](https://github.com/settings/tokens). Can be stored using command line command: `travis encrypt TOKEN --add deploy.api_key`
1. `file` – result of Carthage build from `before_deploy` step
1. `tags` – deploys only if the build was triggered from a git tag


## Command-line util

Enormous set of commands are available in [`travis` command](https://github.com/travis-ci/travis.rb)

In Zalando Commenrce only the following are used:

1. `encrypt` - to encrypt values in `.travis.yml`
1. `lint` - to validate `.travis.yml` file before commit
1. `env` - to set environment values (possible [online](https://travis-ci.org/zalando-incubator/zalando-commerce-ios/settings))
1. `cache` - to manage caches  (possible [online](https://travis-ci.org/zalando-incubator/zalando-commerce-ios/caches))

## Merge check integration

Checks from Travis are prefixed with `continuous-integration/travis-ci`.

More in [[Merge status checks]].

## Buddybuild vs. Travis CI

| Feature | Travis CI | Buddybuild |
|---|---|---|
| Goal | Builds and tests [[project frameworks|Project structure]] |  Builds and distributes [[demo app|Demo app]] |
| Required to merge | **yes** | no |
| Performance | **fast** | slow (note below) |
| Scripting support | **yes** | limited |
| Hosting/distribution | no | **yes** |
| User interface | basic | **rich** |
| Scheduled builds | beta | **yes** |
| Crash reports | no | **yes** (custom SDK) |
| User feedback | no | **yes** (custom SDK) |

_Note: Buddybuild on free tier has long queues and just a single worker. Additionally we use multiple simulators to test, and also validate podspecs (more in [[Buddybuild]])_

## References

* [[Merge status checks]]
* [[Calypso script]]

### Travis CI documentation

* [Travis build lifecycle](https://docs.travis-ci.com/user/customizing-the-build#The-Build-Lifecycle)
* [How Travis-CI runs tests in PRs](https://docs.travis-ci.com/user/pull-requests)
* [How to setup Travis-CI to deploy prebuild Carthage binaries](https://github.com/Carthage/Carthage#use-travis-ci-to-upload-your-tagged-prebuild-frameworks)
