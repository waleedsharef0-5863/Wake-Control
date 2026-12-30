# WAKE CONTROL

<p align="center">
  <strong>Wake your PC remotely—with an approval step you control.</strong>
  <br />
  An AI app sends you a Wake message notification through an app such as Gmail. Your Apple Shortcuts workflow asks for your approval, then sends a Wake-on-LAN packet to your PC.
</p>

<p align="center">
  <a href="https://wake-control.vercel.app/"><strong>Project website</strong></a>
  ·
  <a href="https://github.com/waleedsharef0-5863/Wake-Control/blob/main/shortcuts.rar"><strong>Get the shortcut bundle</strong></a>
</p>

<p align="center">
  <img alt="License: GPL-3.0" src="https://img.shields.io/badge/License-GPL--3.0-blue.svg" />
  <img alt="Platform: Apple Shortcuts" src="https://img.shields.io/badge/Platform-Apple%20Shortcuts-111111.svg" />
  <img alt="Network: Wake-on-LAN" src="https://img.shields.io/badge/Network-Wake--on--LAN-0f9d76.svg" />
</p>

---

## What it does

WAKE CONTROL connects an AI-generated wake request to a computer that is powered off or sleeping. An AI app sends you a Wake message notification through an app such as Gmail. The notification reaches the Apple device at home, where a Shortcut starts the approval flow.

The AI requests a wake-up; it does not directly control the PC. A person approves the request on a second Apple device before the home device sends the packet.

## Request flow

```mermaid
sequenceDiagram
    participant AI as AI app
    participant Notify as Notification app (e.g. Gmail)
    participant Home as Apple device at home
    participant User as Your approval device
    participant PC as Your PC

    AI->>Notify: Send a Wake message
    Notify-->>Home: Show the Wake notification
    Home->>User: Ask for approval
    User-->>Home: Approve or reject
    alt Approved
        Home->>PC: Send Wake-on-LAN packet
        PC-->>User: Starts up
    else Rejected
        Home-->>Home: End the wake request
    end
```

## Requirements

- Two Apple devices running a supported iOS or iPadOS version. One stays on the home network; the other is with you.
- Apple Shortcuts on both devices.
- A PC with Wake-on-LAN enabled in firmware and network-adapter settings.
- WebSSH on the home device to send the Wake-on-LAN packet.
- An AI app that can send you a Wake message notification through an app such as Gmail. Gmail is recommended in the current setup guide.
- The PC and home device must be reachable on the same local network for Wake-on-LAN.

Check the [website](https://wake-control.vercel.app/) for the current setup instructions and supported OS versions.

## Install

1. Download [shortcuts.rar](https://github.com/waleedsharef0-5863/Wake-Control/blob/main/shortcuts.rar) and extract it.
2. Transfer the shortcut files to the assigned Apple devices.
3. Open each file in Apple Shortcuts and add it.
4. Follow the website’s setup guide to configure the highlighted fields and automations.
5. Enable Wake-on-LAN on the PC and verify the local network values for your own setup.
6. Test with an approval request before relying on the workflow.

The archive is a container for the shortcut files; it is not itself an Apple Shortcut.

## Security model

- Every wake request requires an explicit approval on the second device.
- The home device sends only a Wake-on-LAN packet after approval.
- Wake-on-LAN must be enabled on the PC and is subject to the PC’s hardware, firmware, and network support.
- Keep your email address, phone numbers, MAC address, network details, and personal automation values private. Do not commit personalized shortcut exports.

## Developer goals

These are future goals, not features available in the current release:

- **Android support:** explore an Android companion workflow for wake requests and approvals, while keeping the same explicit user approval.
- **Continue AI-assisted work after wake:** let a user-authorized AI workflow resume a task on the PC after startup through a separately secured remote-access component. Wake Control does not currently provide remote desktop control.
- **Improve security:** strengthen request authenticity and replay protection, protect device and network configuration, and make approvals and wake events easier to audit.

## For developers

This public repository currently contains the shortcut bundle and project documentation. The setup website is hosted separately at [wake-control.vercel.app](https://wake-control.vercel.app/); its source code is not currently part of this repository.

When improving the project, please include clear setup steps, preserve the approval-before-wake behavior, and avoid committing personal device or network configuration. Open an issue with a reproducible description before proposing a larger workflow change.

## License

Distributed under the [GNU General Public License v3.0](LICENSE).
