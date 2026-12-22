# Repository push and macOS installer standards

The portable `.githooks` copies use the maintained shared push guard. Enable a new checkout with `git config --local core.hooksPath .githooks`. The guard permits application version and DMG presentation-only edits, while dependency, install-script, signing, and other manifest changes retain their review requirement.

Desktop projects and templates use the maintained shared macOS installer layout, identical wrapper scripts, and the shared gray background. Set the DMG volume icon to null and omit `.VolumeIcon.icns`. Preserve application icons. Center the application, drag arrow, and Applications shortcut together horizontally and vertically in the opening window. Keep Finder layout metadata invisible through both Finder and filesystem flags; do not change the user's hidden-file preference.

Run the shared installer validation script for non-build configuration validation and `node --test .githooks/check-npm-manifest-change.test.cjs` for guard regression coverage. Actual mounted-image checks remain part of an explicitly requested installer build. Applying source standards does not rebuild, redistribute, or publish existing installers.
