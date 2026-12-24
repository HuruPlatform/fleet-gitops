# ISO 27001:2022 controls on phones

Which Annex A controls the Android and iPhone settings in this repo support. ISO 27001
doesn't prescribe exact settings, so the values are Huru's own choice.
These settings are technical evidence. They don't replace the written policy, risk
assessment and records that an auditor also asks for.

Android files are in `lib/android/configuration-profiles/`. iPhone files are in
`lib/ios/configuration-profiles/`, except the passcode, which is in `lib/ios/commands/`.

| Annex A control | Android | iPhone |
|---|---|---|
| 7.7 Clear desk and clear screen | `lock-screen-timeout`: locks after 5 minutes. `lock-screen-privacy`: hides the content of work notifications while locked | `install-passcode.xml`: locks after 5 minutes. `ios-restrictions`: no notification history, Today view or Control Center while locked |
| 8.1 User endpoint devices | All profiles below | All profiles below |
| 8.5 Secure authentication | `password-policy`: a PIN of at least 4 digits, no repeats or sequences. `lock-screen-privacy`: no unlocking by trusted place or device. `require-company-account` and `disable-adding-google-work-accounts`: company Google Workspace accounts only | `install-passcode.xml`: at least 6 digits, no simple codes such as 123456 |
| 8.7 Protection against malware | `app-install-protection`: Google Play only, Play Protect always on | `ios-restrictions`: no apps from unknown company developers, Safari fraud warnings on |
| 8.8 Technical vulnerabilities | `minimum-android-version`: Android 14 or later | Fleet lists each iPhone's iOS version. Fleet Free can't enforce one |
| 8.10 Information deletion | Turning off MDM for the phone in Fleet deletes the work profile | Turning off MDM for the phone in Fleet removes the managed apps and their data |
| 8.12 Data leakage prevention | `disable-cross-profile-sharing`, `disable-screen-capture`, `disable-assistant-screen-access` | `ios-work-data`: no copying, sharing, AirDrop or iCloud from work apps to personal ones. `ios-managed-domains`: Safari downloads from `huru.co` open only in work apps |
| 8.24 Use of cryptography | Part of Android itself on current phones; no profile sets it | The passcode turns on data protection. `ios-restrictions`: encrypted backups only, no untrusted certificates |

The Android data controls protect what is inside the work profile. Apps installed on the
personal side are not covered: see [Android](../README.md#android).

## Evidence for an audit

- **What is required:** this repo. Its git history shows who changed what, and when.
- **What is installed:** Fleet > **Hosts** > the phone > **OS settings** shows each profile
  as verified, pending or failed.
- **iPhone passcode:** it is sent by command, so it is not in **OS settings**. The command
  and its result are listed by `fleetctl get mdm-commands --host=<serial>`.
- **Review:** check the minimum Android version once a year, when Google stops patching an
  old version.
