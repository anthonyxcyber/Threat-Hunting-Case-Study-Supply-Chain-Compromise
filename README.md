# Threat-Hunting-Case-Study-Supply-Chain-Compromise
This repository documents a threat hunting investigation based on a simulated SOC scenario involving a supply chain compromise targeting an npm package. The objective was to validate threat intelligence, confirm Indicators of Compromise (IOCs), and reconstruct the attack chain using SIEM telemetry.
Threat Intelligence Summary

Issuer: TryDetectThis Intelligence
Classification: Internal – TLP:AMBER

The campaign targeted under-maintained open-source packages. The threat actor gained trust within a legitimate project and embedded malicious logic inside a seemingly benign update. Execution occurred automatically during package installation.
Hypothesis

A compromised third-party npm package was leveraged to gain initial access to the host. A malicious post-installation script executed obfuscated PowerShell to download a secondary payload and establish persistence via registry autorun keys.
Indicators of Compromise (IOCs)
Host-Based IOCs

NPM Package: healthchk-lib@1.0.1

Process Execution: powershell.exe -NoP -W Hidden -EncodedCommand

Downloaded File: %APPDATA%\SystemHealthUpdater.exe

Registry Path: HKCU\Software\Microsoft\Windows\CurrentVersion\Run

Registry Value Name: Windows Update Monitor

Script Artifact: postinstall entry in package.json

Network-Based IOCs

Download URL: http://global-update.wlndows.thm/SystemHealthUpdater.exe

Hostname: global-update.wlndows.thm

Protocol: HTTP

Port: 80
Data Sources

Sysmon Process Creation Events (Event ID 1)

Registry modification telemetry

Network traffic logs (HTTP/DNS)
Key Findings
Initial Access – Supply Chain Compromise

npm installation of healthchk-lib@1.0.1 triggered execution

Parent process: node.exe via npm-cli.js install

Execution – Malicious Post-Install Script

Code executed from within node_modules\healthchk-lib

PowerShell launched via cmd.exe without user interaction

Defense Evasion

PowerShell executed with:

-NoProfile

-WindowStyle Hidden

-EncodedCommand (Base64 obfuscation)

Payload Delivery

PowerShell used Invoke-WebRequest to download SystemHealthUpdater.exe

File staged in user AppData directory

Persistence

Registry Run key added under current user

Persistence masqueraded as a legitimate Windows Update component

Network Activity

Outbound HTTP traffic observed to attacker-controlled domain

Cleartext communication over port 80

Attack Chain Reconstruction

Initial Access – Compromised npm package installation

Execution – Malicious postinstall script

Defense Evasion – Encoded PowerShell execution

Payload Staging – Executable dropped to AppData

Persistence – Registry Run key creation

External Communication – HTTP traffic to attacker infrastructure

Conclusion

The investigation validated the hypothesis through confirmation of malicious package execution, PowerShell-based payload staging, and registry persistence. However, no additional post-compromise activity (such as lateral movement or privilege escalation) was observed within the available telemetry window.

This resulted in a partial validation, which reflects real-world threat hunting outcomes when visibility is limited.
Recommended Next Steps

Expand SIEM query time ranges

Correlate DNS and proxy logs

Hunt for lateral movement indicators

Monitor for re-execution of persistence mechanism

Skills Demonstrated

Threat intelligence analysis

IOC-driven threat hunting

SIEM log analysis

Attack chain reconstruction

Executive-level reporting

Disclaimer

This repository is based on a simulated environment for educational and professional development purposes. No real-world systems were impacted.
