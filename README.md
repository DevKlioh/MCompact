<p align="center">
  <img src="assets/images/mcompact-hero.png" alt="MCompact — All-in one core plugin" width="100%">
</p>

<h1 align="center">MCompact</h1>
<p align="center"><strong>All-in one core plugin</strong></p>
<p align="center">
  <a href="https://devklioh.github.io/MCompact/"><img src="https://img.shields.io/badge/Official-Wiki-56852D?style=for-the-badge" alt="Official Wiki"></a>
  <a href="https://discord.gg/D9NkMAMTd3"><img src="https://img.shields.io/badge/Join-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Version-0.0.2-80502D" alt="Version 0.0.2">
  <img src="https://img.shields.io/badge/Paper%20%2F%20Purpur-26.3%2B-56852D" alt="Paper / Purpur 26.3+">
  <img src="https://img.shields.io/badge/Java-25-C28A39" alt="Java 25">
  <img src="https://img.shields.io/badge/Clients-Java%20%26%20Bedrock-466522" alt="Java and Bedrock">
</p>

## About MCompact

MCompact is an all-in-one Minecraft core plugin designed to simplify server management. It brings essential player utilities, economy, teleportation, administration, rewards, world management and mob optimization together in one customizable package, with support for Java and Bedrock communities.

## Plugin Versions & Changelogs

[Plugin Versions](https://devklioh.github.io/MCompact/versions/) · [Plugin Changelogs](https://devklioh.github.io/MCompact/changelogs/)

## Key features

| Feature | What it offers |
| --- | --- |
| Player utilities | Flight, repair, nicknames, AFK detection and personal settings. |
| Teleportation | Homes, warps, spawn, RTP and teleport requests. |
| Economy | Multiple currencies, payments and supported external economy providers. |
| Administration | Staff tools, vanish, maintenance and inventory management. |
| Moderation | Bans, kicks, mutes, warnings and punishment history. |
| World management | Per-world settings, restrictions, time and weather. |
| Kits and rewards | Customizable kits, cooldowns, pricing and AFK rewards. |
| MobOptimizer | Configurable mob population limits and world overrides. |
| Crossplay menus | Java inventory GUIs and native Bedrock forms for eligible Floodgate players. |
| Customization | Configurable permissions, messages, menus and nine editable language files. |
| Storage | SQLite, MySQL and MariaDB support. |

## Why MCompact?

- Manage everyday server operations through one coordinated set of commands, menus and configurations.
- Use the built-in economy or connect a supported external provider without requiring a separate economy plugin for core features.
- Give Java and Bedrock players access to shared server features through interfaces suited to their clients.
- Control access through granular permissions, configurable settings and per-world options where supported.

Version 0.0.2 declares **164 commands and 234 permission nodes**. Availability depends on permissions, configuration and installed integrations.

## Requirements

| Requirement | Details |
| --- | --- |
| Server | Paper or Purpur 26.3+ (target platform) |
| Java | Java 25 |
| Additional plugins | None required for core features; integrations are optional. |
| Bedrock | Compatible Geyser/Floodgate setup for crossplay; Floodgate for native forms. |

## Getting started

1. Back up and stop your server.
2. Place `MCompact-v0.0.2.jar` in the `plugins/` folder.
3. Install any optional integrations you need.
4. Start the server and customize the generated configuration files and permissions.
5. Use `/menu` or `/help` to explore the available features.

## Optional integrations

No additional plugin is mandatory for MCompact's core features. Install integrations only when you need their functionality.

| Integration | Purpose |
| --- | --- |
| LuckPerms | Permission and group management integration. |
| PlaceholderAPI | MCompact placeholders for compatible plugins. |
| DiscordSRV | Discord integration. |
| Floodgate | Bedrock player detection and native forms. |
| Vault, Vault2, Vault2.0, VaultUnlocked | Supported economy bridge variants; choose the appropriate bridge for your setup. |
| ExcellentEconomy, PlayerPoints, CoinsEngine | Supported external economy integrations. |

Geyser is used for Java–Bedrock crossplay and is not a declared MCompact soft dependency. You do not need to install every economy integration together.

## Useful commands

| Command | Description |
| --- | --- |
| `/mcompact` | Plugin help and management actions. |
| `/menu` | Main player menu. |
| `/help` | Browse available commands. |
| `/utilities` | Player utilities menu. |
| `/adminmenu` | Administrative tools. |
| `/guimode` | Choose inventory or native Bedrock menu mode. |
| `/balance` | View your currency balance. |
| `/pay` | Transfer currency to another player. |
| `/kits` | Browse available kits. |
| `/kitadmin` | Manage kit definitions. |
| `/sethome`, `/home`, `/rtp` | Save homes and use teleportation features. |

| `/setprivate` | Protect and share containers. |
| `/killall` | Clear eligible mobs in loaded chunks. |
| `/mcompact version` | View the installed plugin version. |

Commands are permission-controlled. See the Wiki for complete syntax and permission nodes.

## Java & Bedrock compatibility

Java players use inventory-based menus. Eligible Floodgate players can use native Bedrock forms for supported actions, including teleportation requests and payments. Some inventory-based actions still use inventory interfaces. Both client editions share the same underlying server features and permission checks.

## Economy & existing servers

MCompact provides a built-in economy and supports external providers. When a supported external economy is selected, MCompact uses that provider's balances and currencies for supported operations while handling its own economy commands.

If you already use an economy or another core plugin, review provider settings and overlapping commands before switching. Back up player data and balances first; do not assume automatic migration from another plugin.

## Configuration & languages

Customize the generated files in `plugins/MCompact/`, including the main `config.yml`, messages, administrative settings, menus, integrations, storage and per-world mob settings. SQLite is the default storage option; MySQL and MariaDB are supported alternatives.

Available language files: English, Japanese, Simplified Chinese, Russian, Hindi, Indonesian, Filipino, Brazilian Portuguese and Spanish. Select the language in the configuration and customize messages as needed. Some interface text may remain in English.

## Before updating

- Back up your configuration, databases and player data.
- Review the Wiki and release information for configuration or compatibility changes.
- Stop the server before replacing the JAR, then restart and check the console.
- Test permissions, economy transactions and important features before reopening a production server.

## Documentation & support

Visit the official Wiki for installation guides, configuration, commands, permissions, modules, placeholders, integrations and frequently asked questions.

- **[Official MCompact Wiki](https://devklioh.github.io/MCompact/)** — Complete documentation and guides.
- **[Join our Discord community](https://discord.gg/D9NkMAMTd3)** — Plugin support, questions, feedback and community discussions.

### Reporting an issue

When requesting support, include your MCompact version, server software and version, Java version, relevant integrations, steps to reproduce the issue and any relevant console errors. Remove passwords, database credentials and other private information before sharing logs or configuration files.

---
<p align="center"><img src="assets/images/mcompact-logo.png" width="100" alt="MCompact logo"></p>
<p align="center"><strong>MCompact — All-in one core plugin</strong><br>Developed by Klioh_</p>
