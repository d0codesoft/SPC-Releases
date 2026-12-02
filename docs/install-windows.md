# Install and configure SPC on Windows x64

## Prerequisites

- Windows x64 build 17763 or later, Windows PowerShell 5.1 x64, and local administrator rights. The PowerShell execution policy must allow the installer scripts to run.
- WebServer requires a trusted TLS certificate that matches the server DNS name and supports Server Authentication. Install it in `LocalMachine\My` and grant SYSTEM access to its private key.
- To issue agent client certificates, prepare a separate issuing CA in PFX format with its private key. The server must trust the issuing CA chain, and agents must trust the server's TLS certificate chain.
- Allow administrators to reach TCP 7443 and agents to reach TCP 7228 (HTTPS with HTTP/2). The local health check uses TCP 5226 on loopback.

## Install WebServer

1. Download the Windows x64 installer and its SHA-256 checksum from the same [release](https://github.com/d0codesoft/SPC-Releases/releases). Run `Get-FileHash -Algorithm SHA256 -LiteralPath '<path to EXE>'` and compare the result with the published checksum.
2. Run the installer with administrator rights. Select **WebServer** and **Production**. Enter the DNS name, ports, and TLS certificate thumbprint. If you plan to enroll agents, specify the issuing CA PFX and use the installer's protected password input.
3. Run `Get-Service SPC.WebServer` to check the service. Open `https://spc.example.com:7443/`, replacing the example hostname with your server's DNS name.

Use the `admin` account for the initial sign-in. The initial password is stored in protected storage on the server. The installed script retrieves it as a `SecureString` from an elevated PowerShell session.

```powershell
$metadata = Get-ItemProperty 'HKLM:\Software\SPC\Installer'
$config = Join-Path $metadata.DataRoot 'Deployment\installer-deployment.json'
$portalPassword = & "$($metadata.PackagePath)\Scripts\Get-DeploymentAdminPassword.ps1" -ConfigurationFile $config
```

## Install and enroll an agent

1. Configure an active tenant on the server. To create one, add an entry with an `Id` (a unique GUID) and a `Name` to the `AgentEnrollment:Tenants` array. Restart WebServer.
2. In the web portal, open `/agents/new`, select a tenant, and create a one-time invitation.
3. On the target machine, run the installer with administrator rights, select **Agent**, and enter the agent endpoint, such as `https://spc.example.com:7228`. If you defer enrollment, the service remains stopped and is set to manual startup. To complete enrollment, create a protected invitation file on that machine and rerun the installer.

```powershell
$metadata = Get-ItemProperty 'HKLM:\Software\SPC\Installer'
$secretFile = Join-Path $metadata.DataRoot 'InstallerInput\enrollment.protected'
$token = Read-Host 'One-time enrollment invitation' -AsSecureString
& "$($metadata.BridgePath)\Protect-InstallerSecret.ps1" -OutputPath $secretFile -EnrollmentToken $token
$token.Dispose()
```

Use a dedicated output directory because the helper restricts access to it. Pass the protected file path to the installer using `/SPC_SECRET_FILE`. Run `Get-Service SPC.Agent`, then verify in the portal that the agent is connected and reporting data.

To install **Credential Provider**, enroll and start the agent first, then explicitly approve the component in the installer. Verify sign-in, unlock, and RDP on a test machine with an alternative way to sign in.

## Configuration, diagnostics, and upgrades

- Open `/server-settings` in the web portal to manage WebServer settings. Restart the service after changing network listeners.
- With the default installation paths, the active JSON configuration files are under `C:\ProgramData\SPC\WebServer\Config` and `C:\ProgramData\SPC\Agent\Config`. Keep passwords, tokens, and private keys in protected storage.
- Installer and WebServer logs are under `C:\ProgramData\SPC\Logs\Installer` and `C:\ProgramData\SPC\Logs\WebServer`. Agent events appear in the Windows **Application** event log.
- Before upgrading, read the release notes and back up the configuration, databases, and protected data. Run the new installer and choose to upgrade the existing installation.

[System overview](overview.md) · [Home](../README.md)