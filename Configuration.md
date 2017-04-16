**NOTE**: Please refer to [instructions in API documentation](https://zalando-incubator.github.io/checkoutapi-docs/#how-to-get-access-to-our-components) if you want to get production access to the components.

# Configuration

Patterns and configuration options for `ZalandoCommerceAPI` and its sibling `ZalandoCommerceUI` are very similar. You call `configure` on either of each. In this case, only `ZalandoCommerceUI` is used as an example.

For details, please refer to code documentation.

- [ZalandoCommerceAPI](https://zalando-incubator.github.io/zalando-commerce-ios/zalando-commerce-api/)
- [ZalandoCommerceUI](https://zalando-incubator.github.io/zalando-commerce-ios/zalando-commerce-ui/)

## via code

You need to configure ZalandoCommerceUI instance first and use configured instance variable to interact with ZalandoCommerceAPI.

In order to configure Zalando Commerce, manually create an `Options` instance with at least 2 mandatory parameters `clientId` and `salesChannel`:

```swift
import struct ZalandoCommerceAPI.Options
import ZalandoCommerceUI

class SampleViewController: UIViewController {

    var zCommerceUI: ZalandoCommerceUI?

    override func viewDidLoad() {
        super.viewDidLoad()
        setupZalandoCommerce()
    }

    func setupZalandoCommerce() {
        let options = Options(clientId: "CLIENT_ID", salesChannel: "SALES_CHANNEL")

        ZalandoCommerceUI.configure(options: options) { result in
            if case let .success(zCommerceUI) = result {
                self.zCommerceUI = zCommerceUI
            }
        }
    }
}
```

## via Info.plist

You can provide all configuration options application wide using `Info.plist` with the following keys:

- `ZALANDO_COMMERCE_CLIENT_ID`: String - Client Id (required)
- `ZALANDO_COMMERCE_SALES_CHANNEL`: String - Sales Channel (required)
- `ZALANDO_COMMERCE_INTERFACE_LANGUAGE`: String - Language used in UI, regardless language from sales channel
- `ZALANDO_COMMERCE_USE_SANDBOX`: Bool - Indicates whether sandbox environment should be used
- `ZALANDO_COMMERCE_USE_RECOMMENDATIONS`: Bool - If the app is able to handle recommendations callbacks

In that case configuration is even simpler:

```swift
import ZalandoCommerceUI

class SampleViewController: UIViewController {

    var zCommerceUI: ZalandoCommerceUI?

    override func viewDidLoad() {
        super.viewDidLoad()
        setupZalandoCommerce()
    }

    func setupZalandoCommerce() {
        ZalandoCommerceUI.configure { result in
            if case let .success(zCommerceUI) = result {
                self.zCommerceUI = zCommerceUI
            }
        }
    }
}
```

# Photo Library permission

To display "Save order details" button on the order confirmation screen,
add the following `key/value` in `Info.plist` file of the host app:

- **key**: `NSPhotoLibraryUsageDescription`
- **value**: _`localized text for the purpose of requesting the access to the user's photos library`_

Example:

```xml
    <key>NSPhotoLibraryUsageDescription</key>
    <string>Saving the order details image in your photos app</string>
```

[[https://github.com/zalando-incubator/zalando-commerce-ios/blob/master/wiki/integration/save-order-details.png]]
