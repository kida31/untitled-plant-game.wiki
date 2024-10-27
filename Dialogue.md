## GUI

<img width="371" alt="Bildschirmfoto 2024-10-27 um 11 08 50" src="https://github.com/user-attachments/assets/c7648bea-2b64-488e-b63b-35cdc2898aee"><br>
Draft

- Dialogue Box should be placed on the bottom of the screen with the reply options on top
- options can be switched between by pressing ‘W’ and ‘S’ keys and confirmed using ‘Enter’ or by clicking on the option
    - Selected option is highlighted with colour and selector indicator, the size is slightly bigger (maybe 2/3%?)
    - The option text can increase in width but not bigger than ~1/3 of the dialogue box (pi Mal Daumen!)
        - IF the text is longer than that the height is adjusted and the text wraps
    - Text is aligned on the left
- When user talks to an NPC  the portrait (if exists) and the name of the NPC (if exists) is shown
    - if name !exists: "???"
    - if portrait !exists: leave empty
    - depending on their mood the portrait changes
        - One paragraph of text has a corresponding emotion
            - {angry} “I don’t like how you try to milk our money!”
- (optional) Text box supports formatting (bold, italic, some colours)
- Text is written in type-writer animation
    - Should looks something like this [[Pokemon Smaragd Reference](https://youtu.be/HJmPYNtnOp4?t=139)](https://youtu.be/HJmPYNtnOp4?t=139) (Speed, Character by character)
    - Animation can be skipped by clicking any key, showing the full paragraph

## Dialogue without Interaction

<img width="371" alt="Bildschirmfoto 2024-10-27 um 11 08 20" src="https://github.com/user-attachments/assets/c417c6e7-a374-4cad-a919-4869bae93e6e"><br>

- NPCs can also say things without directly speaking to the player
    - e.g. Shop owner yells about cheap prices “Heute Melonen im Angebot!!”
- The text will be displayed as a speech bubble above the NPC
    - Speech bubble appears when player within range and disappears after X seconds
    - Disappearing animation: reduce opacity, [[easeOut](https://easings.net/#easeOutSine)](https://easings.net/#easeOutSine)
    - Appearing animation: [[easeOutElastic](https://easings.net/#easeOutElastic)](https://easings.net/#easeOutElastic), size increases

