# Files in lib/ and fleets/ that are not deployed

Synced with Fleet's own repo ([`it-and-security/`](https://github.com/fleetdm/fleet/tree/main/it-and-security), `main` at
`3e01fd2`, 2026-12-24). Only files on an active `- path:` line in `default.yml` are deployed.
Everything below is either waiting for phase 2 or an unmodified copy of Fleet's file, kept for reference.

Before enabling a reference file, read it: many use Fleet's Slack channels, `$DOGFOOD_*` variables or
labels that don't exist here, and some need setup Huru doesn't have.

## Newer version available in Fleet main

We deploy an older copy of these files. They stay as they are in phase 1, so nothing existing changes.

| File | What main changed |
|---|---|
| `lib/linux/policies/disk-encryption-check.yml` | main checks the disk behind `/`; ours only checks `/dev/dm-1`. Keep our `name:` when copying the query. |
| `lib/macos/configuration-profiles/full-disk-access-for-fleetd.mobileconfig` | main adds the path `/opt/orbit/bin/orbit/macos/stable/Fleet`, which a later fleetd release will use. Needed before that release, or fleetd loses Full Disk Access. |
| `lib/windows/scripts/uninstall-fleetd-windows.ps1` | Huru's copy already finds fleetd under its Fleet 5 name. main's version (in `docs/solutions/windows/scripts/`) also turns off Windows MDM first and cleans up leftover installer entries. |
| `lib/macos/configuration-profiles/disable-guest-account.mobileconfig` | only a display name changed. No need to take it. |

## Huru's version is kept (27)

These sit at the same path as a file in Fleet main but have Huru's own changes. Don't overwrite them when syncing.

- `lib/all/agent-options/agent-options.yml`
- `lib/macos/configuration-profiles/disable-bluetooth-file-sharing.mobileconfig`
- `lib/macos/configuration-profiles/disable-safari-safefiles.mobileconfig`
- `lib/macos/configuration-profiles/firewall.mobileconfig`
- `lib/macos/configuration-profiles/misc.mobileconfig`
- `lib/macos/configuration-profiles/prevent-autologon.mobileconfig`
- `lib/macos/policies/disk-space-check.yml`
- `lib/macos/policies/battery-health-check.yml`
- `lib/macos/policies/local-admin-count-reasonable.yml`
- `lib/macos/policies/latest-macos.yml`
- `lib/windows/policies/antivirus-signatures-up-to-date.yml`
- `lib/windows/policies/all-windows-updates-installed.yml`
- `lib/windows/policies/disk-encryption-check.yml`
- `lib/windows/policies/secure-boot-enabled.yml`
- `lib/windows/policies/disk-space-check.yml`
- `lib/windows/policies/battery-health-check.yml`
- `lib/linux/policies/disk-space-check.yml`
- `lib/linux/policies/sshd-permitrootlogin-restricted.yml`
- `lib/linux/policies/latest-linux.yml`
- `lib/macos/reports/collect-xprotect-reports.yml`
- `lib/macos/reports/detect-apple-intelligence.yml`
- `lib/windows/reports/all-arm-hosts.yml`
- `lib/windows/reports/all-x86-hosts.yml`
- `lib/linux/reports/all-deb-hosts.yml`
- `lib/linux/reports/all-rpm-hosts.yml`
- `lib/macos/scripts/uninstall-fleetd-macos.sh`
- `lib/linux/scripts/uninstall-fleetd-linux.sh`

## Phase 2: ready, not applied yet (62)

Commented out in `default.yml`. See "Rollout" in the README.

- `lib/windows/policies/cis-windows-11-v5.yml`
- `lib/macos/policies/crowdstrike-falcon-active.yml`
- `lib/macos/policies/disk-space-check.yml`
- `lib/macos/policies/battery-health-check.yml`
- `lib/macos/policies/local-admin-count-reasonable.yml`
- `lib/macos/policies/latest-macos.yml`
- `lib/windows/policies/antivirus-signatures-up-to-date.yml`
- `lib/windows/policies/all-windows-updates-installed.yml`
- `lib/windows/policies/disk-encryption-check.yml`
- `lib/windows/policies/secure-boot-enabled.yml`
- `lib/windows/policies/disk-space-check.yml`
- `lib/windows/policies/battery-health-check.yml`
- `lib/linux/policies/disk-space-check.yml`
- `lib/linux/policies/sshd-permitrootlogin-restricted.yml`
- `lib/linux/policies/latest-linux.yml`
- `lib/all/policies/php2shell-php-patched.yml`
- `lib/all/policies/java-november-2026-patched.yml`
- `lib/all/policies/tailscale-ssh-forwarding-disabled.yml`
- `lib/all/policies/emudhra-compromised-intermediate-cas.yml`
- `lib/all/reports/collect-operating-system-information.yml`
- `lib/all/reports/collect-local-user-accounts.yml`
- `lib/all/reports/collect-usb-devices.yml`
- `lib/all/reports/collect-listening-ports.yml`
- `lib/all/reports/collect-chromium-browser-extensions.yml`
- `lib/all/reports/collect-firefox-browser-extensions.yml`
- `lib/all/reports/collect-known-vulnerable-chrome-extensions.yml`
- `lib/macos/reports/collect-default-browser.yml`
- `lib/macos/reports/collect-safari-browser-extensions.yml`
- `lib/macos/reports/collect-xprotect-reports.yml`
- `lib/macos/reports/collect-macos-27-incompatible-apps.yml`
- `lib/macos/reports/detect-apple-intelligence.yml`
- `lib/macos/reports/collect-duplicate-app-copies.yml`
- `lib/windows/reports/collect-windows-11-hardware-readiness.yml`
- `lib/windows/reports/all-arm-hosts.yml`
- `lib/windows/reports/all-x86-hosts.yml`
- `lib/windows/reports/collect-duplicate-app-copies.yml`
- `lib/linux/reports/all-deb-hosts.yml`
- `lib/linux/reports/all-rpm-hosts.yml`
- `lib/all/labels/apple-silicon-macos-hosts.yml`
- `lib/all/labels/arm-based-windows-hosts.yml`
- `lib/all/labels/x86-based-windows-hosts.yml`
- `lib/all/labels/debian-based-linux-hosts.yml`
- `lib/all/labels/rpm-based-linux-hosts.yml`
- `lib/all/labels/arm-based-linux-hosts.yml`
- `lib/all/labels/x86-based-linux-hosts.yml`
- `lib/all/labels/virtual-machines.yml`
- `lib/macos/scripts/uninstall-fleetd-macos.sh`
- `lib/macos/scripts/enable-touch-id-sudo.sh`
- `lib/windows/scripts/enable-ms-defender.ps1`
- `lib/windows/scripts/uninstall-zoom.ps1`
- `lib/linux/scripts/uninstall-fleetd-linux.sh`
- `lib/linux/scripts/update-linux-os.sh`
- `lib/all/scripts/configure-npmrc-min-release-age.sh`
- `lib/all/scripts/configure-npmrc-min-release-age.ps1`
- `lib/macos/scripts/remediate-php2shell-macos.sh`
- `lib/linux/scripts/remediate-php2shell-linux.sh`
- `lib/windows/scripts/mitigate-php2shell-windows.ps1`
- `lib/macos/scripts/disable-tailscale-ssh-forwarding-macos.sh`
- `lib/linux/scripts/disable-tailscale-ssh-forwarding-linux.sh`
- `lib/all/scripts/remove-emudhra-roots-fleetd.sh`
- `lib/macos/scripts/remove-emudhra-roots-macos-system.sh`
- `lib/windows/scripts/remove-emudhra-roots-fleetd.ps1`

## Needs Fleet Premium (62)

Fleets, software, setup experience, label targeting or policy automations. Fleet Free skips or rejects these.

- `fleets/company-owned-mobile-devices.yml`
- `fleets/personal-mobile-devices.yml`
- `fleets/servers.yml`
- `fleets/testing-and-qa.yml`
- `fleets/unassigned.yml`
- `fleets/workstations.yml`
- `lib/all/agent-options/servers.agent-options.yml`
- `lib/all/icons/claude-logo.png`
- `lib/all/icons/fleet-desktop-icon.png`
- `lib/all/icons/keynote-theme-swan.png`
- `lib/all/icons/okta-verify-logo.png`
- `lib/all/icons/slack-logo.png`
- `lib/all/icons/touch-id.png`
- `lib/all/labels/departments.yml`
- `lib/all/labels/idp-group-saml-aws-vpn.yml`
- `lib/all/labels/jailbreak-suspected.yml`
- `lib/all/labels/linux-excluded-from-external-storage-restrictions.yml`
- `lib/all/labels/macos-compatibility-extension-installed.yml`
- `lib/all/labels/macos-screen-lock-exclusions.yml`
- `lib/all/labels/macs-excluded-from-external-storage-restrictions.yml`
- `lib/all/labels/macs-with-fleet-maintained-apps-installed.yml`
- `lib/all/labels/warehouse-status.yml`
- `lib/all/labels/windows-excluded-from-external-storage-restrictions.yml`
- `lib/all/labels/windows-screen-lock-exclusions.yml`
- `lib/all/labels/windows-with-fleet-maintained-apps-installed.yml`
- `lib/all/policies/inter-font-installed.yml`
- `lib/all/policies/npm-supply-chain-compromised-packages.yml`
- `lib/all/policies/npm-user-npmrc-min-release-age.yml`
- `lib/linux/policies/check-fleet-desktop-extension-enabled.yml`
- `lib/linux/policies/removable-storage-read-only.yml`
- `lib/linux/policies/update-claude.yml`
- `lib/linux/software/1password-deb.yml`
- `lib/linux/software/1password-rpm.yml`
- `lib/linux/software/okta-verify-deb.yml`
- `lib/linux/software/slack-deb.yml`
- `lib/linux/software/slack-rpm.yml`
- `lib/linux/software/zoom-deb.yml`
- `lib/linux/software/zoom-rpm.yml`
- `lib/macos/enrollment-profiles/automatic-enrollment.dep.json`
- `lib/macos/misc/eula.pdf`
- `lib/macos/policies/1password-installed.yml`
- `lib/macos/policies/cli-trust-store-excludes-emudhra-roots.yml`
- `lib/macos/policies/fleet-desktop-installed.yml`
- `lib/macos/policies/fleet-desktop-menu-bar-hidden.yml`
- `lib/macos/policies/install-fleet-desktop-launch-agent.yml`
- `lib/macos/policies/install-santa-extension.yml`
- `lib/macos/policies/keynote-installed.yml`
- `lib/macos/policies/macos-minor-update-queued.yml`
- `lib/macos/policies/nudge-removed.yml`
- `lib/macos/policies/patch-fleet-maintained-apps.yml`
- `lib/macos/policies/santa-endpoint-security-extension-active.yml`
- `lib/macos/policies/screen-lock-inactivity.yml`
- `lib/macos/reports/collect-macos-compatibility-data.yml`
- `lib/macos/software/fleet-desktop-launch-agent.yml`
- `lib/macos/software/fleet-keynote-theme.yml`
- `lib/windows/misc/eula.md`
- `lib/windows/policies/1password-installed.yml`
- `lib/windows/policies/patch-fleet-maintained-apps.yml`
- `lib/windows/policies/screen-lock-timeout-configured.yml`
- `lib/windows/software/1password.yml`
- `lib/windows/software/google-chrome-arm.yml`
- `lib/windows/software/zoom-arm.yml`

## Windows profiles (11)

Windows MDM is on, so these would work, but each one changes settings on every Windows PC. Review and test one at a time.

- `lib/windows/configuration-profiles/Advanced PowerShell logging.xml`
- `lib/windows/configuration-profiles/Disable Guest account.xml`
- `lib/windows/configuration-profiles/Disable OneDrive.xml`
- `lib/windows/configuration-profiles/Enable firewall.xml`
- `lib/windows/configuration-profiles/Google Chrome managed bookmarks (Windows).xml`
- `lib/windows/configuration-profiles/Limit ad tracking (Device).xml`
- `lib/windows/configuration-profiles/Limit ad tracking (User).xml`
- `lib/windows/configuration-profiles/Password settings.xml`
- `lib/windows/configuration-profiles/Removable storage read-only.xml`
- `lib/windows/configuration-profiles/Screen lock timeout.xml`
- `lib/windows/configuration-profiles/Windows Defender compliance settings.xml`

## Mobile devices (8)

iPhone and iPad settings. Practical only with a separate fleet for phones, which needs Premium.

- `lib/ios/configuration-profiles/lock-screen-message.mobileconfig`
- `lib/ios/configuration-profiles/self-service.mobileconfig`
- `lib/ios/declaration-profiles/Passcode settings.json`
- `lib/ios/declaration-profiles/Software Update settings.json`
- `lib/ios/managed-app-configurations/okta-verify.xml`
- `lib/ipados/configuration-profiles/lock-screen-message.mobileconfig`
- `lib/ipados/declaration-profiles/Passcode settings.json`
- `lib/ipados/declaration-profiles/Software Update settings.json`

## Unsafe to run as-is (2)

- `lib/linux/scripts/change-password-linux.sh`: logs out every user and resets all their passwords
- `lib/windows/scripts/create-admin-user.ps1`: creates an admin with a password hardcoded in the file

## Already covered by Huru's CIS packs or profiles (15)

Adding these would duplicate a check or set the same profile key twice.

- `lib/macos/configuration-profiles/automatic-app-store-updates.mobileconfig`
- `lib/macos/configuration-profiles/disable-guest-shares.mobileconfig`
- `lib/macos/configuration-profiles/disable-icloud-desktop-and-documents.mobileconfig`
- `lib/macos/configuration-profiles/disable-internet-sharing.mobileconfig`
- `lib/macos/configuration-profiles/ensure-show-status-bar-is-enabled.mobileconfig`
- `lib/macos/configuration-profiles/screen-lock-inactivity.mobileconfig`
- `lib/macos/declaration-profiles/Passcode settings.json`
- `lib/macos/declaration-profiles/Software Update settings.json`
- `lib/macos/policies/disk-encryption-check.yml`
- `lib/macos/policies/firewall-enabled.yml`
- `lib/macos/policies/gatekeeper-enabled.yml`
- `lib/macos/policies/remote-login-disabled.yml`
- `lib/macos/policies/sip-enabled.yml`
- `lib/windows/policies/remote-desktop-disabled.yml`
- `lib/windows/policies/windows-defender-compliance-check.yml`

## Built for Fleet's own company tools (39)

1Password, Okta, Santa, Claude, Fleet Desktop, Chrome, npm and similar.

- `lib/all/configuration-profiles/inter-font.mobileconfig`
- `lib/all/declaration-profiles/Inter font.json`
- `lib/all/labels/hosts-with-npm-package-inventory.yml`
- `lib/all/labels/keynote-installed.yml`
- `lib/all/labels/macs-signed-in-with-managed-apple-account.yml`
- `lib/all/labels/macs-with-1password-installed.yml`
- `lib/all/labels/macs-with-fleet-desktop-installed.yml`
- `lib/all/labels/macs-with-fleet-desktop-launch-agent-profile.yml`
- `lib/all/labels/macs-with-microsoft-autoupdate-installed.yml`
- `lib/all/labels/team-g-apple-at-work.yml`
- `lib/all/labels/team-g-auto-patching.yml`
- `lib/all/scripts/install-inter-font.ps1`
- `lib/all/scripts/install-inter-font.sh`
- `lib/linux/scripts/configure-okta-verify-org-url.sh`
- `lib/linux/scripts/install-claude-desktop.sh`
- `lib/linux/scripts/install-fleet-desktop-required-extension.sh`
- `lib/linux/scripts/uninstall-claude-desktop.sh`
- `lib/linux/scripts/update-claude-desktop.sh`
- `lib/linux/scripts/verify-claude-desktop.sh`
- `lib/macos/commands/macos-send-fleetd.xml`
- `lib/macos/configuration-profiles/1password-managed-settings.mobileconfig`
- `lib/macos/configuration-profiles/chrome-enrollment.mobileconfig`
- `lib/macos/configuration-profiles/fleet-desktop-launch-agent.mobileconfig`
- `lib/macos/configuration-profiles/fleet-okta-conditional-access.mobileconfig`
- `lib/macos/configuration-profiles/google-chrome-managed-bookmarks.mobileconfig`
- `lib/macos/configuration-profiles/google-updater-background-task.mobileconfig`
- `lib/macos/configuration-profiles/microsoft-autoupdate-settings.mobileconfig`
- `lib/macos/configuration-profiles/okta-verify-settings.mobileconfig`
- `lib/macos/configuration-profiles/santa-configuration.mobileconfig`
- `lib/macos/configuration-profiles/santa-rules.mobileconfig`
- `lib/macos/policies/1password-emergency-kit-check.yml`
- `lib/macos/policies/icloud-managed-apple-account.yml`
- `lib/macos/policies/update-claude.yml`
- `lib/macos/reports/collect-santa-denied-logs.yml`
- `lib/macos/reports/detect-apns-certificate.yml`
- `lib/macos/scripts/hide-fleet-desktop-menu-bar.sh`
- `lib/macos/scripts/load-santa-system-extension.sh`
- `lib/macos/scripts/uninstall-nudge.sh`
- `lib/windows/policies/update-claude.yml`

## Works on Fleet Free but not enabled (11)

Heavy on hosts, a big behavior change, or needs a decision.

- `lib/all/reports/collect-fleetd-information.yml`
- `lib/all/reports/dex-queries.yml`
- `lib/linux/scripts/install-readonly-removable-storage.sh`
- `lib/macos/declaration-profiles/Disk management settings.json`
- `lib/macos/policies/no-duplicate-app-copies.yml`
- `lib/macos/policies/update-safari.yml`
- `lib/macos/policies/update-slack.yml`
- `lib/macos/scripts/queue-macos-minor-update.sh`
- `lib/macos/scripts/update-safari.sh`
- `lib/windows/policies/no-duplicate-app-copies.yml`
- `lib/windows/policies/update-slack.yml`
