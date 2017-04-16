## What does Carthage need?

Carthage compatibility is relatively easy to reach.

In the basic scenario, you **don't need to do anything at all**. It just works with current code structure, no dependencies are needed. However, it's reasonable to support precompiled binaries.

In the more complex scenario, when you would have some public dependencies (BTW. please don't! - we should hold _no dependencies_ policy strong), you need to put them into `Cartfile`, then update the project, and then... do nothing at all again.

## `Cartfile` vs `Cartfile.private` vs `Cartfile.resolved`

1. We are not using `Cartfile` as our frameworks does not depends on external libraries.
1. `Cartfile.private` is our normal `Cartfile` that we should use to add frameworks used by the demo app only
1. `Cartfile.resolved` is a generated file

Reference: [Carthage Artifacts](https://github.com/Carthage/Carthage/blob/master/Documentation/Artifacts.md)

## How does Carthage work?

You can think of [Carthage](https://github.com/Carthage/Carthage) like a tool to download and compile packages based on a simple local specification. It's decentralized and unobtrusive for developers by design.

Carthage by default takes the latest framework version from repository tags in the repo and use [prebuilt binary version](https://github.com/Carthage/Carthage#archive-prebuilt-frameworks-into-one-zip-file) if it's attached to the release. Otherwise, it builds from source for a given tag/branch/commit.

It's the job of framework's author to setup a project to be compilable with standard `xcodebuild` command. Then, all the integration is left to the end-developer.

### Why do we have `Cartfile.private` under _no dependencies_ policy?

Because [`Cartfile.private`](../blob/master/Cartfile.private) provides dependencies for internal usage only. We use it for tests, mock server and building AtlasDemo, but it's not necessary to make those dependencies public if someone uses our core frameworks.

## Precompiled binaries

Prebuild binaries could significantly shorten the time for integration, that's why it's kind to provide them to end-developers. It could also help with some problems during integration. You can provide a binary and point them to [[manual integration|Installation#manual]] instructions. On the contrary, it could induce some failures if the binary is built with different Xcode than the end-developer use (in such case `--no-use-binaries` helps).

### Precompiled binaries on Travis CI

Binaries are built automatically for each new release tag on Travis CI, but can be fired locally as well. The task responsible for it is `./calypso.rb carthage build`, which is run in `before_deploy` step in [`.travis.yml`](../blob/master/.travis.yml).

## References

* [[Travis CI]]
* [[Calypso script]]
* [Carthage](https://github.com/Carthage/Carthage#readme)