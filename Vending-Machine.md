**THIS PAGE IS OUTDATED!**

## Goals
- simple/few interactions as possible
- avoid complicated "playing price tag" (moonlighter)
- place to "dump" items for value

## How To
- The player is shown a GUI with slots and the MCs inventory
- Items can be placed from the inventory in the machine by drag and drop
    - whether one item at a time or a full stack has to be defined in inventory  

<img width="469" alt="Bildschirmfoto 2024-10-27 um 10 48 03" src="https://github.com/user-attachments/assets/e8f3b591-6923-40f3-b281-b50f91921f58"><br>

- when an item is placed in the vending machine a horizontal slider will pop up

<img width="344" alt="Bildschirmfoto 2024-10-27 um 10 49 37" src="https://github.com/user-attachments/assets/b189fcc2-93b5-430f-8e48-f334a93e302c"><br>
<img width="355" alt="Bildschirmfoto 2024-10-27 um 10 49 54" src="https://github.com/user-attachments/assets/c56d0157-5b34-4702-a6b0-2de36bb03d08"><br>


- the slider will adjust the intended sales price
- the slider has an emoji face that changes depending on the price the player chooses  
- 0% and 100% have to be defined by balancing but can start with 0% = 1 currency and 100% = 500 currency
- low prices (<=25%) 
    - will result in a happy face
    - MC dialogue/thought will say something like "...is this charity?"
- high prices (>=75%) 
    - will result in a not-happy face
    - MC dialogue/thought will say something like "I'm a goddess after all!"
- the emoji face/price tag will impact the faith system (how much extra faith the goddess will get)
- minimum price is at least 1 (currency)

## Sales
- Towns people will occasionally come by and buy Items
    - NPC walks to vending machine
    - when vending machine is the closest Interactable, NPC interacts
    - NPC removes first (or random) Item from the vending machine 
        - each time: sell 10% of stock but at least 1 item
        - does it get deleted?
    - goddesses wallet gets added the amount of the item's sale price
    - optional dialogue appears over the NPCs head 
    - X amount of faith gets added to goddesses faith system
    - NPCs don't need to have wallets on their own
- "occasionally" meaning: 

Optional: Upgrades may enable more sales per day