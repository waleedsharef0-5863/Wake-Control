# Shortcut reference

This document describes the three original Apple Shortcuts in this repository. It is a behavior guide, not reconstructed source: the downloadable `.shortcut` files remain the original signed files.

**Bundle version:** 1.0.0  
**Last updated:** 2026-12-30  
**Canonical source:** this repository's [shortcuts folder](shortcuts/). The website is the visual setup guide.

## Message and approval contract

1. The configured AI app sends a message that includes the literal prefix `Wake-`. Gmail is the recommended app in the current guide.
2. There is no sender allowlist in the documented workflow: any sender whose alert matches `Wake-` may start the Relay flow.
3. Relay creates a random six-digit handoff code and saves it temporarily as `wake.txt`.
4. The approval device receives a request over Apple Messages and prompts the user to approve or reject.
5. The handoff code expires and is deleted after **30 seconds**. If there is no approval before expiry, the request ends and no Wake-on-LAN packet is sent.
6. When the user approves in time, Executor sends the Wake-on-LAN packet to the configured PC through WebSSH. Approval is the security gate; the message prefix itself is not authenticated.

## What each shortcut does

### Wake Request Relay — home device

- Watches for the configured `Wake-` alert from the selected notification app.
- Creates a random six-digit code and writes it to the temporary `wake.txt` handoff.
- Sends a wake approval request to the phone number configured for the second device using Apple Messages.
- The temporary handoff expires after 30 seconds.

### Wake Approval — approval device

- Receives the request sent from the home device.
- Shows an approval prompt with approve and reject choices.
- Sends the decision back to the home device. A rejection ends the flow; an approval allows the executor stage to continue while the handoff is valid.

### Wake Executor — home device

- Matches the approval response from the configured second-device phone number.
- Uses the configured PC MAC address, broadcast address, and Wake-on-LAN port (normally 9).
- Calls WebSSH to send the Wake-on-LAN magic packet on the local network.

## Device and notification setup

- **Why two devices:** the home device must remain on the local network to send the packet; the second device is with the user and gives a separate approval step. A second iPhone or iPad can fill that role. A one-device remote workflow is not documented.
- **Power and connectivity:** keep the home device powered on and connected to the home network. Plugging it into power is recommended for reliability.
- **Focus / Do Not Disturb:** these modes may silence or hide the AI-app and Messages alerts. Allow both apps in the relevant Focus and test the automation. A silenced alert can delay a user's response until the code expires.
- **Messages:** the shortcuts use configured phone numbers. Delivery may use iMessage or SMS according to account/device/carrier availability; SMS may incur carrier charges. The current setup guide does not specify that both devices must share an Apple Account.
- **OS:** the current website targets iOS 27 and iPadOS 27. Check its Requirements page before installation because the supported target may change.

## WebSSH

[Install WebSSH from the App Store](https://apps.apple.com/us/app/webssh-sysadmin-toolbox/id497714887). It is free to install with a free tier that allows one saved connection. The US storefront currently lists WebSSH PRO as a one-time US$15.00 in-app purchase; storefront pricing can vary.

## Troubleshooting

| Symptom | Checks |
| --- | --- |
| PC does not start | Confirm Wake-on-LAN is enabled in BIOS/UEFI and the network adapter's power settings; verify the PC supports wake from its current shutdown state; recheck the MAC, subnet broadcast address, port, and local network. Ethernet is usually more dependable than Wi-Fi for Wake-on-LAN. |
| Wake alert does not arrive | Confirm the AI app sent a message containing `Wake-` to the configured destination; allow its notifications; check Focus/Do Not Disturb and the app's notification settings; verify the Relay automation is enabled and the home device is online. |
| Approval request does not arrive | Check the configured phone numbers and Messages delivery on both devices. Determine whether the route is iMessage or SMS and confirm the recipient can receive it. |
| Approval is not returned in time | The six-digit handoff expires after 30 seconds and is deleted. Start a fresh request and approve promptly. |
| WebSSH fails to send | Open WebSSH on the home device and verify the shortcut's WebSSH action, selected tool/options, and local-network permissions. |

## Release notes

The repository bundle version is a release label for the three files together. It does not rewrite the files or inject version text into them. Update the version and date here and in README whenever a new set of original shortcut files is published.
