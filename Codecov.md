A tool to check and guard code coverage. It is based on reports generated from Xcode, by enabling _Gather coverage data_ in a scheme. Everything else happens magically (on supported CI) by running a command:

```bash
bash -c 'bash <(curl -s https://codecov.io/bash) -J '^ZalandoCommerceAPI$' -J '^ZalandoCommerceUI$''
```

Which is fired through `./calypso.rb codecov upload` after a build is successful in [[Travis CI]] in `after_script`.

## Configuration

Configurable at [.codecov.yml](../blob/master/.codecov.yml).

## Authorization

Installed through organization-wide [integration](https://github.com/integration/codecov).

Does not need a private token for a public repository.

## References

* [[Travis CI]]
* [[Calypso script]]
* [[Merge status checks]]
* [Reports at codecov.io](https://codecov.io/gh/zalando-incubator/zalando-commerce-ios)

### Codecov documentation

* [Codecov example Swift project](https://github.com/codecov/example-swift)
* `.codecov.yml` format: [interactive](https://codecov.io/gh/zalando-incubator/zalando-commerce-ios/settings/yaml), [docs](https://docs.codecov.io/docs/codecov-yaml)
* [Codecov bash uploader](https://github.com/codecov/codecov-bash)
