# Accessible Media Editor (Android)

A TalkBack friendly audio and video editor. This repository is where every new build is published, so copies already installed on a phone can update from here instead of a fresh download link each time.

## Install or update

1. Open the [latest release](https://github.com/manzoorwani1998-stack/accessible-media-editor/releases/latest).
2. Download the `.apk` file from Assets.
3. Open the downloaded file and confirm install. It installs over any earlier version; nothing needs to be uninstalled first.

## Latest version

| | |
|---|---|
| Package | `com.accessible.audioeditor` |
| Version name | 6.03 |
| versionCode | 137 |

## For the app

Installed copies can read the newest version from:

```
https://api.github.com/repos/manzoorwani1998-stack/accessible-media-editor/releases/latest
```

The JSON has `tag_name` (for example `v6.03`), `body` (the release notes shown in the update window) and `assets[0].browser_download_url`, the direct APK link. Each release carries exactly one asset, and its file name contains the version. Compare the tag against the installed version and offer the download when it is newer. The endpoint is public and needs no token; it is rate limited per IP, so check on launch rather than in a loop.
