# Changelog

## 1.0.0

### PortalSync 1.0.0 — first public release

- Game chat on Discord, under each player's name and head

- Joins, leaves and a first-join message

- Advancements, deaths (with the real death message) and boss kills (configurable list, modded bosses included)

- Command logs for staff (off by default): every command or a list, private messages optional, never passwords

- Server online / offline

- Webhook mode: up to 3 channels (chat, events, logs)

- Bridge mode: connects to a Discord bot (Aelyx on request, or your own bot with the public protocol), Discord messages shown in game, server status and player statistics

- Everything configurable in `config/portalsync-common.toml`: events, texts, language (English / French)

- No pings possible from the game; messages blocked by a mute mod are not sent

- `/portalsync status` and `/portalsync reload` (operators)

- Server-side only, also works in singleplayer, no impact on TPS

- Minecraft 1.16.5, 1.19.2, 1.20.1 (Forge, Fabric) and 1.21.1 (Forge, NeoForge, Fabric)
