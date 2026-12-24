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
  ios/ ipados/ android/        # reference only
archive/                       # files that are NOT deployed (see archive/README.md)
fleets/                        # Fleet's team files, reference only (Premium)
docs/cis/                      # CIS remediation notes (not read by Fleet)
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

`default.yml` is split into two phases:

1. **Phase 1 (active):** everything that runs in Fleet today, moved to the new
   layout: 632 policies, 24 macOS profiles and 16 scripts, with the same values.
   The scripts have new file names, so Fleet removes and re-adds each one.
2. **Phase 2 (commented out):** new items from Fleet's `main`: 83 policies,
   19 reports, 8 labels and 16 scripts, plus 33 corrected Windows queries. After
   phase 1 is applied and looks right, open a separate pull request that:
   - replaces `cis-windows-11.yml` with `cis-windows-11-v5.yml` (never list both:
     they share policy names), then delete the old file;
   - uncomments the other `# Phase 2` lines and the `# labels:` key.

The 33 corrected queries matter. For example, today's checks for services such as
IIS, FTP and SSH Server look up a registry key that never exists, so they pass on
every PC. Expect some Windows PCs to start failing once phase 2 is live.

`fleetctl gitops --dry-run` prints totals, not a list of changes. For phase 1 it
should say `would've applied 632 policies` and `would've applied 16 scripts`.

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
  (phase 2) pin minimum OS versions. Bump them when Apple or a Linux
  distribution ships an update, or hosts keep passing on old versions.
- `fleetctl gitops` resets anything left out of `default.yml`. Policies, reports,
  labels, scripts and profiles that exist only in the Fleet UI are deleted, and
  omitted `controls` go back to their defaults. Add things in git, not in the UI.
- Never remove `windows_enabled_and_configured: true`. Without it, the next apply
  turns Windows MDM off for every PC.

## Upgrading to Fleet 5

The server runs 4.96.1. The configuration was tested on 4.96.1 and 5.0.1, and one
line has to change at the moment of the upgrade:

1. Before: run `fleetctl generate-gitops` and add any `org_settings` the file
   leaves out, especially `smtp_settings`. Fleet 5 resets every omitted setting,
   which deletes the stored SMTP password.
2. With the server upgrade: rename `windows_enabled_and_configured` to
   `windows_mdm_enabled` in `default.yml`. Fleet 4 rejects the new name and
   Fleet 5 rejects the old one.
3. Use `fleetctl` 5, and update `DEFAULT_FLEETCTL_VERSION` in
   `.github/gitops-action/action.yml`.
4. Take Fleet's newer `uninstall-fleetd-windows.ps1` and Full Disk Access profile
   (see [docs/fleet-reference-files.md](docs/fleet-reference-files.md)).

Guide: [Upgrade to Fleet 5](https://fleetdm.com/guides/upgrade-to-fleet-5).

## CIS benchmark policies

These started as Fleet's CIS packs, which now live in
[`docs/solutions/cis/`](https://github.com/fleetdm/fleet/tree/main/docs/solutions/cis),
and contain Huru edits:

| File | Policies | Compared with Fleet `main` (2026-12-24) |
|---|---|---|
| `lib/macos/policies/cis-macos-26.yml` | 111 | In sync, plus 4 Huru overrides and 21 Huru-only checks |
| `lib/windows/policies/cis-windows-11.yml` | 520 | CIS v3.0.0. 33 queries are out of date; 25 are Huru overrides |
| `lib/windows/policies/cis-windows-11-v5.yml` | 578 | Phase 2: the same policies corrected, plus 58 new in CIS v5.0.1 |

When syncing, take Fleet's query only where Huru hasn't changed it, and keep the
existing `name:` values. Fleet prefixes names with `[macOS 26] CIS -` or
`[Win 11] CIS -`; Huru uses `MACOS - CIS -` and `WINDOWS - CIS -`.

## Dry run from a laptop

Install `fleetctl` at the server's version, then:

```bash
export FLEET_URL=https://fleet.shared.huru.co
export FLEET_API_TOKEN=...            # API-only user token
export FLEET_GLOBAL_ENROLL_SECRET=... # from the team password manager
fleetctl config set --address "$FLEET_URL" --token "$FLEET_API_TOKEN"
FLEET_DRY_RUN_ONLY=true ./gitops.sh
```

## CI secrets (GitHub repository secrets)

- `FLEET_URL`
- `FLEET_API_TOKEN`: token of an API-only user with the Admin role. Fleet Free has
  no GitOps role, so this token controls every device: treat it like a root password.
- `FLEET_GLOBAL_ENROLL_SECRET`: every apply writes this value to Fleet. After
  rotating it, update it here and on every laptop that applies, or the next apply
  brings the old secret back.
