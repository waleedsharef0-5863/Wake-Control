# WAKE CONTROL

<p align="center">
  <strong>Wake your PC remotely—with an approval step you control.</strong>
  <br />
  An AI app can send you a Wake message through an app such as Gmail. Your Apple Shortcuts workflow asks for your approval, then sends a Wake-on-LAN packet to your PC.
</p>

<p align="center">
  <a href="https://wake-control.vercel.app/"><strong>Setup guide</strong></a>
  ·
  <a href="https://github.com/waleedsharef0-5863/Wake-Control/tree/main/shortcuts"><strong>Shortcut files</strong></a>
  ·
  <a href="#how-it-works"><strong>How it works</strong></a>
</p>

<p align="center">
  <img alt="License: GPL-3.0" src="https://img.shields.io/badge/License-GPL--3.0-blue.svg" />
  <img alt="Platform: Apple Shortcuts" src="https://img.shields.io/badge/Platform-Apple%20Shortcuts-111111.svg" />
  <img alt="Network: Wake-on-LAN" src="https://img.shields.io/badge/Network-Wake--on--LAN-0f9d76.svg" />
</p>

---

## What it does

WAKE CONTROL connects an AI-generated wake request to a PC that is shut down or sleeping. The AI app sends a message containing the wake trigger. An alert on the Apple device at home starts the Relay shortcut; a second Apple device asks you to approve the request. Only after approval does the home device send the Wake-on-LAN packet.

The AI requests startup; it does not directly control the PC. Remote desktop control after startup is not part of the current release.

## How it works

```mermaid
sequenceDiagram
    participant AI as AI app
    participant Notify as Notification app (e.g. Gmail)
    participant Home as Apple device at home
    participant User as Approval device
    participant PC as Home PC

    AI->>Notify: Send message containing Wake-
    Notify-->>Home: Show alert
    Home->>User: Request approval
    User-->>Home: Approve or reject
    alt Approved before timeout
        Home->>PC: Send Wake-on-LAN packet
        PC-->>User: Starts up
    else Rejected or timed out
        Home->>Home: Stop request without waking PC
    end
```

### Agent trigger contract

- The configured AI app sends a message whose text includes the prefix `Wake-`; Gmail is the recommended notification app in the current guide.
- The current workflow does **not** authenticate or allowlist the original sender. A matching `Wake-` alert from any sender can start an approval request.
- The alert is only a trigger. The approval on the second device is the actual gate before Wake Executor sends a packet.
- A random six-digit code is used as a temporary handoff value in `wake.txt`. It expires and is deleted after 30 seconds.
- If you do not approve in time, the code expires and the PC is not woken. Start a new request to try again.

## Why two Apple devices?

The home device needs to stay on the home network to send the local Wake-on-LAN packet. The second device stays with you and provides a separate approval step. An iPhone and iPad can be used in either role where supported.

There is no documented one-device remote setup in this release: carrying the only device away from home leaves no device on the local network to send the packet, and using it at home removes the separate approval device.

## Requirements and operation

- Two Apple devices with **iOS 27 / iPadOS 27**, as targeted by the current setup guide, and Apple Shortcuts installed.
- Keep the home device powered on, connected to the home network, and preferably plugged into power.
- Enable notifications for the configured AI notification app and Messages. Focus or Do Not Disturb can silence or hide alerts and delay approval; allow these apps during the relevant Focus and test the automation.
- Messages delivery can use iMessage or SMS depending on the devices, account settings, and carrier. The shortcuts use the configured phone numbers; the setup does not document a shared Apple Account requirement. Carrier charges may apply to SMS.
- A PC with Wake-on-LAN enabled in firmware and network-adapter settings. The home Apple device and PC must be reachable on the same local network; Ethernet is generally the most reliable configuration.
- WebSSH on the home device to send the Wake-on-LAN packet.

### WebSSH

[WebSSH on the App Store](https://apps.apple.com/us/app/webssh-sysadmin-toolbox/id497714887) is free to install. The US App Store listing currently shows a **US$15.00 one-time WebSSH PRO purchase**; prices and availability vary by storefront. The app supports a free tier with one saved connection.

For current OS support and the full install guide, see the [WAKE CONTROL website](https://wake-control.vercel.app/).

## Install

1. Download the three original `.shortcut` files from the [canonical shortcut folder](shortcuts/).
2. Transfer them to the assigned Apple devices and open each file in Apple Shortcuts.
3. Configure the highlighted fields in Shortcuts using your own app, phone numbers, and PC network details.
4. Set up the Shortcuts automations described in the [website guide](https://wake-control.vercel.app/).
5. Enable Wake-on-LAN on the PC and test the workflow with an approval request.

The website is the visual setup guide. This GitHub repository is the **source of truth for the original shortcut files and their version**. If website downloads differ from the files here, use the repository versions.

## Shortcut files and version

| File | Role |
| --- | --- |
| [Wake Request Relay](shortcuts/Wake%20Request%20Relay.shortcut) | Detects the configured `Wake-` trigger, creates a temporary six-digit handoff code, and sends the approval request to the second device. |
| [Wake Approval](shortcuts/Wake%20Approval.shortcut) | Presents the approval prompt and returns the user's decision to the home device. |
| [Wake Executor](shortcuts/Wake%20Executor.shortcut) | On an approved request, uses WebSSH and the configured MAC address, broadcast address, and port to send the Wake-on-LAN packet. |

**Shortcut bundle version:** 1.0.0  
**Last updated:** 2026-12-30

The version above identifies this repository's published bundle baseline; it is documentation metadata and is not embedded inside or used to alter the original shortcut files. For the full step-by-step action outline, trigger behavior, and troubleshooting, see [SHORTCUTS.md](SHORTCUTS.md).

## Security notes

- The `Wake-` text trigger is not sender authentication. Any sender able to produce a matching alert may start an approval request.
- Review the request on the second device before approving. Approval is the effective protection against an unwanted wake.
- Keep phone numbers, MAC addresses, and network details private. Do not commit personalized shortcut exports.
- Wake-on-LAN only starts a compatible PC; it does not provide remote access by itself.

## Developer goals

These are future goals, not features available in the current release:

- **Android support:** explore an Android companion workflow for wake requests and approvals, while keeping explicit user approval.
- **Continue AI-assisted work after wake:** let a user-authorized AI workflow resume a task on the PC after startup through a separately secured remote-access component.
- **Improve security:** add sender/request authentication and replay protection, protect device and network configuration, and make approvals and wake events easier to audit.

## For developers

This repository contains the original shortcut bundle and project documentation. The website is hosted separately and provides the visual setup guide; this repository remains the canonical source for shortcut versions.

When improving the project, preserve the approval-before-wake behavior, document any change to the trigger contract, and avoid committing personal device or network configuration. Open an issue with a reproducible description before proposing a larger workflow change.

## License

Distributed under the [GNU General Public License v3.0](LICENSE).
