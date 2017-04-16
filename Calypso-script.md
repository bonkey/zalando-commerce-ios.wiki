<!-- MDTOC maxdepth:3 firsth1:1 numbering:0 flatten:0 bullets:1 updateOnSave:1 -->

   - [Structure](#structure)
   - [Setup](#setup)
      - [Environment variables](#environment-variables)
      - [Predefined constants](#predefined-constants)
   - [Tasks](#tasks)
      - [Travis-CI related](#travis-ci-related)
      - [Code style](#code-style)
      - [Compilation and tests](#compilation-and-tests)
      - [Release](#release)
   - [Rationales](#rationales)
      - [Name](#name)
      - [Purpose](#purpose)
      - [Why Ruby?](#why-ruby)
      - [Why not fastlane?](#why-not-fastlane)

<!-- /MDTOC -->

## Structure

Calypso is based on Ruby and utilizes [Thor](http://whatisthor.com/) as a helper for creating command-line tasks.

It has the main starting point `./calypso.rb`, which is basically `Thorfile` with `+x` flag. It contains all the available functionality, imported from the related subtasks definitions.

All the task files are located under `lib/calypso` directory. Each of them contains a small set of specific operations.

## Setup

Couple of tasks (especially for release) communicate with GitHub API, so you need to setup the following environment variables (the best in `~/.bash_profile` or `~/.zshenv`):

### Environment variables

#### GitHub

```bash
export GITHUB_OWNER=zalando-incubator
export GITHUB_REPO=zalando-commerce-ios
export GITHUB_OAUTH_TOKEN=[YOUR_OWN_TOKEN]
```

`GITHUB_OAUTH_TOKEN` is a token generated in [GitHub Personal Access Tokens](https://github.com/settings/tokens)

#### Build related

The following variables are read in build scripts, and could be used ad-hoc, on [Travis](https://travis-ci.org/zalando-incubator/zalando-commerce-ios/settings), or other CIs:

* `ZC_SKIP_XCPRETTY=[true|false]` – turns off/on `xcpretty` formatting of `xcodebuild` command (default is unset – so it uses `xcpretty`)
* `ZC_SKIP_SWIFT_LINT=[true|false]`  – turns off/on `swiftlint` during build phase (default is unset – so it uses `swiftlint`)

### Predefined constants

[`consts.rb`](../blob/master/lib/calypso/consts.rb) contains all the constants used as defaults – config files, paths, schema names, and environment and device names to run tests.

## Tasks

All the tasks have their own short descriptions when run without arguments, like:

```bash
./calypso.rb # or
./calypso.rb task # or
./calypso.rb task operation --help
```

### Travis-CI related

#### carthage

_More in [[Carthage publication]]_

* **build** - Runs `carthage` to create zipped framework of ZalandoCommerceAPI and ZalandoCommerceUI
(which is used for binary releases of the SDK). Used in [`.travis.yml`](../blob/master/.travis.yml) `before_deploy`
step to create archive uploaded to in GitHub's Release in `deploy` step

#### codecov

* **upload** - Uploads code coverage reports to [codecov.io](https://codecov.io/gh/zalando-incubator/zalando-commerce-ios).
Used in [`.travis.yml`](../blob/master/.travis.yml) `after_script` step.

#### xcodebuild

_Helper for Xcode command line tool `xcodebuild`._

* **cmd** command [scheme] – Runs `xcodebuild` with given command
* **schemes** - Shows list of schemes. Just a useful shortcut for `xcodebuild [...] -list`
* **test** [tries] [scheme] – Runs tests specified in _scheme_, _tries_ amount of times until succeeds. Used in [`.travis.yml`](../blob/master/.travis.yml) `script` step.

### Code style

#### clean

* **all** - Runs `copyrights` ,  `lint fix`, `ruby` and `xunique`  tasks.
* **copyrights** - Replaces all copyright headers in source files with short predefined template
* **ruby** - Runs `rubocop` with option to clean out code offenses if possible
* **xunique** – Runs Python [`xunique`](https://github.com/truebit/xUnique) tool to clean up `.pbxproj` files from some dump which is produced by merges and also try to prevent it. It’s perfect thou but seems to help from time to time

#### lint

_Code violations based on `swiftlint` rules._

* **check** –  Shows violations. Used within Xcode build phase.
* **fix** – Fixes violations if possible

### Compilation and tests

_See also **xcodebuild** in [Travis CI tasks](#travis-ci-related)._

#### deps

_Handles operations related to dependencies needed by MockAPI and ZalandoCommerceDemoApp projects._

* **build** – Runs required `carthage bootstrap` and `build` commands for both iOS and macOS platforms.
* **clean** – Sets dependencies in pure vanilla state by removing both: `Cartfile.resolved` file and `Carthage` directory.
* **rebuild** – Runs `clean`, and then `build` afterwards
* **update** [dep1, dep2, …, depN] – Updates all or specified dependency

#### simctl

_Shortcuts for xcrun simctl. Used by **xcodebuild test** task._

* **create** <device_type> <runtime_name> [name] – Creates a simulator
* **delete** <udid> - Deletes given simulator
* **disable_keyboard_magic** <udid> - Turn offs all the automated keyboard behaviours for given simulator
* **list** [state] - Lists all simulators with nice colorful output and filtered by state
* **repopulate** - Deletes all simulators and recreates all combinations of runtime / device

### Release

_Commands used during [[Release process]] (more explanations there)._

#### docs

_Operations related to [API code documentation](https://zalando-incubator.github.io/zalando-commerce-ios/)_

* **generate** – Builds documentation
* **publish** – Runs `generate`, commits and pushes  `docs` folder into repository

#### issues

_Helps a lot with GitHub Projects bulk operations._

* **clean_closed** – Removes closed issues from predefined projects
* **clear** <project_name> <column_name> – Removes issues in given project / column
* **labeled** [label1,label2] [open*,closed,any] – Shows issues with given list of labels and states
* **project** <project_name> [column_name] [open,closed*,any] - Shows issues in given project / column
* **show_lost_in_projects** – Lists issues not assigned to any project.

#### version

* **create** [—no-push] [—no-tag] [—no-master] – Creates new version: updates plist files, add a tag and push to the GitHub

#### pod

_More in [[CocoaPods publication]]_

* **publish** - Publish new version to CocoaPods
* **validate** - Validates and builds pod

#### release

* **create** - Create new release
* **preview** - Create release notes since latest release

## Rationales

### Name

The project started with name _Atlas_, so natural name of the child project was one of Atlas' kids.
That's why it was named after [Calypso nymph](https://en.wikipedia.org/wiki/Calypso_(mythology))
instead of _swiss-army-knife_ or so.

### Purpose

All projects need maintenance operations and they usually could be scripted to create a usable and automated abstraction made of simple commands. A good example of the same approach are [fastlane](https://fastlane.tools/) and [chisel](https://github.com/facebook/chisel).

The intent of `calypso.rb` script is similar. However, it's specific and tied to this project only intentionally. It does not even try to be generic – whatever is needed is there, anything useless - not. That's why it does not even have separated repository.

So, when you, as a developer, do some tedious tasks, please create a task in Calypso. It's pretty simple, just copy an existing one and adapt it to your needs (similarly, some tasks could be removed over time when they're not needed anymore).

### Why Ruby?

Ruby is the most popular scripting language in iOS ecosystem (vide: [CocoaPods](https://cocoapods.org/) or [fastlane](https://fastlane.tools/)). It could introduce some problems with configuration (as Xcode might use different Ruby version, than one used in the shell, or CI might not support specific version), but language expressiveness and huge support from utility gem libraries makes it just the best choice.

Fortunately, it's easy to overcome by using `rbenv` properly (see [[Workstation setup|Workstation-setup#ruby]]).

### Why not fastlane?

All external dependencies contain a set of assumptions and when you use them, you need to follow them and inherit it's rules. It's nothing wrong with fastlane itself, but it was built with a different goal: **to simplify app distribution**.

Its plugins allow to:

> * **deliver** - Upload screenshots, metadata and your app to the App Store using a single command.
> * **snapshot** - Automate taking localized screenshots of your iOS app on every device
> * **frameit** - Quickly put your screenshots into the right device frames
> * **pem** - Automatically generate and renew your push notification profiles
> * **sigh** - Because you would rather spend your time building stuff than fighting provisioning
> * **produce** - Create new iOS apps on iTunes Connect and Developer Portal using the command line
> * **cert** - Automatically create and maintain iOS code signing certificates
> * **scan** - The easiest way to run tests of your iOS and Mac app
> * **gym** - Building your iOS app has never been easier
> * **match** - Easily sync your certificates and profiles across your team using Git

And none of them but **gym** or **scan** would be useful in the lifecycle of ZalandoCommerceSDK.
Actually, both of them have their own abstraction and logic, which could also introduce new problems.

Like for example a "cure" for failing tests: we introduced running them 3 times in case of failures,
which is not available in **scan**. Additionally, we were considering other build helpers,
like [pxctest](https://github.com/plu/pxctest) or [bluepill](https://github.com/linkedin/bluepill),
which could also clash all together.
