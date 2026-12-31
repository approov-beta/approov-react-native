# Approov Package for React Native

> **Beta.** This package is pre-release code. Do not use it in a production app before you speak to Approov.

![React Native](https://img.shields.io/badge/React%20Native-0.82%2B-61DAFB?logo=react&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-SDK%2055%2B-000020?logo=expo&logoColor=white)
![Android](https://img.shields.io/badge/Android-minSdk%2023-3DDC84?logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-15%2B-000000?logo=apple&logoColor=white)
![Approov SDK](https://img.shields.io/badge/Approov%20SDK-3.7.0-0A66C2)
![Message Signing](https://img.shields.io/badge/Message%20Signing-RFC%209421-1f6feb)

This package is the client API of Approov for React Native apps. After you initialize it with your Approov config string, each request that your app sends to a protected domain carries an Approov token. A protected domain is an API domain that you added to [Approov](https://www.approov.io). The token is proof of attestation, and your backend verifies it. A valid token shows that the request came from a genuine, unmodified copy of your app.

The package also signs each request that carries a token, and validates the connection to each protected domain. It validates the connection against the Managed Trust Roots Approov maintains for your account, or against the certificate public keys configured for the domain.

On each platform, the package uses a universal Approov package that does the protection natively: `io.approov:service.android` on Android and `approov-service-ios` on iOS. This package is different from `@approov/approov-service-react-native` (3.5.x). Never install the two packages in the same app.

## BEFORE YOU START

You need:

- React Native 0.82 or later. The package supports only the New Architecture. An app on an earlier React Native stays on `@approov/approov-service-react-native` 3.5.x until it upgrades.
- Expo SDK 55 or later, when the app uses Expo. Expo is optional.
- Android 6.0 (API 23) or later, and Android Gradle Plugin 8.6 or later.
- iOS 15 or later, Xcode 16 or later, and CocoaPods.
- an Approov account, and its [config string](#initializing)
- your API domains [added to Approov](https://approov.io/docs/latest/approov-usage-documentation/#managing-api-domains)

Then do these steps:

1. [Add the dependency](#adding-the-dependency).
2. [Initialize](#initializing) the package with your config string.
3. [Make your requests](#making-requests) as you do now.
4. [Look in the debug log](ADVANCED.md#diagnostics) to see the result of each token fetch.
5. [Register your app and verify tokens on your backend](#next-steps). Until your backend verifies the token, your API is not protected.

Optional features are in [ADVANCED.md](ADVANCED.md). Each method is in [REFERENCE.md](REFERENCE.md).

## ADDING THE DEPENDENCY

```sh
npm install @approov/approov-react-native
```

The package has no runtime dependencies of its own. It brings the universal Approov package for each platform, and with it the Approov SDK.

**Expo.** Add the config plugin with your config string and run `npx expo prebuild`. The plugin adds these items to the generated projects:

- the universal Android library and its Gradle plugin
- the universal iOS pod
- the network permissions
- an `approov.config` (your own, or one generated from your config string)

The plugin also initializes Approov natively from the `approov.config`. Each option is in [plugin/README.md](plugin/README.md).

```json
{
  "expo": {
    "plugins": [
      ["@approov/approov-react-native", { "configString": "<your-approov-config-string>" }]
    ]
  }
}
```

**React Native without Expo.** Make the changes that the plugin makes yourself:

1. Add the repository `https://maven.approov.io` to `buildscript` and to `allprojects` in `android/build.gradle`. The Approov packages are not on Maven Central.
2. Apply the `io.approov.gradle` Gradle plugin in `android/app/build.gradle`.
3. Declare `io.approov:service.android` and exclude the `com.squareup.okhttp3` group, so that the app keeps the OkHttp of React Native.
4. Add the `INTERNET` and `ACCESS_NETWORK_STATE` permissions.
5. Add the `approov-ios-sdk` and `approov-service-ios` pods to the `Podfile`.
6. Run `pod install`.

The exact lines are in [what the plugin changes](plugin/README.md#what-the-plugin-changes). On Android, the Gradle plugin protects the networking of React Native. Thus you must apply it in the app module.

## INITIALIZING

Initialize once, as early as possible, before the app makes protected requests:

```ts
import { ApproovService } from '@approov/approov-react-native';

// your Approov config string, from your onboarding email or "approov sdk -getConfigString"
await ApproovService.initialize('<your-approov-config-string>');
// then configure, for example:
// await ApproovService.setTokenHeader('Authorization', 'Bearer ');
```

The package sends a request made before `initialize` without Approov protection. If the config string is damaged, `initialize` rejects with an `ApproovError` of type `initialization`. [Handling a failed initialize](ADVANCED.md#handling-a-failed-initialize) shows how the app can log the error and continue.

The config string is in your onboarding email, and `approov sdk -getConfigString` also gives it. It is the same for each app in your account, and it is not a secret.

### From a bundled approov.config

With Expo, the config plugin writes an `approov.config` file and initializes Approov natively from it, before React Native starts. Thus the settings in the file apply from the first request, also to expo-updates and the other native requests at startup. In JavaScript, call `await ApproovService.initialize()` with no arguments. This call reads the same file, resolves immediately and keeps the configuration.

Without Expo, you can bundle an `approov.config` in the app yourself and call `initialize()` with no arguments. The call reads the config string, the comment and the settings from the file. It rejects with an `ApproovError` of type `initialization` when the file is missing or not valid. The keys are in [REFERENCE.md](REFERENCE.md#approovconfig).

## MAKING REQUESTS

You do not need a network object or a special call. Make requests as you do now:

```ts
const response = await fetch('https://api.example.com/v1/items');
```

On both platforms, the package covers the React Native `fetch` and `XMLHttpRequest`, Expo `fetch`, react-native-nitro-fetch, and libraries built on them. [What is covered](ADVANCED.md#what-is-covered) lists the exceptions, for example WebSocket.

A request to a protected domain goes over a validated connection. When the token fetch succeeds, the request carries these items:

- the Approov token, in the `Approov-Token` header
- the install signature and the account signature, in the `Signature` and `Signature-Input` headers
- the result of the token fetch, in the `Approov-Status` header
- the trace ID, in the `Approov-TraceID` header, when the SDK gives one
- your [secure strings](ADVANCED.md#secure-strings), if you use them

By default, when the token fetch fails, the request still goes out with only the `Approov-Status` header, and your backend decides. The package sends requests to all other domains unchanged. [What each request carries](ADVANCED.md#what-each-request-carries) has the details.

## CUSTOMIZING THE BEHAVIOUR

The defaults are ready to use. [ADVANCED.md](ADVANCED.md) explains how to change them:

- [What happens by default](ADVANCED.md#what-happens-by-default), and [service mutators](ADVANCED.md#service-mutators), which let the app fail a request when its token fetch fails
- [Message signing](ADVANCED.md#message-signing), which is on with both signatures
- [Header names](ADVANCED.md#header-names), [token binding](ADVANCED.md#token-binding), [secure strings](ADVANCED.md#secure-strings) and [excluded URLs](ADVANCED.md#excluding-urls)
- [Over-the-air updates](ADVANCED.md#over-the-air-updates), [development builds](ADVANCED.md#development-builds-and-development-servers) and [testing with Jest](ADVANCED.md#testing-with-jest)
- [Diagnostics](ADVANCED.md#diagnostics), which show the result of each token fetch in the log

The Expo config plugin has its own guide in [plugin/README.md](plugin/README.md).

## NEXT STEPS

1. [Register your app](https://approov.io/docs/latest/approov-usage-documentation/#registering-apps), so that your release builds pass attestation.
2. Make your backend verify the Approov token and the message signatures. Use the [Approov documentation](https://approov.io/docs/latest/approov-usage-documentation/#approov-tokens). This is the step that protects your API.

## UPGRADING FROM 3.5.x

This is a new package, not a new version of `@approov/approov-service-react-native`. Remove the 3.5.x package first. The build fails while both packages are present. Each change is in the [changelog](CHANGELOG.md). Test your app and backend together before you ship.

### Code changes

- The package now protects the React Native `fetch`. Thus `fetchWithApproov` is removed.
- By default, each request goes out and your backend decides. To fail a request in the app when its token fetch fails, call `setServiceMutator('CLOSE_FAILURE')`.
- Message signing is on by default, with both signatures. `disableMessageSigning()` turns it off.
- `initialize()` and the native initialization of the config plugin read a bundled `approov.config` again. The file is now a JSON object that can also carry settings. A one-line 3.5.x file with the config string continues to work.
- The package does not read `approov.props` or `approov.plist`. Put their keys in `approov.config`. The package writes a warning while one of these files is still in the app ([details](ADVANCED.md#do-not-combine-with-the-35x-package)).
- `getMessageSignature` is deprecated. Use `getAccountMessageSignature`.

## LICENSE

This package is licensed under the [MIT License](LICENSE). It uses the Approov SDK, which is proprietary software of Approov Ltd and is not covered by the MIT License. See [NOTICE](NOTICE).
