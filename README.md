# Dixa Messenger iOS SDK: CocoaPods specs

This repository is the CocoaPods catalogue for `DixaMessengerKit`, the Dixa Messenger iOS SDK.
CocoaPods' central catalogue (trunk) stopped taking new versions on 2 December 2026, so new versions of the SDK are published here.

We recommend installing the SDK with Swift Package Manager. See the [installation guide](https://docs.dixa.io/docs/dixamessenger/ios/installation).

## Installing with CocoaPods

Add both sources at the top of your `Podfile`, ours first:

```ruby
source 'https://github.com/dixahq/cocoapods-specs.git'
source 'https://cdn.cocoapods.org/'

pod 'DixaMessengerKit', '~> 2.3'
```

Then run `pod install`. If CocoaPods doesn't find a new version, run `pod repo update` first.

Versions released before 2 December 2026 keep installing from CocoaPods trunk.

## About this repository

New versions are added automatically by our release pipeline. For installation problems, see the [installation guide](https://docs.dixa.io/docs/dixamessenger/ios/installation) or contact [Dixa support](https://support.dixa.help).
