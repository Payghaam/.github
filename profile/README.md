# Payghaam

Multi-channel customer engagement platform — push, email, and SMS, with
event-driven journeys and campaign analytics. Identify users, segment them,
send campaigns, and track delivery/engagement (delivered, opened, clicked)
end to end.

**[api.payghaam.com](https://api.payghaam.com)** · support@payghaam.com

## SDKs

Every SDK below wraps a canonical native implementation, so push delivery,
retries, and the offline queue behave the same on every platform — push is
native (**APNs directly on iOS, FCM on Android**), not a JS/Dart polyfill.

| Repo | Platform | Package |
| --- | --- | --- |
| [payghaam-android](https://github.com/Payghaam/payghaam-android) | Android (Kotlin) | Maven Central — `com.payghaam:payghaam` |
| [payghaam-ios](https://github.com/Payghaam/payghaam-ios) | iOS (Swift) | CocoaPods `Payghaam` / Swift Package Manager |
| [payghaam-flutter](https://github.com/Payghaam/payghaam-flutter) | Flutter | pub.dev — [`payghaam_flutter`](https://pub.dev/packages/payghaam_flutter) |
| [payghaam-react-native](https://github.com/Payghaam/payghaam-react-native) | React Native | npm — `@payghaam/react-native` |

The Flutter and React Native SDKs are thin wrappers: identify/tags/events/push
all delegate to the native Android or iOS SDK under the hood, with a
JS-or-Dart HTTP fallback only where no native module is available (web,
desktop).

## What you get

- User identify, tags, and channel subscriptions (push, email, SMS)
- Custom event tracking
- Delivery + engagement receipts — `delivered`, `opened`, `clicked` — including
  while the app is terminated (via a Notification Service Extension on iOS,
  an FCM service on Android)
- An offline queue that retries automatically once the device is back online
- Deep-link handling for notification taps

## Getting started

1. Create a project and an SDK-type API key in the Payghaam dashboard.
2. Install the SDK for your platform — see the table above, or that repo's
   README for the full integration guide (push setup, deep links,
   troubleshooting).
3. `initialize()` with your project's `apiKey` and `baseUrl`, then `login()`
   once you know who the user is.

## License

MIT, unless a repo states otherwise.
