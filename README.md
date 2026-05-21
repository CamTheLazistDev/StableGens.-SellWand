# SellWand

SellWand is a Paper 1.21.11 plugin that gives players a sell wand. Clicking a chest with the sell wand will sell the items inside of the chest. blocks the chest from opening while the wand is used, and applies only a same chest cooldown so players can move between different chests quickly.

## Features

- `/givesellwand <amount> [multiplier] [player]`
- `/sellwand give <player> <amount> [multiplier]`
- `/sellwand reload`
- `/sellwand multipliers`
- `/sellwand stats [player]`
- Configurable temporary shop prices
- Configurable messages, wand item, cooldown, and multiplier list
- MiniMessage gradients and hex color support
- Per-player same-container cooldown

## Requirements

- Paper 1.21.11
- Java 21
- Vault

## Permissions

- `sellwand.use` lets a player use sell wands
- `sellwand.command.give` lets a sender give sell wands
- `sellwand.command.reload` lets a sender reload config
- `sellwand.command.stats` lets a sender view stats
- `sellwand.admin` includes all admin permissions
