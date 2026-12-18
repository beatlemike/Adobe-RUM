<img src="Adobe%20RUM%20via%20swiftDialog%20Icon.png" alt="Adobe RUM via swiftDialog" width="128">

# Adobe RUM
![platform][platform-Jamf-shield] ![language][language-zshell-shield] ![ui][ui-swiftDialog-shield]

**macOS** script for use in **Jamf** that checks for Adobe app updates with Adobe Remote Update Manager (RUM) and lets the user install them from a swiftDialog prompt.

---

## Overview

| Script | swiftDialog Prompt | Installs swiftDialog | Installs RUM | Lists Updates by App Name | Keeps Computer Awake |
|--------|--------------------|----------------------|--------------|---------------------------|----------------------|
| [Run Adobe RUM](Run%20Adobe%20RUM.zsh) | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## Table of Contents

- [What It Does](#what-it-does)
- [Where It Looks](#where-it-looks)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Notes for Developers](#notes-for-developers)

---

## What It Does

- Installs swiftDialog if it's missing
- Installs Adobe Remote Update Manager through a Jamf policy if it's missing
- Checks for Adobe app updates and shows them by app name instead of Adobe's channel IDs
- Lets the user install the updates from a swiftDialog prompt, with a progress window while they run

---

## Where It Looks

**swiftDialog:**
```
/usr/local/bin/dialog
/Library/Application Support/Dialog/Dialog.app
```

**Adobe Remote Update Manager:**
```
/usr/local/bin/RemoteUpdateManager
```

**Adobe icon:**
```
/Applications/Utilities/Adobe Creative Cloud/ACC/Creative Cloud.app
```

**Log file:**
```
/Library/Application Support/CustomAdobeUpdater/AdobeRUMUpdatesLog.log
```

---

## How It Works

1. **Set up the log**
   - Creates `/Library/Application Support/CustomAdobeUpdater/` if needed

2. **Check for swiftDialog**
   - Downloads the latest swiftDialog pkg from GitHub if it isn't installed
   - Only installs it if the pkg's Team ID matches `PWA5E9TQ59`

3. **Check for RUM**
   - Runs the Jamf policy trigger from Parameter 4 if RUM isn't installed, and exits if it still isn't there

4. **Check for updates**
   - Runs `RemoteUpdateManager --action=list` and swaps Adobe's channel IDs (e.g. `PHSP`, `ILST`) for app names
   - Exits quietly if there are no updates

5. **Prompt and install**
   - Shows the available updates with **Update** and **Dismiss** buttons
   - On **Update**, keeps the computer awake with `caffeinate`, shows a progress window and runs `RemoteUpdateManager --action=install`
   - Shows a small "Update installation complete." dialog when it's done

---

## Usage

Intended to be deployed as a Jamf policy:

- Must be run as root (Jamf handles this)
- Needs a logged-in user to answer the prompt
- Needs a Jamf policy that installs Adobe Remote Update Manager, with a custom trigger

**Parameters:**

| Parameter | Variable | Description | Default |
|-----------|----------|-------------|---------|
| Parameter 4 | `installRUM` | Jamf policy trigger that installs Adobe Remote Update Manager | None |

---

## Notes for Developers

- Adobe's channel ID list is at https://helpx.adobe.com/enterprise/package/help/apps-deployed-without-their-base-versions.html, so add new apps to the `sed` list in `checkForUpdates`
- All Adobe apps need to be quit before the updates install, and the prompt tells the user so
- `scriptVersion` shows in the dialog's info text

[platform-Jamf-shield]: https://img.shields.io/badge/platform-Jamf-blue
[language-zshell-shield]: https://img.shields.io/badge/language-zshell-green
[ui-swiftDialog-shield]: https://img.shields.io/badge/ui-swiftDialog-yellow
