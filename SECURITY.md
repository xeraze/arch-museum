# Security Policy

## About this repository

Source code of the Roblox game Archeology Museum (Luau) - digging excavation mounds, collecting artifacts, exhibiting them in the museum, in-game economy and NPC visitors.

## Supported Versions

Only the latest code on the default branch receives security fixes. Older versions, forks and archived copies are provided as-is.

## Reporting a Vulnerability

Please do not report vulnerabilities through public issues, pull requests or discussions.

Use GitHub's private vulnerability reporting: open the **Security** tab of this repository and click **Report a vulnerability**. Include:

- a description of the vulnerability and its potential impact;
- steps to reproduce or a proof of concept;
- affected files, endpoints or components, if known.

If the **Report a vulnerability** button is unavailable, contact the repository owner privately via their GitHub profile.

## Response

- Acknowledgement within 7 days.
- Status updates at least every 14 days until resolution.
- Fixes and disclosure timing are coordinated with the reporter.

## Scope

- Server-side validation gaps: duplicating coins or artifacts, unauthorized remote calls, tampering with saved player data.
- Logic exploits that let a player gain resources, unlock locations or place exhibits illegitimately.
- Client-server trust issues: anything a modified client can do to affect the server or other players.

## Out of Scope

- Gameplay balance issues and glitches without security impact.
- Cheating through third-party executors that affects only the cheater.
- Roblox platform issues - report them to Roblox.
