# User Management P0 Patch Set

This directory preserves local changes made in external SONiC repositories so
they can be replayed into an internal source tree where those repositories are
ordinary directories rather than Git submodules.

The patches contain source changes only. Build output, generated files, vendor
trees, caches, and `.qoder/` are intentionally excluded.

## Apply order

Apply each series from the corresponding repository root with `git am`:

```text
sonic-mgmt-common:    patches/user-management-p0/sonic-mgmt-common/*.patch
sonic-gnmi:           patches/user-management-p0/sonic-gnmi/*.patch
sonic-mgmt-framework: patches/user-management-p0/sonic-mgmt-framework/*.patch
```

The exact upstream base commits, source commits, filenames, and SHA-256
checksums are recorded in `MANIFEST.sha256` after export.

Verify the exported files from this directory with:

```text
sha256sum -c MANIFEST.sha256
```

Whenever a source commit in one of these repositories changes, regenerate its
patch series and checksums. Commit the refreshed patches together with the
parent gitlink and handoff update so the three representations cannot drift.

Do not apply these patches to the parent `sonic-buildimage` repository root.
The parent repository changes are already retained as ordinary commits on the
`user-management-p0-codex` branch.
