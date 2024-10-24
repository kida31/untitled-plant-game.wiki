# Inventory Game Design

Items that are on the ground are different from Items in the Inventory.
While Items have to have several properties that take up storage, Inventory Items are only supposed to be a miniature view of the actual item. It's basically like Windows Folder Links.

There are a limited number of slots and Items can be stacked up to 99.

On hover, Items have a description Box with text.

## Categories

The inventory has category tabs that show only the respective Items. The Player can switch Category Tabs by clicking on them (or use a button that we have to bind yet).
Categories so far:
- Seeds
- Herbs (harvested things)
- Medicine (crafted things)

## Visualizing

The HUD

![HUD_everything_closed](https://github.com/user-attachments/assets/f44a5ee8-1064-4804-a877-787734c8eb58)

Tools menu opened

![HUD_Tools_open](https://github.com/user-attachments/assets/9283097d-8448-4b37-aedb-fcdcc3983108)

Inventory Overlay when opened

![Inventory_Overlay](https://github.com/user-attachments/assets/1d86b928-649a-4a91-b30c-d23f535ab7d5)

- when opened drag and drop tools to reorganize (use Godot Drag and Drop, I heard its easy)


### Inventory overlay

- pressing the Inventory Button "I" opens and closes the inventory overlay
