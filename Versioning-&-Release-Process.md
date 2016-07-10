This is a list of things to do when releasing a new stable version.

# Versioning

Scheme: major.minor.bugfix

- major is reserved for upstream API changes (e.g. once we are switching from Pidgin 2 to Pidgin 3)
- minor is increased if the release contains new features
- bugfix is increased if the release contains bug fixes only

# Releasing
## 1 Testing
 * Rebuild everything (Clean!) for Linux and Windows
 * Also build the NSIS Installer
 * Test run everything (Linux, Windows, Windows-Installer)

## 2 Updating meta stuff
 * Make sure CHANGELOG.md is up to date and includes all changes and fixes since the last release
   * Change "?.?.?" to the new version
 * Make sure README.md and README_USERS are up to date

## 3 Git
 * Update the version number in f-list.h (FLIST_PLUGIN_VERSION) and commit
 * Rebuild everything again. Can't rebuild and check enough.
 * Create an annotated tag: `git tag -a vX.Y.Z -m "some message"`
 * Push this tag to the server: `git push origin vX.Y.Z`

## 4 Github
 * Draft a new release (https://github.com/fchat-pidgin/fchat-pidgin/releases). Make sure to include:
   * A condensed list of changes, as no one is going to read the whole changelog
   * A small warning to overwrite old versions of the plugin:

    ```
    **Important**: Make sure that you delete all old versions of flist.so/libflist.so/flist.dll/libflist.dll from your     Pidgin's plugin folder before installing. Afterwards, start Pidgin and run the command /version.
    It should say: You are running Pidgin F-Chat X.Y.Z (vX.Y.Z).
    ```
   * The complete changelog
   * All binaries (flist.so, libflist.dll, fchat-pidgin-setup.exe, libjson-glib-1.0.dll)

## 5 Automatic Update Checker
 * Clone https://github.com/fchat-pidgin/version.git
 * Run contrib/update_version.sh, e.g. `./contrib/update_version.sh stable v0.6.0`
   * Provide a short summary about the changes in this release. This will appear in the notification window.
 * This might take a while until it passed through GitHub's caching

## 6 Update other channels
 * Update the description of the Pidgin channel
 * Update the Pidgin profile