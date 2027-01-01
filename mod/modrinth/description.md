The Survival Notebook started as a [Google Doc](https://docs.google.com/document/d/15VNRKJesjP7A0FDlRrsDB0WY5qDmhzMCTNeDty1kDus) my friends and I have used since 2022 to keep track of our worlds: coordinates, enchantments, farms and to-dos. This mod and its website turn that doc into something that keeps itself up to date while you play.

Your notebooks live on the website, **[notebook.hamish555.com](https://notebook.hamish555.com)**. Sign in there, make a notebook for your world, and connect the mod with a token from your [Account page](https://notebook.hamish555.com/account).

![The Map tab in game, with places and teammates](https://raw.githubusercontent.com/thehamish555/survival-notebook/e2fff98e6c15272a15092f80f8e099fe87c60171/mod/modrinth/images/mod-map.png)

## What it does

- **Places:** save where you are with one key, sort places by category, and track one with a compass bar at the top of the screen.
- **Waypoints:** your places show on screen in the world with their icon and the distance. Places your synced minimap already shows are skipped.
- **Map:** a shared map of everywhere your group has explored, with your places and your team on it. Drag to move, scroll to zoom, click a place to track it, and right-click to add one.
- **Team:** see where everyone is, live, with their own face. People who have logged off stay where they left, dimmed.
- **Gear:** keeps a list of your enchanted gear and shows which enchantments each item is still missing.
- **Shopping list:** adds up what your unbuilt farms (from their [Litematica](https://modrinth.com/mod/litematica) files), to-dos and gear still need, and compares it with what you're carrying, including shulker boxes, bundles and your ender chest.
- **Stats, deaths, to-dos and notes**, shared with the website, where your friends can see and edit everything too.

![The to-do overlay and compass bar while playing](https://raw.githubusercontent.com/thehamish555/survival-notebook/e2fff98e6c15272a15092f80f8e099fe87c60171/mod/modrinth/images/mod-world.jpg)

![The shopping list in game](https://raw.githubusercontent.com/thehamish555/survival-notebook/e2fff98e6c15272a15092f80f8e099fe87c60171/mod/modrinth/images/mod-shopping.png)

## The website

Everything in the mod is on the website too, so the whole group can plan from a browser, even when they're not playing.

![The same notebook's map on the website](https://raw.githubusercontent.com/thehamish555/survival-notebook/e2fff98e6c15272a15092f80f8e099fe87c60171/mod/modrinth/images/web-map.png)

![The notebook's home page on the website](https://raw.githubusercontent.com/thehamish555/survival-notebook/e2fff98e6c15272a15092f80f8e099fe87c60171/mod/modrinth/images/web-home.png)

## Keybinds

| Key | What it does |
| --- | --- |
| N | Open the notebook |
| B | Add a place where you're standing (opens the editor) |
| H | Show or hide the to-do overlay |
| Not set | Quick-save a place with no editor (set it in Controls) |

| Command | What it does |
| --- | --- |
| `/notebook place <name>` | Saves where you're standing as a place |
| `/notebook todo <text>` | Adds a to-do |

## Good to know

- Client side only. Needs [Fabric API](https://modrinth.com/mod/fabric-api) and Minecraft 26.4 or 26.4.1.
- Signing in to the website uses your Google account.
- Sharing your position, map, inventory and stats is on by default and can each be turned off in the mod's Settings.
- Works alongside [Xaero's Minimap](https://modrinth.com/mod/xaeros-minimap) and [JourneyMap](https://modrinth.com/mod/journeymap), and can sync places with their waypoints.
