# cleanish-clock

[![iOS CI](https://github.com/joshmcarthur/cleanish-clock/actions/workflows/ios-ci.yml/badge.svg)](https://github.com/joshmcarthur/cleanish-clock/actions/workflows/ios-ci.yml)

A clean, no-nonsense clock widget for iOS inspired by the Android launcher clock widget

### Light mode:

![Cleanish Clock widget on iPhone 15 simulator, light mode](https://github.com/joshmcarthur/cleanish-clock/raw/main/screenshots/light.png)

![Cleanish Clock small widget on iPhone 15 simulator, light mode](https://github.com/joshmcarthur/cleanish-clock/raw/main/screenshots/light-small.png)

### Dark mode:

![Cleanish Clock widget on iPhone 15 simulator, dark mode](https://github.com/joshmcarthur/cleanish-clock/raw/main/screenshots/dark.png)

![Cleanish Clock small widget on iPhone 15 simulator, dark mode](https://github.com/joshmcarthur/cleanish-clock/raw/main/screenshots/dark-small.png)

### Standby mode (iOS 17.0+)

![Cleanish Clock on iPhone 15 simulator, standby mode](https://github.com/joshmcarthur/cleanish-clock/raw/main/screenshots/standby.png)

### FAQ

#### Does this support StandBy mode?

Yes! In standby mode, the 'small' widget will be upscaled to occupy approximately 50% of the horizontal screen width. To use StandBy mode, your iPhone must be oriented horizontally and charging.

#### Why isn't this on the App Store?

Apple's App Store Review Guidelines have a [Minimum Functionality requirement](https://developer.apple.com/app-store/review/guidelines/#4.2):

> If your app is not particularly useful, unique, or “app-like,” it doesn’t belong on the App Store.

Unfortunately, clocks are well within this "unique" definition, even though the widget itself is fairly unique within the space. I have no interest in trying to add enough features to the application to try and convince Apple that this app fulfils a niche within the App Store, because it doesn't. Instead, I'm aiming to offer a minimal and nice widget to tell me the time. That's it.

#### How do I get this?

The simplest approach is to build and run from Xcode on your own device. Xcode handles signing automatically — no provisioning profiles, GitHub secrets, or UDID lists required.

1. Clone the repo: `git clone git://github.com/joshmcarthur/cleanish-clock.git`
2. Open the project: `open 'Cleanish Clock.xcodeproj'`
3. Sign in to your Apple account in Xcode (Settings → Accounts)
4. Plug in your iPhone or iPad — Xcode registers it for development automatically
5. Select your device from the scheme dropdown and press Run (▶)

You can also choose a simulator if you just want to try it out without a physical device.

The app stays installed until your development certificate expires (typically about one year with a paid Apple Developer account). When that happens, just plug in your phone and run from Xcode again.

#### How do I make the background transparent?

You can't - this isn't allowed by iOS to make widgets obviously not part of the OS. There are fancy things that can be done by snapshotting the background and cropping it to the widget, but that feels heavy for this.

#### How do I get the dark version of this?

Enable dark mode on your device (Settings -> Appearance)

#### How do I change the font, colours or time/date format?

You can't - at the moment. I've made some opinionated choices about how this displays. I may add an option to change the background and foreground colours based on the Material Design palette, and possibly to switch between 12 and 24 hour time formats.

### CI

Pushes and pull requests to `main` run an unsigned compile check via [GitHub Actions](.github/workflows/ios-ci.yml). This verifies the project still builds; it does not produce an installable IPA.
