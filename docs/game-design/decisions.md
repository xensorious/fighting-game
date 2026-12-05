# Design decisions

## 2026-12-05 — Plan before implementation

User confirmed that the game framework must be established before creating assets or code. Maintain the specification in this folder. Implementation is awaiting user authorization.

## 2026-12-05 — Replace the always-visible shop

The user withdrew the requirement that the bottom screen always display the shop. The bottom screen now provides combat interaction through five equipped ability slots and a repeatedly clickable attack-boost button. The store remains part of the design, with category tabs navigable using L/R; how it is opened and closed remains unspecified. Sustained rapid clicking gradually increases a damage multiplier, which is lost when clicking stops.

## 2026-12-05 — Define page navigation and shop access

Main bottom-screen pages are Controls, Equipment, and Settings, navigated using L/R without named edge tabs. Equipment has a two-column, three-row category-button grid including Shop. Shop opens from that button and closes with B; this resolves the previously unspecified shop access. Settings includes audio toggles/sliders and an automatic ability activation toggle.

## 2026-12-05 — Replace 2D with 2.5D

The user changed the game from a 2D side scroller to a 2.5D side scroller so enemy groups can spread into depth instead of forming one horizontal line. Rendering technique, perspective, and precise movement rules remain undecided.
