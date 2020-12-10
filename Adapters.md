This page describes the Akurateco Android SDK adapters.

## Adapters

Adapter maps the raw Payment Platform API Action to the native Android SDK method.

All of the adapters listed in the AkuratecoSDK class as the inner object.

For example, to acquire the SALE adapter, call the following function:

```kotlin
AkuratecoSDK.Adapter.SALE
```

The acquiring of each Adapter will check the AkuratecoSDK initialization status.

The `AkuratecoSdkIsNotInitializedException` will be thrown in case of failed initialization.

This is the list of all possible Akurateco Android SDK Adapters:

| Adapter | Description |
|-|-|
| [`AkuratecoSDK.Adapter.SALE`](https://github.com/akurateco/akurateco-android-sdk/wiki/SALE) | Creates SALE or AUTH transaction |
| [`AkuratecoSDK.Adapter.CAPTURE`](https://github.com/akurateco/akurateco-android-sdk/wiki/CAPTURE) | Creates CAPTURE transaction |
| [`AkuratecoSDK.Adapter.CREDITVOID`](https://github.com/akurateco/akurateco-android-sdk/wiki/CREDITVOID) | Creates REVERSAL or REFUND transaction |
| [`AkuratecoSDK.Adapter.GET_TRANS_STATUS`](https://github.com/akurateco/akurateco-android-sdk/wiki/GET_TRANS_STATUS) | Gets status of the transaction in Payment Platform |
| [`AkuratecoSDK.Adapter.GET_TRANS_DETAILS`](https://github.com/akurateco/akurateco-android-sdk/wiki/GET_TRANS_DETAILS) | Gets details of the order from Payment platform |
| [`AkuratecoSDK.Adapter.RECURRING_SALE`](https://github.com/akurateco/akurateco-android-sdk/wiki/RECURRING_SALE) | Creates SALE or AUTH transaction using previously used cardholder data |

#### [Go to Models](https://github.com/akurateco/akurateco-android-sdk/wiki/Models)