# Create DDM Software Update Plan

Welcome to the **Create DDM Software Update Plan** wiki! This script helps automate the process of creating and managing macOS software update plans using [Jamf Pro](https://www.jamf.com/) Declarative Device Management (DDM). Below, you will find detailed documentation, step-by-step instructions, and troubleshooting tips.

---

## Table of Contents

1. [Introduction](#introduction)  
2. [How It Works](#how-it-works)  
3. [Requirements](#requirements)  
4. [Installation](#installation)  
5. [Configuration](#configuration)  
6. [Script Parameters](#script-parameters)  
7. [Script Flow](#script-flow)  
8. [Usage Examples](#usage-examples)  
9. [User Prompts & Dialogs](#user-prompts--dialogs)  
10. [Logging & Log Rotation](#logging--log-rotation)

---

## Introduction

### Purpose
- Simplify the deployment of macOS software updates using Jamf Pro’s **Declarative Device Management** (DDM).  
- Ensure necessary prerequisites are met (e.g., macOS ≥ 14 “Sonoma,” Bootstrap Token escrow).  
- Prompt end users via **SwiftDialog** to install or defer updates in a controlled manner.

### Key Features
- **Bootstrap Token Handling**: Ensures the token is escrowed; if missing, prompts the user for their local password.  
- **Critical Update Detection**: Uses [sofa.macadmins.io](https://sofa.macadmins.io) CVE data to determine if an update is critical (actively exploited CVEs).  
- **Configurable Deferrals**: Specify how many days a user can defer an update (e.g., 5 days for non-critical, 2 for critical).  
- **User Prompts**: Display custom messages, banner images, and localized strings via **SwiftDialog**.  
- **Jamf Pro API Integration**: Optionally uses your Jamf Pro API Client ID & Secret to create or update software update plans (DDM or legacy MDM if DDM is not supported).  
- **Logging & Rotation**: Creates a rolling log file, archiving it when size exceeds ~10 MB.

---

## How It Works

1. **Checks Prerequisites**  
   - Confirms the Mac is running **macOS 14 or later**.  
   - Verifies that **Jamf Pro** is reachable and the device is enrolled in MDM.  
   - Reads the **Configuration Profile** to determine which update strategy to use.

2. **Bootstrap Token Validation**  
   - If the Bootstrap Token is missing, prompts the user for their password to generate and escrow it.

3. **Fetch Update Info**  
   - Queries [sofa.macadmins.io](https://sofa.macadmins.io) to see if the available update is considered **critical** (actively exploited CVEs).

4. **User Prompt**  
   - Presents a **SwiftDialog** window summarizing the available update, deferral limit, and install/defer buttons.

5. **Creates or Checks Update Plans**  
   - If Declarative MDM is enabled, the script queries Jamf Pro’s new DDM API to see if an existing plan is active.  
   - If none exists, it creates a new plan (e.g., latest major, latest minor, or a specific version).

6. **Install or Defer**  
   - If the user defers, the script ends.  
   - If the user installs, the update is initiated immediately (or the user is redirected to **Software Update** in **System Settings**, depending on workflow).

---

## Requirements

1. **macOS 14 “Sonoma” or later**  
   - The script exits if an older macOS version is detected.

2. **Jamf Pro Enrollment**  
   - The device must be managed (ADE or user-initiated enrollment).  
   - **Jamf Pro URL** must be discoverable locally (via `profiles status -type enrollment`).

3. **Bootstrap Token**  
   - For Apple Silicon or T2-based Macs, a bootstrap token is required for fully autonomous macOS updates.

4. **SwiftDialog**  
   - The script installs or updates SwiftDialog automatically if needed.

5. **Configuration Profile**  
   - Contains essential keys/values for deferrals, messages, update selection, etc.

6. **Jamf Pro API Credentials** (Optional in Debug Mode)  
   - **Client ID** and **Client Secret** are required for real plan creation calls.  
   - If omitted, you can still run in debug mode for UI testing (no actual Jamf Pro actions).

---

## Installation

1. **Jamf Pro Policy**  
   - Create a **policy** in Jamf Pro that runs this script on a schedule or custom trigger.  
   - Optionally set Parameter 4 (Client ID), Parameter 5 (Client Secret), and Parameter 6 (Debug Mode).

---

## Configuration

A **configuration profile** must be created and deployed to each target device. For example, you can use the following JSON template:  
[macOS_Updates_DDM_Profile.json](https://github.com/avogel-mac/Update_macOS_DDM/blob/main/macOS_Updates_DDM_Profile.json)

Once deployed, the profile will create the following file on the Mac:  

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" 
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Updates</key>
    <dict>
        <key>macOSupdateSelection</key>
        <string>LATEST_MINOR</string>
        <key>macOSspecificVersion</key>
        <string>14.1</string>
    </dict>

    <key>Deferral_and_scriptLog</key>
    <dict>
        <key>DeferralValueCustom</key>
        <integer>5</integer>
        <key>DeferralValueCustomCritical</key>
        <integer>2</integer>
        <key>scriptLog</key>
        <string>/var/log/it.next.macOS.Update.log</string>
    </dict>

    <key>Messanges</key>
    <dict>
        <key>StandardUpdatePrompt</key>
        <string>Dear %REAL_NAME%, a new macOS update is available...</string>
        <key>MaxMessageTime</key>
        <integer>300</integer>
        <key>InstallButtonLabel</key>
        <string>Install Now</string>
        <key>DeferButtonLabel</key>
        <string>Later</string>
        <key>SupportContact</key>
        <string>IT Support</string>
    </dict>

    <key>Dialog_Settings</key>
    <dict>
        <key>Dialog_update_width</key>
        <integer>740</integer>
        <key>Dialog_update_height</key>
        <integer>540</integer>
        <key>Dialog_update_titlefont</key>
        <string>20</string>
        <key>Dialog_update_messagefont</key>
        <string>14</string>
        <key>BannerImage</key>
        <string>/path/to/banner.png</string>
    </dict>
</dict>
</plist>
```

## Key Sections

### Updates
- **macOSupdateSelection**: Possible values:  
  - `LATEST_ANY`  
  - `LATEST_MAJOR`  
  - `LATEST_MINOR`  
  - `SPECIFIC_VERSION`  
- **macOSspecificVersion**: Example: `14.1` (only used if `macOSupdateSelection = SPECIFIC_VERSION`)

### Deferral_and_scriptLog
- **DeferralValueCustom**: Number of days to defer for **non-critical** updates  
- **DeferralValueCustomCritical**: Number of days to defer for **critical** updates  
- **scriptLog**: Path to the log file (default: `/var/log/it.next.macOS.Update.log`)

### Messanges
> *(Typo in key name, but accepted by the script)*  
- **StandardUpdatePrompt**: The main text displayed in SwiftDialog, supporting placeholders like `%REAL_NAME%`  
- **MaxMessageTime**: How many seconds the dialog remains open before auto-close (default: `300`)  
- **InstallButtonLabel**: Text for the “Install” button  
- **DeferButtonLabel**: Text for the “Defer” button  
- **SupportContact**: Shown in the interface or logs if needed

### Dialog_Settings
- **Dialog_update_width** / **Dialog_update_height**: Dimensions of the SwiftDialog window  
- **Dialog_update_titlefont** / **Dialog_update_messagefont**: Font size for title and main message  
- **BannerImage**: Optional path to a banner image for the SwiftDialog UI

---

## Script Parameters

You can configure up to three parameters (by default `$4`, `$5`, and `$6`) within Jamf Pro:

| Parameter | Description                                                                       |
|-----------|-----------------------------------------------------------------------------------|
| `$4`      | **Jamf Pro API Client ID** (required if actually creating DDM plans)              |
| `$5`      | **Jamf Pro API Client Secret** (required if actually creating DDM plans)          |
| `$6`      | **Debug Mode**<br>*Possible values:* `verbose`, `true`, or `false`. Default: `"verbose"` |

### Debug Mode

- **true** or **verbose**  
  - Prints extensive log messages.  
  - Allows the script to proceed even if API credentials are missing (for UI testing).

- **false**  
  - Strict production mode.  
  - If credentials are missing, the script exits immediately.

---

## Script Flow

1. **Logging Setup**  
   - Defines the main log file, rotates it if it exceeds ~10 MB.  
2. **Check macOS Version**  
   - Exits if `< 14` (Sonoma).  
3. **Check Jamf Pro**  
   - Extracts the Jamf Pro URL from `profiles status -type enrollment`.  
   - Verifies if the server is reachable.  
4. **Validate Bootstrap Token**  
   - Checks if the token is escrowed locally and in Jamf Pro.  
   - If missing, the user is prompted via SwiftDialog for their password (one-time).  
5. **Sofa Feed Check**  
   - Fetches data from [sofa.macadmins.io](https://sofa.macadmins.io) for the device’s model and OS version.  
   - Determines if there are `ActivelyExploitedCVEs`; if yes, marks the update as critical.  
6. **Calculate Deferral Window**  
   - If critical, uses `DeferralValueCustomCritical`; otherwise uses `DeferralValueCustom`.  
7. **Display SwiftDialog**  
   - Shows the user the available update, deferral count, and deferral/install buttons.  
8. **Jamf Pro Declarative Management**  
   - Gathers the device ID from Jamf Pro.  
   - Queries existing update plans.  
   - If none are active, creates a new plan (using the selected version strategy).  
9. **User Choice**  
   - If the user defers, the script ends gracefully.  
   - If the user installs, triggers an immediate update (or opens *Software Update* in System Settings).  
10. **Cleanup & Exit**  
    - Invalidates the Jamf Pro API token (if used).  
    - Logs the final status.

---