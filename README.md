# cleanish-clock

[![iOS CI](https://github.com/joshmcarthur/cleanish-clock/actions/workflows/ios-ci.yml/badge.svg)](https://github.com/joshmcarthur/cleanish-clock/actions/workflows/ios-ci.yml)
[![iOS Release](https://github.com/joshmcarthur/cleanish-clock/actions/workflows/ios-release.yml/badge.svg)](https://github.com/joshmcarthur/cleanish-clock/actions/workflows/ios-release.yml)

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

You have two options:

**Option A: Download a prebuilt release (small group)**

1. Ask the maintainer to register your device UDID (see below).
2. Go to [GitHub Releases](https://github.com/joshmcarthur/cleanish-clock/releases) and download the IPA that matches your device registration:
   - **`CleanishClock-adhoc.ipa`** — for the small group (recommended)
   - **`CleanishClock-development.ipa`** — fallback for devices registered for development
3. Install it on your iPhone using one of the methods in [Installing the IPA](#installing-the-ipa).
4. On first launch, trust the developer profile under Settings → General → VPN & Device Management.

Both builds last until their provisioning profile expires (typically about one year), after which a new release must be installed. If one variant fails to install, try the other — your device may only be registered in one profile type.

**Option B: Build from source in Xcode**

1. Clone the repo: `git clone git://github.com/joshmcarthur/cleanish-clock.git`
2. Open the project: `open 'Cleanish Clock.xcodeproj'`
3. Plug in your iPhone or iPad, and Xcode will set up this device for development (if not already done)
4. Choose your device from the dropdown and hit the 'Play' icon to build and run. You can also choose a simulator if you don't have a device, or want to try it out on a simulator first.

#### What is the release artifact?

Each release includes two signed **`.ipa` files** (iOS App Store Packages). Each is a zip archive containing the compiled app and widget extension, built from the same source but signed differently:

| File | Signing | Best for |
|------|---------|----------|
| `CleanishClock-adhoc.ipa` | Ad Hoc (Apple Distribution) | Small group distribution — devices registered in the Ad Hoc profiles |
| `CleanishClock-development.ipa` | Development (Apple Development) | Fallback — devices registered for development (e.g. via Xcode) |

This is not an App Store build. Each IPA only installs on iPhones and iPads whose UDIDs are registered in the matching provisioning profiles. The files are attached to each GitHub Release (for example `v1`) and do not expire after 90 days like GitHub Actions workflow artifacts do.

#### How do I register my device?

Send your device UDID to the maintainer. Ways to find it:

- Connect the device to a Mac, open Finder, select the device, and click the text under the device name until the UDID appears.
- On the device: install a UDID helper app, or use Apple Configurator.

The maintainer adds the UDID in the [Apple Developer portal](https://developer.apple.com/account/resources/devices/list), then regenerates both the Ad Hoc and Development provisioning profiles and triggers a new release.

#### Installing the IPA

iOS cannot install an IPA directly from Safari like an Android APK. Use one of these methods:

- **Apple Configurator** (Mac + USB cable): drag the IPA onto the device.
- **Sideloadly** or **AltStore**: install from a Mac or PC over USB or Wi-Fi.
- **Xcode**: Window → Devices and Simulators → select device → click + under Installed Apps.

#### How do I make the background transparent?

You can't - this isn't allowed by iOS to make widgets obviously not part of the OS. There are fancy things that can be done by snapshotting the background and cropping it to the widget, but that feels heavy for this.

#### How do I get the dark version of this?

Enable dark mode on your device (Settings -> Appearance)

#### How do I change the font, colours or time/date format?

You can't - at the moment. I've made some opinionated choices about how this displays. I may add an option to change the background and foreground colours based on the Material Design palette, and possibly to switch between 12 and 24 hour time formats.

### Maintainer: releasing a build

1. Bump `CFBundleVersion` in `Cleanish Clock/Info.plist`.
2. Commit and push to `main`.
3. Run `./tag-release.sh` to create and push a tag like `v2`.
4. The [iOS Release workflow](.github/workflows/ios-release.yml) builds both IPAs and attaches them to the GitHub Release.

You can also trigger a rebuild manually from the Actions tab using **workflow_dispatch**.

### Maintainer: one-time signing setup

Create these in the [Apple Developer portal](https://developer.apple.com/account):

| Item | Details |
|------|---------|
| Development certificate | Create an **Apple Development** certificate and export it as `.p12` |
| Distribution certificate | Create an **Apple Distribution** certificate and export it as `.p12` |
| App Development profile | Bundle ID `com.joshmcarthur.cleanishclock`, profile name **Cleanish Clock Development** |
| Widget Development profile | Bundle ID `com.joshmcarthur.cleanishclock.clock-widget`, profile name **Cleanish Clock Widget Development** |
| App Ad Hoc profile | Bundle ID `com.joshmcarthur.cleanishclock`, profile name **Cleanish Clock Ad Hoc** |
| Widget Ad Hoc profile | Bundle ID `com.joshmcarthur.cleanishclock.clock-widget`, profile name **Cleanish Clock Widget Ad Hoc** |

Profile names must match [`ExportOptions-development.plist`](ExportOptions-development.plist) and [`ExportOptions-adhoc.plist`](ExportOptions-adhoc.plist) exactly. Add every group member's device UDID to all four profiles before downloading them.

Add these GitHub repository secrets (Settings → Secrets and variables → Actions):

| Secret | Value |
|--------|-------|
| `DEVELOPMENT_CERTIFICATE_BASE64` | `base64 -i development_certificate.p12` |
| `DISTRIBUTION_CERTIFICATE_BASE64` | `base64 -i distribution_certificate.p12` |
| `P12_PASSWORD` | Password used when exporting the `.p12` files |
| `KEYCHAIN_PASSWORD` | Any strong random string for the ephemeral CI keychain |
| `PROVISIONING_PROFILE_APP_DEVELOPMENT_BASE64` | `base64 -i CleanishClock-Development.mobileprovision` |
| `PROVISIONING_PROFILE_WIDGET_DEVELOPMENT_BASE64` | `base64 -i CleanishClockWidget-Development.mobileprovision` |
| `PROVISIONING_PROFILE_APP_ADHOC_BASE64` | `base64 -i CleanishClock-AdHoc.mobileprovision` |
| `PROVISIONING_PROFILE_WIDGET_ADHOC_BASE64` | `base64 -i CleanishClockWidget-AdHoc.mobileprovision` |

When adding a new device, update all four profiles in the developer portal, re-download them, update the GitHub secrets, and cut a new release.
