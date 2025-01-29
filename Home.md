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
11. [Troubleshooting](#troubleshooting)  
12. [FAQ](#faq)  
13. [License](#license)

---

## Introduction

**Name**: `Create DDM Software Update Plan`  
**Author**: Andreas Vogel, NEXT Enterprise GmbH  

### Purpose

- Simplify the deployment of macOS software updates using Jamf Pro’s **Declarative Device Management** (DDM).  
- Ensure necessary prerequisites are met (e.g., macOS >= 14 “Sonoma”, Bootstrap Token escrow).  
- Prompt end-users via **SwiftDialog** to install or defer updates in a controlled manner.

### Key Features

- **Bootstrap Token Handling**: Ensures the token is escrowed; if missing, prompts user for local password.  
- **Critical Update Detection**: Uses [sofa.macadmins.io](https://sofa.macadmins.io) CVE data to determine if an update is critical.  
- **Configurable Deferrals**: Specify how many days a user can defer an update (e.g., 5 days for non-critical, 2 for critical).  
- **User Prompts**: Display custom messages, banner images, and localized strings via **SwiftDialog**.  
- **Jamf Pro API Integration**: Optionally uses your Jamf Pro API Client ID & Secret to create or update software update plans (DDM or legacy MDM if DDM is not supported).  
- **Logging & Rotation**: Creates a rolling log file, archiving it when size exceeds ~10MB.

---

## How It Works

1. **Checks Prerequisites**  
   - Confirms the Mac is running **macOS 14 or later**.  
   - Verifies that **Jamf Pro** is reachable and the device is enrolled in MDM.  
   - Reads the local **Managed Preferences plist** to determine which update strategy to use.

2. **Bootstrap Token Validation**  
   - If the Bootstrap Token is missing, prompts the user for their password to generate and escrow it.

3. **Fetch Update Info**  
   - Queries [sofa.macadmins.io](https://sofa.macadmins.io) to see if the available update is considered **critical** (Actively Exploited CVEs).

4. **User Prompt**  
   - Presents a **SwiftDialog** window summarizing the available update, deferral limit, and install/defer buttons.

5. **Creates or Checks Update Plans**  
   - If Declarative MDM is enabled, the script queries Jamf Pro’s new DDM API to see if an existing plan is active.  
   - If none exists, it creates a new plan (e.g., latest major, latest minor, or a specific version).

6. **Install or Defer**  
   - If the user defers, the script ends.  
   - If the user installs, the update is initiated immediately (or the user is redirected to `Software Update` in System Settings, depending on workflow).

---

## Requirements

1. **macOS 14 “Sonoma” or later**  
   - Script performs a check and exits on older macOS versions.

2. **Jamf Pro Enrollment**  
   - The device must be managed (ADE or user-initiated enrollment).  
   - **Jamf Pro URL** must be discoverable locally (via `profiles status -type enrollment`).

3. **Bootstrap Token**  
   - For Apple Silicon or T2-based Macs, a bootstrap token is required for fully autonomous macOS updates.

4. **SwiftDialog**  
   - **Minimum Version**: `2.5.0.4768`  
   - Script installs or updates SwiftDialog automatically if needed.

5. **Managed Preferences (Plist)**  
   - Typically deployed at `/Library/Managed Preferences/it.next.macOS.update.plist`.  
   - Contains essential keys/values for deferrals, messages, update selection, etc.

6. **Jamf Pro API Credentials** (Optional in Debug Mode)  
   - **Client ID** and **Client Secret** are required for real plan creation calls.  
   - If omitted, you can still run in debug mode for UI testing (no actual Jamf Pro actions).

---

## Installation

1. **Script Deployment**  
   - Copy the script to your Macs (e.g., `/usr/local/bin/CreateDDMSoftwareUpdatePlan.sh`) or upload it to Jamf Pro as a script payload.

2. **Managed Preferences Plist**  
   - Deploy the configuration plist (`it.next.macOS.update.plist`) to `/Library/Managed Preferences/`.  
   - Ensure it includes keys for the update strategy, deferral times, SwiftDialog settings, etc. (see [Configuration](#configuration)).

3. **Jamf Pro Policy**  
   - Create a **policy** in Jamf Pro that runs this script on a schedule or custom trigger.  
   - Optionally set Parameter 4 (Client ID), Parameter 5 (Client Secret), and Parameter 6 (Debug Mode).

4. **Permissions**  
   - Make sure the script is **executable** (`chmod +x CreateDDMSoftwareUpdatePlan.sh`).

---

## Configuration

Below is an example of the plist structure the script reads from. Adjust as necessary:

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
        <string>
          Dear %REAL_NAME%, a new macOS update is available...
        </string>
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
