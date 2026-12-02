# SPC system overview

| Component | Purpose |
| --- | --- |
| WebServer and web portal | Manage agents, review events and alerts, and audit administrative changes |
| Agent | Collect metrics and events from managed machines and enforce policies |
| Windows Credential Provider | Require an additional verification step for console sign-in, RDP sign-in, and Windows unlock |
| Mobile app | Monitor servers and perform operations allowed by the user's permissions |

The portal displays agent availability, CPU load, memory usage, and free disk space. On Windows, administrators can also inventory user accounts, manage SPC access policies, and control Remote Desktop. Sign-in policies can use TOTP or Telegram as a second factor. Available operations depend on the platform, installed components, and user permissions.

The server and agent use SQLite by default. After enrollment, each agent authenticates with its own client certificate and short-lived tokens.

[Installation and configuration](install-windows.md) · [Home](../README.md)