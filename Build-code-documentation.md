Project documentation consists of 2 parts:

1. [Home page](https://zalando-incubator.github.io/zalando-commerce-ios/)
1. API documentation for [ZalandoCommerceAPI](https://zalando-incubator.github.io/zalando-commerce-ios/zalando-commerce-sdk/) and [ZalandoCommerceUI](https://zalando-incubator.github.io/zalando-commerce-ios/zalando-commerce-ui/) frameworks.

## GitHub Pages

All the docs are kept in `docs` folder and served through GitHub Pages.

You can setup theme and behavior at [repository settings](../settings).

## Homepage

It's simple Markdown [`index.md`](../blob/master/docs/index.md) file themed in standard way with Jekyll. Contains all the references to other documentation sites.

Just update and commit, as the code.

## API documentation

Building docs is a part of [[Release process]]

### Generating

It's generated through [[calypso docs|Calypso script#docs]] task using [jazzy](https://github.com/realm/jazzy) internally:

```bash
./calypso.rb docs generate
```

All required options are in [`docs.rb`](../blob/master/lib/calypso/release/docs.rb) file.

### Publishing

Whole publication process is reduced to commit changes to `master` branch (through PR), so `publish` task does this job.

```bash
./calypso.rb docs publish [--no-docs]
```

Supplying `--no-docs` argument skips invoking `generate` task, which is run by default.

## References

* [[Calypso script]]
* [[Release process]]
