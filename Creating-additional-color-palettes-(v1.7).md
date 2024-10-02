> *Written by [@miyavmeow](https://github.com/miyavmeow)*

## Creating additional color palettes

1. Click on the "Assets" text in the menu bar (the top left part, the one that has "File", "Edit", etc.)

![image](https://github.com/user-attachments/assets/425150e7-4e5c-4a2e-98f5-0baf7dce933a)

2. Go to "Create" > "ScriptableObjects" > "PlayerColorSet" (image 1)

   Optional: Move it to "Resources/Scriptables/PlayerColors" and rename it to your palette's number and name (something like "27 Acid"). This has no effect, besides keeping everything organized.

3. Click on the newly created palette asset to open it in the "Inspector" window.

4. Pick the colors you want for your palette. You can do this by clicking on the color in the "Inspector" window and choosing its values, or using the eyedropper to choose any color on your screen with your mouse. Note that the hat color will always be the same as the shirt color.

   Optional: If you want to have palettes that change depending on your character, change "Player" on "Element 0" to the character that the colors you have currently fits, to make the palette change for another character, click on the "+" symbol under "Element 0" this will create a new element, repeat step 4 again but for the other character that you want to pick and then change "Player" on "Element 1" to the other character you want

5. Open "GlobalController" (located in "Assets/Scriptables/Prefabs/"), find the "Skins" list in the inspector window, and click on the "+" below all the palettes, this will create a new entry in the list.

![image2](https://github.com/user-attachments/assets/25765c55-1994-4ce9-8f87-16ed6316b6cc)

6. Add the new color palette to the new empty list slot, either by clicking the circled dot symbol on the right of the empty slot, or "drag-and-drop"ing the newly created color palette from the assets folder into the empty slot.