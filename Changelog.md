[v1.7.0](https://github.com/Ometria/ometria.ios_sdk/releases/tag/v1.7.0)

_Nov 27th - 2024_

* add store identifier capabilities

[v1.5.1](https://github.com/Ometria/ometria.ios_sdk/releases/tag/v1.5.1)

_Feb 19th - 2024_

* update NotificationServiceExtension functionality
* expose NotificationServiceExtension functionality to ReactNative
* refactor NotificationHandler to remove coupling with UNNotificationCenter related objects


[v1.5.0](https://github.com/Ometria/ometria.ios_sdk/releases/tag/v1.5.0)

_Nov 17th - 2023_

* add functionality to track push notifications received in background


[v1.4.0](https://github.com/Ometria/ometria.ios_sdk/releases/tag/v1.4.0)

_May 17th - 2023_

* Refactored components to enable unit testing
* Added reinitialization support


[v1.3.0](https://github.com/Ometria/ometria.ios_sdk/releases/tag/v1.3.0)

_Nov 16th - 2022_

* Added id property to OmetriaBasket
* Added variantId property to OmetriaBasketItem
* Deprecated wishlist events
* Updated README.md


[v1.2.3](https://github.com/Ometria/ometria.ios_sdk/releases/tag/v1.2.3)

_July 4th - 2022_

* Added ability to recognize and open urls that contain spaces when interacting with push notifications
* Added method to integrate Ometria SDK without using swizzling. Please consult [documentation](https://github.com/Ometria/ometria.ios_sdk#remove-swizzling) for more info.
* Updated README.md


[v1.2.2](https://github.com/Ometria/ometria.ios_sdk/releases/tag/v1.2.2)

_February 8th - 2022_

* Added functionality to allow React Native to communicate the exact version of the SDK when flushing events
* Added support for Firebase v8.x
* Updated README.md


[v1.2.1](https://github.com/Ometria/ometria.ios_sdk/releases/tag/v1.2.1)

_October 12th - 2021_

* Added functionality to expose content received in push notifications from Ometria
* Updated sample application with new functionality of the SDK
* Updated README.md


[v1.2.0](https://github.com/Ometria/ometria.ios_sdk/releases/tag/v1.2.0)

_August 20th - 2021_
* Removed automatic screen tracking
* Added universal link processing functionality. This allows developers to retrieve the last redirect from an advertising URL, and makes it possible to implement functionality that takes the user to a screen that’s representative to that particular URL from their web domain.
* Updated code in order to remove some warnings
* Updated README.md with a guide for implementing Universal Link Handling.