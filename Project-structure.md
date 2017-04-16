## Zalando Commerce iOS SDK Structure

[[https://github.com/zalando-incubator/zalando-commerce-ios/blob/master/wiki/integration/project-structure.png]]

### ZalandoCommerceAPI

ZalandoCommerceAPI framework is the core framework that contains:

* `ZalandoCommerceAPI` struct that provides all business logic and API calls.
* public models and errors used for API calls

_Think about it as of `Foundation` library_

### ZalandoCommerceUI

ZalandoCommerceUI uses ZalandoCommerceAPI as the foundation and provides public checkout functionality to customers.
ZalandoCommerceUI also contains all the generic UI methods used internally within Zalando Commerce SDK.

_Think about it as of `UIKit` library._

## Zalando Commerce iOS SDK Documentation

Code reference documentation is manually generated with
every [[release|Release-process#update-public-documentation]].

Current documentation is available here:

    * [ZalandoCommerceAPI](https://zalando-incubator.github.io/zalando-commerce-ios/zalando-commerce-sdk/)
    * [ZalandoCommerceUI](https://zalando-incubator.github.io/zalando-commerce-ios/zalando-commerce-ui/)
