# Changelog

## 1.1.0

\## PortalSync 1.1.0 — toutes les statistiques \- Mode Pont : le mod envoie maintenant \*\*toutes les lignes\*\* des statistiques des joueurs (blocs minés, créatures tuées, objets fabriqués, utilisés, cassés, ramassés, jetés, morts par créature, statistiques générales), boss de mods compris \- Nouveau réglage \`\[bridge\] fullStats\` (activé par défaut) pour n'envoyer que le résumé \- Protocole public : nouvelle capacité \`stats\_full\` et message \`player\_stats\_full\` (compatible avec les anciens bots) \- Minecraft 1.16.5, 1.19.2, 1.20.1 (Forge, Fabric) et 1.21.1 (Forge, NeoForge, Fabric)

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
