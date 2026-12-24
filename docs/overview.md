# SPC system overview

Power Service Control (SPC) gives administrators a central view of managed servers, security events, and Windows access policies.

## What you can do with SPC

- **Monitor servers.** Track agent availability, CPU load, memory usage, and available disk space.
- **Investigate events.** Review collected events and alerts in the web portal, configure responses, and audit administrative changes.
- **Manage Windows access.** Inventory user accounts, apply access policies, and manage Remote Desktop settings and sessions.
- **Protect Windows sign-in.** Use the optional Windows Credential Provider to require a second factor for console sign-in, RDP sign-in, or workstation unlock. Supported methods include TOTP and Telegram.
- **Monitor from a mobile device.** Use the mobile app to view server status and perform the operations allowed by your permissions.

## How it works

SPC WebServer hosts the administration portal and receives data from enrolled agents. The agent runs on each managed machine, collects metrics and events, and applies the policies available for that platform. After enrollment, each agent authenticates with its own client certificate and short-lived tokens. The server and agent use SQLite by default.

The Windows MSI and Ubuntu DEB install SPC Agent. A running SPC WebServer is required for enrollment and centralized management. The Windows Credential Provider is a separate component.

[Installation and configuration](install-windows.md) · [Home](../README.md)