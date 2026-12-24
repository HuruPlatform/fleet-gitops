# Huru Fleet GitOps

Device configuration for Huru's Fleet server (`https://fleet.shared.huru.co`),
managed as code. Huru runs **Fleet Free (open source)**, so there are no
teams/fleets: everything in `default.yml` applies to every enrolled host.

- Pull request: GitHub Actions runs `fleetctl gitops --dry-run` only.
- Merge to `main`: GitHub Actions applies the configuration to Fleet.

Reference: [Fleet GitOps YAML docs](https://fleetdm.com/docs/configuration/yaml-files).

## Layout

```
default.yml                    # the one config file: lists everything that is deployed
gitops.sh                      # runs fleetctl gitops (dry run, then real run)
lib/                           # same folder tree as Fleet's it-and-security/lib
  all/                         # agent-options, labels, reports, scripts for every OS
  macos/                       # configuration-profiles, policies, reports, scripts, ...
  windows/                     # policies, reports, scripts, ...
  linux/                       # policies, reports, scripts, ...
  android/                     # configuration-profiles
  ios/                         # configuration-profiles, commands (work apps, passcode)
  ipados/                      # reference only
archive/                       # files that are NOT deployed (see archive/README.md)
fleets/                        # Fleet's team files, reference only (Premium)
docs/cis/                      # CIS remediation notes (not read by Fleet)
docs/iso-27001-phones.md       # ISO 27001 controls covered on Android and iPhone
docs/fleet-reference-files.md  # which Fleet files are here but not deployed, and why
```

**Only files listed in `default.yml` are deployed.** `lib/` and `fleets/` also
contain every file from Fleet's own repo at the same path, copied unmodified as
reference. They are not applied: most need Fleet Premium or are built for Fleet's
own company tools. Where Huru changed a file, Huru's version is kept.
[docs/fleet-reference-files.md](docs/fleet-reference-files.md) lists each one
and why it is off. To sync with Fleet later, diff those paths against Fleet's
`main`.

`fleets/` is Fleet's team config (Premium). `gitops.sh` never reads it, and the
files reference Fleet's own `$DOGFOOD_*` variables, so don't apply them as-is.

## Rollout

Everything below went live on 2026-12-24. `default.yml` marks each block with its phase.

| Phase | What |
|---|---|
| 1 | The existing Huru configuration in the new layout: 632 policies, 24 macOS profiles, 16 scripts |
| 2, macOS | 9 policies, 7 reports, 1 label, 7 scripts |
| 2, Linux | 7 policies, 2 reports, 4 labels, 4 scripts |
| 2, Windows | 62 policies (53 from CIS v5.0.1), 33 corrected queries, 4 reports, 3 labels, 5 scripts |
| 2, every platform | 6 reports |
| Android | 11 profiles: see [Android](#android) |
| iPhone and iPad | 3 profiles, plus work apps and a passcode sent by command: see [iPhone and iPad](#iphone-and-ipad) |

The 33 corrected Windows queries gave wrong results before. For example, the checks for
IIS, FTP and SSH Server looked up a registry key that never exists, so they passed on
every PC. PCs that start failing them were already out of line.

## iPhone and iPad

Fleet's pass/fail policies, reports and scripts don't run on iPhones or iPads. They are
managed with configuration profiles.

**Fleet Free can't target profiles.** Everything under `apple_settings:` in `default.yml`
is sent to every Mac, iPhone and iPad. What happens next depends on the profile:

- Two are commented out in `default.yml` for now (2026-12-24), because iPhones refuse them
  and show them as **Failed**. This turns them off on Macs too:
  - `password.mobileconfig` holds the Mac password and screen lock rules. It is marked
    Mac-only (`TargetDeviceType` `5`), so its 10-wrong-passwords limit, which would erase an
    iPhone, never reaches one. **Keep that marker** when turning it back on.
  - `crowdstrike-notification.mobileconfig` only installs on supervised iPhones.
- `crowdstrike-web-filter.mobileconfig` has a `ContentFilterUUID` so that iPhones accept it.
  Macs ignore that key, and on an iPhone the filter covers no apps.
- The rest install. Most do nothing on an iPhone, but these do:

| Mac profile | Effect on an iPhone |
|---|---|
| `misc.mobileconfig` | Blocks screenshots, Siri and unlocking with Apple Watch |
| `cis26-restrictions.mobileconfig` | Blocks ChatGPT and similar add-ons |
| `enable-doh.mobileconfig` | Sends DNS lookups through Cloudflare |

`lib/ios/configuration-profiles/ios-restrictions.mobileconfig` adds settings that Apple
supports only on iOS and iPadOS, so Macs ignore them: encrypted backups, no untrusted
certificates, Safari fraud warnings, Apple Watch wrist detection, a private lock screen
(no notification history, Today view or Control Center), no apps from unknown company
developers and a pairing code for AirPlay.

### Separating work and personal apps

iPhones have no separate work side. Apple marks single apps as *managed* (work), and
`ios-work-data.mobileconfig` stops files, copied text and AirDrop moving between managed
and personal apps, and keeps managed apps out of iCloud. It does nothing until the work
apps are managed.

Fleet's own app installs need Premium, but Fleet Free can send Apple's install command.
Run this once for each new iPhone to send all seven work apps and the passcode rule:

```bash
for f in lib/ios/commands/install-*.xml; do fleetctl mdm run-command --payload="$f" --hosts="IPHONE-SERIAL"; done
```

- Tested on 2026-12-24 on one iPhone (iOS 27.2.1): all seven apps were reported as
  `Managed`, and copying from Slack to Notes was blocked.
- The user has to accept the prompt and be signed in to the App Store. If they already have
  the app, they are asked to let the company manage it.
- An app is either work or personal. A personal account inside a managed Gmail app counts
  as work, so personal mail belongs in another app.
- Managed apps and their data are removed when the iPhone leaves Fleet.
- `ios-managed-domains.mobileconfig` lists the company web domains (`huru.co` and its
  subdomains). Files downloaded from them in Safari count as work files, so they open only
  in managed apps. It doesn't sort accounts inside an app. Don't add shared sites such as
  `drive.google.com`: they would catch personal files too.
- New iPhones don't get the apps by themselves.

### iPhone passcode

`lib/ios/commands/install-passcode.xml` requires at least 6 digits, refuses simple codes and
locks the screen after 5 minutes. It never erases the phone. It is sent by command because
a profile in `default.yml` would show as Failed on every Mac. `passcode.mobileconfig` next
to it is the readable version. After changing it, rebuild the command's `Payload` with
`base64 -i lib/ios/commands/passcode.mobileconfig`.

Don't add `TargetDeviceType` `5` to a Mac profile unless it could harm an iPhone: iPhones
ignore settings they don't know, but show a marked profile as Failed.

Before adding another iOS setting, check in
[Apple's list](https://github.com/apple/device-management/tree/release/mdm/profiles) that
macOS is `n/a` for it. Per-platform targeting needs Fleet Premium.

## Android

Fleet's pass/fail policies, reports and scripts don't run on Android. Android is managed
with configuration profiles instead, which enforce settings on the device.

| File in `lib/android/configuration-profiles/` | What it does |
|---|---|
| `password-policy.json` | The phone needs a screen lock: a PIN of at least 4 digits without repeats (4444) or sequences (1234), or a password of at least 4 characters. A pattern isn't enough |
| `app-install-protection.json` | Blocks apps from outside Google Play and keeps Play Protect on |
| `disable-screen-capture.json` | Blocks screenshots and screen recording, as on Macs and Windows |
| `disable-cross-profile-sharing.json` | Stops work data being copied or shared to personal apps |
| `lock-screen-timeout.json` | Locks the phone after 5 minutes without use |
| `lock-screen-privacy.json` | Hides the content of work notifications while locked, and stops trusted places or devices keeping the phone unlocked |
| `disable-assistant-screen-access.json` | Stops assistant apps reading the work screen. Shows as Failed below Android 15 |
| `minimum-android-version.json` | Needs Android 14, the oldest version Google still patches |
| `require-company-account.json` | The work profile must be signed in with an account from the company's Google Workspace. Google removes any other account used for that sign-in and asks again |
| `disable-adding-google-work-accounts.json` | People can't add or remove Google accounts in the work profile, so only the company account stays there |
| `compliance-grace-periods.json` | How long a phone has to meet the Android version and company account rules before its work profile is blocked, then deleted. Keep it as long as either is in use |

[docs/iso-27001-phones.md](docs/iso-27001-phones.md) maps these to ISO 27001 controls.

**A phone that doesn't meet a rule loses its work profile.** The personal side is never
touched.

| Rule not met | Work profile blocked | Work profile deleted |
|---|---|---|
| Password policy (Google's default) | At once | After 10 days |
| Company Google account | After 3 days | After 30 days |
| Android 14 or later | After 7 days | After 30 days |

**If a phone can't sign in with its company account,** comment out
`disable-adding-google-work-accounts.json` in `default.yml` and apply. Google doesn't say
whether that rule blocks the sign-in, so test it with one new phone before enrolling more.

They need Android MDM (Fleet > **Settings > Integrations > MDM**), which is on. If it is
ever turned off, every apply fails until the `android_settings:` block in `default.yml`
is commented out.

On Fleet Free these apply to every enrolled Android device, personal phones included.

**Google Play apps need Fleet Premium.** Slack, Gmail, Jira and the other work apps are
listed under `software:` in `default.yml`, but Fleet Free ignores that block, and it also
rejects profiles that set `applications` or `playStoreMode`. When no Play Store mode is
set, Google allows only the apps named in the policy, so on Fleet Free the Play Store in
the work profile doesn't offer them. Confirmed on the first test phones on 2026-12-24.
Google Admin can't do it either: it has no Android app controls while Fleet is the
Android provider.

Android stays in Fleet Free anyway (decided 2026-12-24), so people install work apps on
the personal side of the phone:

1. Open the **Personal** tab in the app list, then the Play Store without the briefcase.
2. If it shows only Fleet, tap the profile picture and switch to a personal Google account.
3. Install Slack, Jira and the others as usual.

Fleet plans to fix this on Fleet Free: people would be able to install any Google Play app
in the work profile ([fleetdm/fleet#56322](https://github.com/fleetdm/fleet/issues/56322),
planned for 5.5.0 as of 2026-12-24). Check it at each Fleet upgrade.

Apps installed this way are outside the work profile, so the screenshot and data-sharing
profiles above don't cover them, and Fleet can't add, block or remove them.

`password-policy` shows as **Failed** with `USER_ACTION` until the phone's owner sets a
screen lock that meets it. Until then, work apps are blocked.

These are also in the folder but not in use, because each one restricts people more:
`disable-camera.json`, `disable-face-and-biometrics-unlock.json`,
`disable-adding-work-accounts.json` and
`set-default-browser-to-chrome.json`. `require-separate-work-profile-lock.json` can't be
used together with `password-policy.json`: both set `passwordPolicies`, so Fleet would
apply only one of them.

**After changing an Android profile, check a phone in Fleet.** Google checks the values only
when Fleet sends them, so a dry run can pass and still fail on the phones. One bad value
makes every Android profile show as Failed. The phones keep the last rules Google accepted.

Source: Fleet main's
[`docs/solutions/android/`](https://github.com/fleetdm/fleet/tree/main/docs/solutions/android).
Huru's password policy leaves out Fleet's "wipe after 10 wrong passwords" setting.

## Applying changes safely

**Only one person applies at a time, and only from an up-to-date, pushed branch.** An
apply makes Fleet match that copy of `default.yml` exactly, so an older or edited local
copy removes whatever someone else just added.

`fleetctl gitops --dry-run` prints totals, plus a `[-] would've deleted` line for each
policy it would remove. Stop if you see one you didn't expect. The totals today are
`710 policies`, `19 reports` and `32 scripts`.

## Adding or changing something

| To add | Put the file in | Then add to `default.yml` under |
|---|---|---|
| Policy | `lib/<platform>/policies/<short-name>.yml` | `policies:` |
| macOS profile | `lib/macos/configuration-profiles/<name>.mobileconfig` | `controls.apple_settings.configuration_profiles:` |
| Windows profile | `lib/windows/configuration-profiles/<name>.xml` | `controls.windows_settings.configuration_profiles:` |
| Script | `lib/<platform>/scripts/<name>.sh` or `.ps1` | `controls.scripts:` |
| Report | `lib/all/reports/` or `lib/<platform>/reports/` | `reports:` |

Naming follows Fleet's own repo
([`it-and-security`](https://github.com/fleetdm/fleet/tree/main/it-and-security)):
kebab-case file names with no platform prefix, because the folder already says
the platform. Policy names start with the OS and the source, for example
`MACOS - CIS - …` for benchmark checks and `MACOS - HURU - …` for Huru's own.

A new policy file holds a list, usually with one item:

```yaml
- name: macOS - Firewall enabled
  platform: darwin
  description: Checks that the macOS application firewall is on.
  resolution: Firewall is enforced by MDM. Restart the Mac, then refetch in Fleet Desktop.
  query: SELECT 1 FROM alf WHERE global_state >= 1;
```

Rules that keep existing data safe:

- **Fleet tracks a policy by its `name:`.** You can rename or move the file, but
  changing `name:` deletes the policy and creates a new one, so its pass/fail
  history is lost.
- **Fleet tracks a script by its file name.** Renaming a script replaces it and
  loses its run history.
- **Fleet tracks a profile by its `PayloadIdentifier`.** The file name doesn't
  matter, but each identifier must be unique.
- **No per-group targeting on Fleet Free.** Labels can't scope profiles,
  policies or reports. Use `platform:` on policies to limit them to one OS.
- **Never commit tokens or enroll secrets.** Use `$ENV_VAR` references, as
  `default.yml` already does.

## Regular upkeep

- `lib/macos/policies/latest-macos.yml` and `lib/linux/policies/latest-linux.yml`
  pin minimum OS versions. Bump them when Apple or a Linux
  distribution ships an update, or hosts keep passing on old versions.
- `fleetctl gitops` resets anything left out of `default.yml`. Policies, reports,
  labels, scripts and profiles that exist only in the Fleet UI are deleted, and
  omitted `controls` go back to their defaults. Add things in git, not in the UI.
- Never remove `windows_mdm_enabled: true`. Without it, the next apply
  turns Windows MDM off for every PC.

## Fleet 5

The server was upgraded to Fleet 5 on 2026-12-24, and this configuration needs
Fleet 5 and `fleetctl` 5.x. Don't apply it to a 4.x server.

- **Fleet 5 resets every `org_settings` value that `default.yml` leaves out**,
  without a warning for most of them. If you set something in the Fleet UI (email,
  single sign-on, webhooks, host expiry, logos), add it to `default.yml` too, or the
  next apply clears it. For email that includes the stored SMTP password.
- Fleet 5 shows fleetd as "Fleet" instead of "Fleet osquery" in Windows Installed
  apps. `uninstall-fleetd-windows.ps1` recognises both names.
- After each server upgrade, update `DEFAULT_FLEETCTL_VERSION` in
  `.github/gitops-action/action.yml` to match.

Guide: [Upgrade to Fleet 5](https://fleetdm.com/guides/upgrade-to-fleet-5).

## CIS benchmark policies

These started as Fleet's CIS packs, which now live in
[`docs/solutions/cis/`](https://github.com/fleetdm/fleet/tree/main/docs/solutions/cis),
and contain Huru edits:

| File | Policies | Compared with Fleet `main` (2026-12-24) |
|---|---|---|
| `lib/macos/policies/cis-macos-26.yml` | 111 | In sync, plus 4 Huru overrides and 21 Huru-only checks |
| `lib/windows/policies/cis-windows-11.yml` | 573 | CIS v5.0.1. In sync, except 25 queries that Huru changed and policies Fleet has since dropped |

When syncing, take Fleet's query only where Huru hasn't changed it, and keep the
existing `name:` values. Fleet prefixes names with `[macOS 26] CIS -` or
`[Win 11] CIS -`; Huru uses `MACOS - CIS -` and `WINDOWS - CIS -`.

## Dry run from a laptop

Install `fleetctl` at the server's version, log in with your Fleet account, then:

```bash
npm install -g fleetctl@5.0.1
fleetctl config set --address https://fleet.shared.huru.co
fleetctl login
export FLEET_URL=https://fleet.shared.huru.co
export FLEET_GLOBAL_ENROLL_SECRET=... # from the team password manager
FLEET_DRY_RUN_ONLY=true ./gitops.sh
```

`./gitops.sh` without `FLEET_DRY_RUN_ONLY=true` applies for real.

## CI secrets (GitHub repository secrets)

- `FLEET_URL`
- `FLEET_API_TOKEN`: token of an API-only user with the Admin role. Fleet Free has
  no GitOps role, so this token controls every device: treat it like a root password.
- `FLEET_GLOBAL_ENROLL_SECRET`: every apply writes this value to Fleet. After
  rotating it, update it here and on every laptop that applies, or the next apply
  brings the old secret back.
