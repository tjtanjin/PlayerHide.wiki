# Overview

Welcome to the plugin tutorial! PlayerHide is extremely lightweight with no dependencies and usage is also very straightforward - so this tutorial will be short and sweet!

# Initial Setup

The initial setup of the plugin is very simple. However, there is one small thing to take note of before you load up the plugin. As this item is typically intended for use in hub/events, the plugin by default sets a toggle item in slot 0 for players who join. This will override any other items at the slot so be careful if you have players with precious items!

# General Configurations

General options are found at the very top of `config.yml` under the **General Configurations** section and the fields are as listed below:
```
lang-file: en.yml
hide-on-join: true
particles: "NONE"
particle-count: 3
```
The plugin comes default with the English language. However, you can easily create a file in another language, drop it within the `lang` folder of the plugin and then update the `lang-file` field above in your `config.yml` to use the new file.

The `hide-on-join` field determines whether players should be hidden from others upon joining the server. `particles` and `particle-count` are used together to determine the particles used to replace a player with. If `particles` is set to **"NONE"**, then a player is fully hidden.

# Item Configurations

The item section can be found within the **Item Configurations** section. The fields provided are as listed below:
```
item-on-join: true
allow-drop: false
item:
  name: "&bPlayerHide Stick"
  slot: 0
  material: STICK
  enchanted: true
  lore:
    - "&6Right click &ato toggle!"
```
Although it looks lengthy, the fields are actually very straightforward! The `item-on-join` field determines if players are given the toggle item on join. If set to **false**, you can effectively ignore all other fields! Otherwise, `allow-drop` sets whether a player is allowed to throw/drop the toggle item while the `item` and its children attributes allow you to customize your toggle item.

# WorldGuard Integration

For server owners looking to **allow/deny** the use of PlayerHide in specific WorldGuard regions, there is a `apply-playerhide` flag that is automatically included if you have WorldGuard (**version 7+**) installed on your server **and** your server is running **1.13+**. By default, PlayerHide works in all worlds/regions but you can use the `apply-playerhide` flag to **allow/deny** usage within regions.

Note that if `apply-playerhide` is set to **deny**, players who enter the region will experience the following:
- Unable to use PlayerHide item
- Unable to use PlayerHide toggle commands
- Lose all existing PlayerHide state (if previously player was hiding other players, they will now be visible)

In summary, regions that **deny** `apply-playerhide` will behave as if the plugin does not exist.

# Commands & Permissions

The plugin comes with the following permissions and their associated commands/actions:

**Permission Nodes Recommended for Players:**
- `phide.help`
  - Command: /phide help
  - Description: list all commands
  
- `phide.toggle.self`
  - Command: /phide toggle
  - Description: toggle visibility for self

**Permission Nodes Recommended for Admins:**
- `phide.toggle.others`
  - Command: /phide toggle <name>
  - Description: toggle visibility for others

- `phide.reload`
  - Command: /phide reload
  - Description: reload the plugin

# Hex Color Codes
As of version **1.3.0**, the plugin also supports hex color codes throughout the plugin. An example usage for red (#ff0000) color in the reload message is as shown below:
- '#ff0000PlayerHide has been reloaded!'

Note that since `#` is now identified as a special character for hex color code, you will need to escape it with `\#` if you want to use `#` in your string without it being interpreted as a color code.

Normal minecraft color codes (e.g. `'&c'`) are still supported!