# Confirmed requirements

## Platform and delivery

- Create a Nintendo DS video game.
- The intended way to play is Delta on iOS.
- Use the GitHub repository `xensorious/fighting-game` for the project.

## Planning process

- Establish the user's game framework before creating any game assets or code.
- Maintain written instructions for the things the user wants to add.

## Core game concept

- Genre: incremental 2.5D side scroller. This replaces the initial 2D direction.
- Enemy encounters need depth positioning so groups can occupy more than a single horizontal line. The user's reason for the change is to accommodate groups of roughly 10 enemies without lining them up like a train.
- The rendering technique, camera perspective, and exact depth/movement rules have not yet been specified.
- Display the player's character on the Nintendo DS top screen.
- Present the character in a cinematic-style animation.
- The character endlessly runs to the right and encounters enemies.

The initial description established cinematic endless rightward running and enemy encounters; the user subsequently changed the presentation from 2D to 2.5D.

## Enemy encounters

- Enemies appear both individually and in groups.
- Approximately 10 enemies is a tentative group-size reference, not a fixed maximum. Group sizes may be higher or lower depending on balancing.

## Gold and purchases

- Every enemy killed drops gold.
- Dropped gold is automatically collected.
- Gold can be spent on character upgrades, new pets, and new NPC warrior companions.

## Item upgrades and behavior customization

- First purchase a new item, then select/click that owned item to open its own upgrade screen.
- The item's upgrade screen allows the player to boost stats and customize behavior.
- Behavior customization includes purchasing different targeting modes and attack patterns; additional behavior types may be specified later.
- Each behavior option is a one-time purchase.
- Each behavior has a set price relative to the purchase price of the character itself. The exact pricing relationship has not yet been specified.
- The term “item” is retained from the user's description. Which purchasable categories support this flow has not yet been specified.

## Store tabs and controls

- Group purchasables into store tabs, including Weapons | Armor | Pets | Companions | Abilities.
- Support L and R buttons for cycling through store tabs.
- Support touch controls for the shop.
- Support all four D-pad directions (up, down, left, right) to navigate purchasable options.
- Show named category tabs at the edge of the shop screen.
- Open the shop using the Shop button on the Equipment page; B closes the shop.

## Bottom-screen page navigation

- Provide three main pages: Controls, Equipment, and Settings.
- Support L/R navigation between these pages, including while on the Controls page.
- Make L/R navigation controls available on the bottom-screen Controls page as well.
- Unlike the shop, do not display named tabs at the screen edge for this main-page navigation.

## Equipment page

- Let the player change equipped items, pets, and other loadout choices.
- Provide six buttons in a two-column by three-row layout for Weapons, Armor, Pets, Companions, Abilities, and Shop. Exact placement within the grid has not yet been specified.
- Support up, down, left, and right D-pad navigation.
- Selecting Shop opens the shop page; B closes the shop.

## Settings page

- Include audio toggles and sliders.
- Include an on/off toggle for automatic ability activation.
- Exact audio controls and automatic ability activation rules remain unspecified; additional settings may be defined later.

## Bottom-screen combat interaction

- The bottom-screen Controls page provides buttons that let the player interact with the action on the top screen.
- Provide five ability slots, allowing five abilities to be equipped at once.
- Abilities are attacks or support techniques that the player can manually activate when ready, subject to cooldowns.
- These controls should give the player things to do between purchases rather than only watching and waiting for gold.

## Attack button and sustained tapping

- Provide a button the player can repeatedly tap/click to increase the character's attack.
- Reward fast clicking sustained over time: the damage multiplier gradually increases as the player keeps clicking rapidly.
- When the player stops clicking, the accumulated multiplier is lost.
- Growth rate, maximum multiplier, required clicking speed, stop-detection timing, and exact reset behavior are not yet specified.

## Item list ordering

- In each item's original list, show equipped items first, followed by other purchased items, followed by unpurchased items.
- Purchased items move ahead of unpurchased items whenever that list is viewed.
- Ordering within each of these groups has not yet been specified.

## Tentative ideas

- Cosmetics may also be purchasable with gold. This is a possibility, not a confirmed feature.

## Details not yet specified

- Whether movement and baseline combat are automatic; manual ability activation and attack-button interaction are confirmed.
- Combat mechanics and detailed enemy encounter behavior.
- Specific stat upgrades, behavior options, prices, rewards, and progression balancing.
- Which item categories have individual upgrade screens, and how behavior prices relate to character prices.
- Pet and NPC warrior companion behavior and limits.
- Final store tab organization and the button used to confirm purchases.
- Exact Equipment grid positions, detailed equipment selection flow, and page-navigation wrapping/order.
- Specific audio settings and rules for automatic ability activation.
- Specific abilities, cooldowns, activation controls, and ability-slot layout.
- Attack-button multiplier balancing and the timing for losing it after clicking stops.
- Characters, setting, and specific visual style.

These are unspecified, not assumed requirements.
