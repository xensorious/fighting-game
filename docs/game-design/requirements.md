# Confirmed requirements

## Platform and delivery

- Create a Nintendo DS video game.
- The intended way to play is Delta on iOS.
- Use the GitHub repository `xensorious/fighting-game` for the project.

## Planning process

- Establish the user's game framework before creating any game assets or code.
- Maintain written instructions for the things the user wants to add.

## Core game concept

- Genre: incremental 2D side scroller.
- Display the player's character on the Nintendo DS top screen.
- Present the character in a cinematic-style animation.
- The character endlessly runs to the right and encounters enemies.

The user's description: “an incremental 2d side scroller game where your character is displayed in the top screen in a sort of cinematic animation just endlessly running to the right and encountering enemies”.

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

## Bottom-screen shop and controls

- The bottom screen constantly displays the shop where gold can be spent.
- Support touch controls for the shop.
- Support L and R buttons for scrolling through shop tabs.
- Support all four D-pad directions (up, down, left, right) to navigate purchasable options.

## Item list ordering

- In each item's original list, show equipped items first, followed by other purchased items, followed by unpurchased items.
- Purchased items move ahead of unpurchased items whenever that list is viewed.
- Ordering within each of these groups has not yet been specified.

## Tentative ideas

- Cosmetics may also be purchasable with gold. This is a possibility, not a confirmed feature.

## Details not yet specified

- Whether movement or combat is automatic, and any player combat input.
- Combat mechanics and detailed enemy encounter behavior.
- Specific stat upgrades, behavior options, prices, rewards, and progression balancing.
- Which item categories have individual upgrade screens, and how behavior prices relate to character prices.
- Pet and NPC warrior companion behavior and limits.
- Shop tab organization and the button used to confirm purchases.
- Characters, setting, and specific visual style.

These are unspecified, not assumed requirements.
