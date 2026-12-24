# Archive (not deployed)

Nothing in this folder is applied by GitOps. These files were in `lib/` or
`teams/` but were not referenced by `default.yml`, so Fleet never received them.
They keep their original paths (`archive/<old path>`) so their history is easy
to find.

To start using one:

1. Move it into the matching `lib/<platform>/<type>/` folder, for example
   `lib/windows/configuration-profiles/` or `lib/macos/scripts/`.
2. Add a `- path:` line for it in `default.yml`.
3. Open a pull request and check the dry-run output.

Notes:

- `teams/` needs Fleet Premium (Fleet Free skips team files). Its `../lib/...`
  paths point at the old layout and need updating before reuse.
- `lib/macos/profiles/macos-enable-siri.mobileconfig` was removed on 2026-12-02
  because Siri is now disabled in `misc.mobileconfig`. Don't add it back.
- `lib/automatic-enrollment.dep.json` (Apple Business setup assistant) needs
  Fleet Premium.
