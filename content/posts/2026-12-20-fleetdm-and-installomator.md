---
title: "FleetDM and Installomator"
date: 2026-12-20T00:00:00
draft: false

---

## FleetDM

FleetDM is a phenomenal product that supports modern Gitops practices. Suggested reading:
https://fleetdm.com/guides/preventing-mistakes-with-gitops

---

### Third-party software updates

FleetDM certainly [<u>*does have patching for third-party apps*</u>](https://fleetdm.com/software-management) ([FMA or Fleet-maintained apps](https://fleetdm.com/software-catalog)), but - if nothing else - as a personal pursuit of interest, I wanted to explore implementing the (also phenomenall) [Installomator](https://github.com/Installomator/Installomator) (see https://github.com/Installomator/Installomator/wiki/Motivation-and-Background), which downloads updates directly from the vendor (Google, Firefox, etc.), verifies the download is signed and notarized (fail if not), and compares the Developer Team ID with expected value (fail if no match).

#### Getting this working

You'll want a policy to check for and install Installomator if it's missing.
A welcome and powerful part of FleetDM policies is they leverage the much-beloved [osquery](https://osquery.io) (see also https://github.com/osquery/osquery)

An important note about this query ! It's based on the supplied Pkg installer for installation, as it leverages macOS' package receipts information for the installed version. It also verifies that the installed binary also (still) matches our desired version (in the second portion of the query)

*<u>Example query for a FleetDM policy</u>*

```SELECT 1
WHERE EXISTS (
  SELECT 1 FROM package_receipts
  WHERE package_id = 'com.scriptingosx.Installomator' AND version = '10.10'
)
AND EXISTS (
  SELECT 1 FROM file_lines
  WHERE path = '/usr/local/Installomator/Installomator.sh'
    AND line LIKE 'VERSION=_10.10_%'
);```
```

Next, set the Policy's automation to run your script to install Installomator.
I recommend pulling the [sha256 signature](https://github.com/Installomator/Installomator/releases/tag/v10.10#:~:text=npssantafull.sh%20%2D%3E-,npssanta.sh,-Assets) for your (pinned, please) version of Installomator

#### Updating Chrome with Installomator

Once you've ensure your endpoint(s) have your specified version of Installomator installed,
create a policy to use Installomator to update Chrome. You could have it install it if missing,
but your policies and practices could lead you to scoping *installation* separately from *patching*.

Keep in mind that the logic here is a <u>*fail*</u> will cause the policy action to be invoked.

###### **Query**

```SELECT 1
WHERE NOT EXISTS (
  SELECT 1 FROM apps WHERE bundle_identifier = 'com.google.Chrome'
)
OR EXISTS (
  SELECT 1 FROM apps
  WHERE bundle_identifier = 'com.google.Chrome'
    AND CAST(substr(bundle_short_version, 1, instr(bundle_short_version, '.') - 1) AS INTEGER) >= 158
);
```

The Automation should be set to: Run script
With an example such as the following:

````#!/bin/zsh
# update-chrome-installomator.sh
# FleetDM script (runs as root): update Google Chrome via Installomator.
# Intended as the automation for a "Chrome is current" policy. It does NOT
# install Chrome if it is missing.

setopt NO_UNSET PIPE_FAIL

INSTALLOMATOR="/usr/local/Installomator/Installomator.sh"
LABEL="googlechromepkg"
CHROME_APP="/Applications/Google Chrome.app"

# What to do if Chrome is running when the update is applied:
#   ignore       - install anyway; the new version takes effect when Chrome restarts
#   silent_fail  - skip this run and retry on the next policy cycle
#   quit         - ask Chrome to quit first (may interrupt the user)
BLOCKING_ACTION="ignore"

log() { print -r -- "[$(date '+%Y-%m-%d %H:%M:%S')] $*"; }
die() { log "ERROR: $*"; exit 1; }

[[ $EUID -eq 0 ]] || die "Must be run as root."
[[ -x "$INSTALLOMATOR" ]] || die "Installomator not found at ${INSTALLOMATOR}."

if [[ ! -d "$CHROME_APP" ]]; then
    log "Google Chrome is not installed at ${CHROME_APP}. Nothing to update."
    exit 0
fi

installed_before=$(/usr/bin/defaults read "${CHROME_APP}/Contents/Info" CFBundleShortVersionString 2>/dev/null || echo "unknown")
log "Chrome installed version: ${installed_before}"

# Installomator compares the installed version with the latest and
# exits without changes if Chrome is already current.
"$INSTALLOMATOR" "$LABEL" \
    NOTIFY=silent \
    updateTool="" \
    BLOCKING_PROCESS_ACTION="$BLOCKING_ACTION" \
    DEBUG=0
rc=$?

installed_after=$(/usr/bin/defaults read "${CHROME_APP}/Contents/Info" CFBundleShortVersionString 2>/dev/null || echo "unknown")
log "Chrome version after run: ${installed_after} (Installomator exit code ${rc})"

exit $rc
````



What about the Gitops aspect ?

There are many pieces involved in getting that setup, have a read of
https://fleetdm.com/docs/configuration/yaml-files#run-script
And https://github.com/fleetdm/fleet/blob/main/cmd/fleetctl/fleetctl/templates/new/README.md

*Posted December 20, 2026 by David Haines*