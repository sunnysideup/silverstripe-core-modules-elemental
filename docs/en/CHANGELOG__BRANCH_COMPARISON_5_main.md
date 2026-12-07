# Breaking changes: 5 -> main

Compared: `5` (461422d) -> `main` (8754fe4), generated 2026-12-07.

## Summary

This recipe moves from the Silverstripe 5 line to the Silverstripe 6 line. Its requirements now need Elemental 6, the framework `^6.3.10` and the `dev-main` branches of the sunnysideup modules.

## Breaking changes

### Composer

- `dnadesign/silverstripe-elemental` changed from `^5` to `^6.0`. This is a major version jump. The site must be on Silverstripe 6 and its code must be adapted to Elemental 6.
- `dnadesign/silverstripe-elemental-userforms` changed from `^4` to `^5.0`. This is a major version jump.
- `dnadesign/silverstripe-elemental-virtual` changed from `^2` to `*`. The version is now unconstrained, so Composer resolves whichever release fits Silverstripe 6. Pin it if you need a specific version.
- `silverstripe/framework` is now required as `^6.3.10`. Silverstripe 5 projects can no longer install this recipe. The minimum PHP version is likely raised too, as Silverstripe 6 requires it (unconfirmed).
- `maxime-rainville/anyfield` (`^0.1`) was removed from `require`. It is now only listed in `suggest`, because it is not yet compatible with Silverstripe 6. Code that uses AnyField breaks unless you run `composer require maxime-rainville/anyfield:^0.1` yourself and it works. Otherwise, replace it.
- These sunnysideup packages changed from `5.x-dev` to `dev-main`:
  - `sunnysideup/core-modules`
  - `sunnysideup/silverstripe-elemental-modeladmin`
  - `sunnysideup/elemental-edit-me-button`
  - `sunnysideup/elemental-switch-tabs`
  - `sunnysideup/elemental-template`
  - `sunnysideup/preview-all-elements`
  - `sunnysideup/remove-orphaned-elementals`

  Their Silverstripe 6 changes apply. Projects with their own constraints on these packages (for example `5.x-dev`) will conflict. Also, `dev-main` needs a `minimum-stability` of `dev` or an explicit `@dev` flag.
- The `suggest` entry `sunnysideup/core-modules: dev-master` was removed. This has no runtime impact.
