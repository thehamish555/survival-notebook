## 1.8.0 – Feature
- Works with Minecraft 26.4 and 26.4.1. For 26.3, keep using version 1.7.1.
- Fix: statistics from singleplayer worlds reach the Stats tab. Minecraft had moved the file they're saved in, so they weren't found.
- Fix: zooming far out on a big map keeps every part of it on screen, instead of loading the same parts over and over.
- Fix: on the Enchants tab, Add item no longer covers the View button on smaller screens.
- The To-Do search box lines up with the list when it's on its own row.

## 1.7.1 – Fix
- Share play time is its own setting in Settings > Sync & privacy. Your time played counts in the weekly recap even with Share position off, and turning it off stops counting it while you still show on the map.
- Deleting a place that came from Xaero's Minimap or JourneyMap (in game or on the website) deletes the waypoint there too, so the next sync doesn't bring it back.
- Places, Farms and To-Do: the search box no longer overlaps the buttons on narrow screens or big GUI scales. It moves to its own row when there isn't room.

## 1.7.0 – Feature
- Notifications: the mod no longer writes in chat. Everything it tells you pops up as a toast, and the bell in the notebook's top right keeps a list of it, with a red count of what you haven't seen. Problems show in red.
- Weekly recap: what your team did this week shows on the Home tab, and on Sunday from 7pm a toast sums up the week. Turn it off in Settings > Overlays.
- Works with Xaero's Minimap and JourneyMap: choose whose waypoints show in the world in Settings > Overlays (Ours, the minimap's or Off). The minimap itself keeps showing everything.
- Your notebook's places show on Xaero's Minimap and JourneyMap, on the minimap and the full map. JourneyMap shows each place's icon. Xaero's can't show icons, so it shows their initials in a colour close to their category's. They aren't saved into the minimap's own waypoints, and places that came from the minimap aren't added twice.
- Waypoints in the world show the name and the distance on separate rows.
- Fix: the waypoints setting no longer mentions a beam.

## 1.6.0 – Feature
- Waypoints in the world: your notebook's places show on screen where they are, with their icon and the distance. Look at one to see its name. They go away once you're within 16 blocks. Turn them off in Settings > Overlays.
- Places can have their own icon: press the icon beside the name when editing a place. Places without one keep their category's icon.
- If you sync places with Xaero's Minimap or JourneyMap, places it already shows are skipped so nothing appears twice. Places from teammates, places you added yourself and waypoints you've hidden in the minimap still show.
- Time played and distance travelled now count towards the weekly recap on the website (with Share position on).

## 1.5.0 – Feature
- Getting started: the first time you open the notebook, press Link this game. The website opens with a code to approve, and the game connects by itself, with no token to copy. Pasting a token in Settings still works.
- Recent activity on the Home tab shows each change's section icon and marks changes made in game, and clicking one opens that section, like on the website.
- Members show their own skin again instead of Steve.
- Stats lists line up: every bar is the same length, whatever the number beside it.
- Settings: the text and the On/Off buttons sit in the middle of each row.
- The icon picker is much smoother, and the icons sit in the middle of their boxes.
- Places: the Convert button has room around it, and the move up and down arrows are closer together.
- The notebook's own logo in the corner instead of a book and quill.

## 1.4.2 – Fix
- Coloured potions and tipped arrows are named like on the website, such as Potion of Fire Resistance.

## 1.4.1 – Feature
- Map tab: the notebook's shared map in game. Drag to move, scroll to zoom, click a place (or its name) to track it and see the farms there, and right-click an empty spot to add a place there. Places use the same icons as on the Places tab, and a faint grid shows where nothing is mapped yet.
- Your team on the map, in game and on the website: everyone shows live with their own face and a pointer for where they're looking, and their last spot stays after they log off, dimmed, with when they were last seen. Turn it off with Share position in Settings > Sync & privacy.
- Shopping tab: what you're carrying, including shulker boxes, bundles and your ender chest, against what the notebook needs. Press I'll get it so everyone can see who's gathering it. Potions and tipped arrows count exactly.
- Stats tab, the same as the website's: time played, deaths, distance and more, plus lists like Most mined and Killed by. Vanilla statistics only.
- Item icons show everywhere, including the main menu, and coloured potions and tipped arrows from the website show in their colours.
- Map and Shopping have their own pixel icons, and small screens no longer overlap the map hint and shopping list header.
- You can point the mod at your own server with apiUrl in config/survival-notebook.json.

## 1.1.0 – Feature
- New commands: `/notebook` opens the notebook, `/notebook place <name>` saves where you're standing, and `/notebook todo <text>` adds a to-do for you. `/notebook todo 64 glass` also puts 64 glass on the shopping list.
- Paste coordinates: press F3 + C, then Paste in the place editor (or paste into a coordinate box). The dimension comes from what you copied. A plain `/tp x y z` uses the dimension you're in.
- Share inventory (on by default, in Settings > Sync & privacy): sends what you're carrying, including inside shulker boxes and bundles, for the website's new shopping list.
- Shopping tab: blocks for farms you haven't built (from their Litematica files), quantities on to-dos and books your gear needs, compared with what you're carrying, including shulker boxes and bundles.
- Share map (on by default): draws a map of the chunks around you as you explore and shows it on the website with your places as pins. No minimap mod needed. Turn it off in Settings > Sync & privacy.

## 1.0.2 – Fix
- Connects to the official server over HTTPS at notebook-api.hamish555.com, so your token is no longer sent in plain text.

## 1.0.1 – Fix
- Anything with only two choices (Show: Mine or Everyone, Theme, Items or Book list, and so on) is now a button that swaps between them. Dropdowns are only used for three or more.
- Farm tutorial links open the video with a click, and have a separate Edit button.

## 1.0.0 – First release

Survival Notebook puts your shared world notebook in Minecraft.

- **The notebook in game (`N`):** Home, Places, Enchants, Deaths, To-Do, Farms, Notes and Settings, with a dark or light theme. Everything on the website works here too, and changes sync both ways, live.
- **Places:** save where you are with `B`, in the right dimension. Convert between Overworld and Nether, copy coordinates, track a place, and import waypoints from Xaero's Minimap or JourneyMap.
- **Enchants:** your enchanted gear syncs automatically. See what each item can still get, switch enchants off per item, plan items you haven't made yet, and see the books you still need.
- **Deaths:** where you died, how, and what you lost, recorded automatically. Track the spot and it's marked recovered when you get back.
- **To-dos and farms:** see, add, claim and finish them, with icons, YouTube tutorials and Litematica files. An automatic "Build farms" to-do counts what's left.
- **Overlays:** a compass strip that points to your tracked place, and a small list of your open to-dos and the enchants you still need (`H` to toggle).
- **Stats:** your own vanilla statistics sync to the website's Stats tab.
- **A notebook per world:** joining a world or server uses the notebook with that name, or creates it.
- **Members and settings:** manage members, your nickname, sounds and what gets synced.
- **Search and reordering** on every list, and Mod Menu support.
- **Connects to the official server by default.** Just paste a token from the website's Account page.