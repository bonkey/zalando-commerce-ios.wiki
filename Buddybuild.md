<!-- MDTOC maxdepth:3 firsth1:2 numbering:0 flatten:0 bullets:1 updateOnSave:1 -->

- [Introduction](#introduction)
- [Our setup](#our-setup)
   - [CocoaPods and Carthage](#cocoapods-and-carthage)
   - [Automated build from tags](#automated-build-from-tags)
   - [Automated podspec validation](#automated-podspec-validation)
   - [Scheduled `master` build](#scheduled-master-build)
   - [Custom build scripts](#custom-build-scripts)
      - [`buddybuild_postclone.sh`](#buddybuild_postclonesh)
      - [`buddybuild_prebuild.sh`](#buddybuild_prebuildsh)
      - [`buddybuild_postbuild.sh`](#buddybuild_postbuildsh)
- [Buddybuild SDK](#buddybuild-sdk)
- [Other notable features](#other-notable-features)
- [Known limitations](#known-limitations)
   - [Scripts](#scripts)
   - [Free plan tier](#free-plan-tier)
- [References](#references)
   - [Buddybuild documentation](#buddybuild-documentation)

<!-- /MDTOC -->

## Introduction

[Buddybuild](https://www.buddybuild.com/) is a versatile tool to build,
test ad distribute mobile apps – with all goods and bads of this approach.

On the pros side are: crash collection, distribution, and on cons:
build focused on apps and conventions over customization.
See short [[comparison with Travis CI|Travis-CI#buddybuild-vs-travis-ci]].
All other significant features are described here.

## Our setup

Most of the setup is done through web UI, however couple of tasks
are set in [custom script](#custom-build-scripts)

### CocoaPods and Carthage

Both dependency managers are supported in Buddybuild automatically.

Whenever `Cartfile`, `Cartfile.private`, or `Podfile` are detected by
Buddybuild - they trigger related build commands: `carthage` and `pod`.
There's no much control over it (for example passing extra arguments,
like `carthage --no-use-binaries`), unless you use custom build script.

Fortunately, the project doesn't need them, because:

* For Carthage – all the binaries are checked in to the repository
* For CocoaPods – pods are used only to support [[`pod try`|CocoaPods-publication#support-for-pod-try]]

So, the easiest is to just skip both, by deleting these files
triggering automated commands in `buddybuild_postclone.sh`:

```bash
#!/usr/bin/env bash

rm -rf Sources/ZalandoCommerceDemoApp/Podfile
rm -rf Cartfile.private
```

### Automated build from tags

All [releases of the project frameworks](https://github.com/zalando-incubator/zalando-commerce-ios/releases)
get links to demo app.

It's possible, because Buddybuild can automatically
[build tagged releases](https://www.buddybuild.com/blog/git-tags-and-github-releases)
and then it updates the release notes with a url to the app.

Additionally, each build from tag fires [pod validation operation](#automated-podspec-validation)   in `buddybuild_postbuild.sh`

### Automated podspec validation

The project uses it to verify podspec on builds from tags. Pod verification could be time-consuming, that is why it's run only for tags in [buddybuild_postbuild.sh](#buddybuild_postbuildsh).

### Scheduled `master` build

[Scheduled deployments](http://docs.buddybuild.com/docs/scheduled-deployments) are used to build app form `master` branch on each working day.

### Custom build scripts

See more in [Buddybuild custom build scripts](http://docs.buddybuild.com/docs/custom-prebuild-and-postbuild-steps)

#### `buddybuild_postclone.sh`

_Runs after cloning repository._

See source: [buddybuild_postclone.sh](../blob/master/buddybuild_postclone.sh)

#### `buddybuild_prebuild.sh`

_Runs after installing dependencies_

Not used.

#### `buddybuild_postbuild.sh`

_Runs after successful build._

Usually used for uploading build artifacts somewhere.

Used for [automated podspec validation](#automated-podspec-validation), and
it's planned for Testdroid tests, when they're available.

See source: [`buddybuild_postbuild.sh`](../blob/master/Sources/ZalandoCommerceDemoApp/buddybuild_postbuild.sh)

## Buddybuild SDK

Buddybuild SDK is integrated only [into Demo app](../blob/master/Sources/ZalandoCommerceDemoApp/ZalandoCommerceDemoApp/AppDelegate.swift#L14),
which allows to gather: [feedback screenshots](https://dashboard.buddybuild.com/apps/58c125ce8fe03c010009b1a5/feedback)
and [crash reports](https://dashboard.buddybuild.com/apps/58c125ce8fe03c010009b1a5/crashreports),
and additionally notify about new version available.

## Other notable features

* **Multiple simulators** - allows to run tests on [different iOS and device simulators](https://dashboard.buddybuild.com/apps/58c125ce8fe03c010009b1a5/settings/simulator-test-configurations)
* **Custom build setups for different branches** - allows to override the default configuration on a per-branch basis: schema, pushes, Xcode version, tests requirement and more.
* **Uploading distribution certificate** - needed for code signing for devices. Just [running terminal command](https://dashboard.buddybuild.com/apps/58c125ce8fe03c010009b1a5/settings/code-signing) extracts all the required certificates.
* **Auto-versioning** - automatically increase app version following different patterns, which allows seamless app update among testers.

## Known limitations

### Scripts

It's not possible to prepare environment before clone, like
for example install dependencies for git, eg. [Git LFS](https://git-lfs.github.com/),
or run a script after build regardless its result.

### Free plan tier

In some situations a job could wait in a queue for several hours,
and full build and test on 4 simulators takes ~1 hour.

## References

* [SDK configuration](https://dashboard.buddybuild.com/apps/58c125ce8fe03c010009b1a5/settings/sdk-features)

### Buddybuild documentation

* [Custom build steps](http://docs.buddybuild.com/docs/custom-prebuild-and-postbuild-steps)
* [Customizing the build process](https://www.buddybuild.com/blog/customizing-the-build-process)
* [Buddybuild SDK](http://docs.buddybuild.com/docs/integrate-sdk)
* [Scheduled deployments](http://docs.buddybuild.com/docs/scheduled-deployments)
* [Building tagged releases](https://www.buddybuild.com/blog/git-tags-and-github-releases)
