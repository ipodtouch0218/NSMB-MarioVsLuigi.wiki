> *Written by [@IvythePoS](https://github.com/ivythepos)*

**Note: If you don't know anything about coding, this tutorial might not be for you.**

## List of default button bindings that may interfere with the gameplay:

<table>
  <tr>
    <th>Action</th>
    <th>Keyboard</th>
    <th>Gamepad</th>
  </tr>
  <tr>
    <td colspan="3">Player</td>
  </tr>
  <tr>
    <td>Move</td>
    <td>WASD / Arrow Keys</td>
    <td>Left Stick / D-Pad</td>
  </tr>
  <tr>
    <td>Jump</td>
    <td>Space / Z</td>
    <td>A / B Buttons</td>
  </tr>
  <tr>
    <td>Sprint</td>
    <td>Shift / X</td>
    <td>X / Y Buttons</td>
  </tr>
  <tr>
    <td>Powerup Action</td>
    <td>E / C</td>
    <td>Right Shoulder / Right Trigger</td>
  </tr>
  <tr>
    <td>Reserve Item</td>
    <td>Q / V</td>
    <td>Left Shoulder / Left Trigger</td>
  </tr>
  <tr>
    <td>Reserve Item</td>
    <td>Q / V</td>
    <td>Left Shoulder / Left Trigger</td>
  </tr>
  <tr>
  <td colspan="3">UI</td>
  </tr>
  <tr>
    <td>Show Scoreboard</td>
    <td>Tab</td>
    <td>(Select/View)</td>
  </tr>
  <tr>
    <td>Pause</td>
    <td>Escape</td>
    <td>(Start/Menu)</td>
  </tr>
  <tr>
    <td>Debug</td>
    <td>`</td>
    <td>---</td>
  </tr>
</table>

## Adding custom button actions

1. Open `Assets/Controls.inputactions`
<img width="121" alt="image" src="https://github.com/user-attachments/assets/66d578db-50d1-483d-9cd9-8f7d3c60bcf4">

2. If you want your new action to be a part of the game itself, click on "Player" at the left below "Action Maps." Otherwise, click on "UI."
<img width="271" alt="image" src="https://github.com/user-attachments/assets/39ee5ff1-fb87-4201-a787-39289ad4e00c">

3. Add a new action by clicking on the `+` symbol at the far right of "Actions"
<img width="494" alt="image" src="https://github.com/user-attachments/assets/43b3ceb8-0dca-4464-a0c8-f740b98adc7c">

4. Name your new action accordingly. This is important as this is how it will be called on the control settings.
<img width="150" alt="image" src="https://github.com/user-attachments/assets/8f02a959-c537-4114-90e4-9bf17b77e623">

5. Add a total of four bindings by clicking on the + symbol at the far right of your action and clicking "Add Binding."
<img width="325" alt="image" src="https://github.com/user-attachments/assets/f3da6846-8ba2-4287-9bd1-1fc4faa69683">

6. In the first two bindings, check "Keyboard" below "Use in control scheme" at the right. For the last two, check "Gamepad."
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/fafd46cb-e88e-4b92-985d-1a23a56ff13d">

7. Set the first two to the appropriate keyboard keys via the drowpdown "Path". Recommended keys are "R [Keyboard]" and "F [Keyboard]," but this can be entirely up to you.

8. Set the last two to the appropriate gamepad buttons. we are going to use "Left Trigger [Gamepad]," but this can be entirely up to you.
Note: If the second button binding is empty, please don't delete the secondary binding. Just leave it empty.
<img width="128" alt="image" src="https://github.com/user-attachments/assets/bc805c83-aef7-4534-acc9-950f39ef5355">

9. If your button binding is already taken on the list above (e.g. "Left Trigger [Gamepad]"), remove the button binding already used in the list. You can also replace it with another key.
<img width="458" alt="image" src="https://github.com/user-attachments/assets/a9ccc698-ce80-4e86-92f7-abf460ebbcdf">
<img width="136" alt="image" src="https://github.com/user-attachments/assets/8bae7a9e-5f94-4901-89e9-ba7cae6e05a9">

10. Make sure you had Auto-Save all along. If not, click on "Save Asset."
<img width="276" alt="image" src="https://github.com/user-attachments/assets/8935e6ad-d9d1-489d-960c-0abe38854c7e">


## Programming the actions

The button bindings are mostly automatically programmed in the game's settings and in `Controls.cs`. We do not need to modify anything else to make the game recognize these bindings. We still need to figure out what they'll do. We'll assume we're going to have Mario/Luigi learn a new move.

1. Open [`Assets/Scripts/Entity/Player/PlayerController.cs`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/blob/643abac9a059e3c58f84076e18f694fb938776ac/Assets/Scripts/Entity/Player/PlayerController.cs).

2. Find [`public void Awake()`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/blob/643abac9a059e3c58f84076e18f694fb938776ac/Assets/Scripts/Entity/Player/PlayerController.cs#L215) inside the script. Inside, you'll find something that looks like this:
   ```csharp
   if (photonView.IsMine) {
       InputSystem.controls.Player.Movement.performed += OnMovement;
       InputSystem.controls.Player.Movement.canceled += OnMovement;
       InputSystem.controls.Player.Jump.performed += OnJump;
       InputSystem.controls.Player.Sprint.started += OnSprint;
       InputSystem.controls.Player.Sprint.canceled += OnSprint;
       InputSystem.controls.Player.PowerupAction.performed += OnPowerupAction;
       InputSystem.controls.Player.ReserveItem.performed += OnReserveItem;
   }
   ```

3. Select a pre-existing action, then either copy and paste it on a new line inside the condition or select the line and duplicate it by pressing <kbd>CTRL</kbd>+<kbd>D</kbd>:
   ```csharp
   InputSystem.controls.Player.PowerupAction.performed += OnPowerupAction;
   ```

4. Now, rename the action on the duplicated line to your new action. There will be an error saying that it can't find a method with the new name, ignore that for now:
   ```csharp
   InputSystem.controls.Player.PowerupAction2.performed += OnPowerupAction2;
   ```

5. Repeat from Step 3, except in [`public void OnDestroy()`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/blob/643abac9a059e3c58f84076e18f694fb938776ac/Assets/Scripts/Entity/Player/PlayerController.cs#L274):
   ```csharp
   InputSystem.controls.Player.PowerupAction2.performed -= OnPowerupAction2;
   ```

6. Go to [the "CONTROLLER FUNCTIONS" region](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/blob/643abac9a059e3c58f84076e18f694fb938776ac/Assets/Scripts/Entity/Player/PlayerController.cs#L274) and add a new public method with the same name that you created in steps 4 and 5 (referenced in both `Awake` and `OnDestroy`). You can modify this to your liking (that is, if you're comfortable with coding), though it's recommended to have the action early return with the conditions: `if (!photonView.IsMine || dead || GameManager.Instance.paused) return;`. In this case, since we're doing an alternate version of [`OnPowerupAction()`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/blob/643abac9a059e3c58f84076e18f694fb938776ac/Assets/Scripts/Entity/Player/PlayerController.cs#L753), you may duplicate it while renaming all references to the previous action to your current action:
   ```csharp
   // Renamed from "OnPowerupAction" to "OnPowerupAction2"
   public void OnPowerupAction2(InputAction.CallbackContext context) {
       if (!photonView.IsMine || dead || GameManager.Instance.paused)
           return;

       powerupButtonHeld = context.ReadValue<float>() >= 0.5f;
       if (!powerupButtonHeld)
           return;

       ActivatePowerupAction2();
   }
   ```

7. The text on the second-to-last line above is an action that calls another method. You may add another method and specify what it will do, but since we're doing an alternate version of [`ActivatePowerupAction()`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/blob/643abac9a059e3c58f84076e18f694fb938776ac/Assets/Scripts/Entity/Player/PlayerController.cs#L764), we'll duplicate the method, again renaming it to your current action:
   ```csharp
   private void ActivatePowerupAction() {
       if (knockback || pipeEntering || GameManager.Instance.gameover || dead || Frozen || holding)
           return;

       switch (state) {
       case Enums.PowerupState.(Powerup): {
           // Add your code here.
       }
       }
   }
   ```

8. Congrats! Feel free to test the button bindings in-game and check if you can rebind them. Isn't this satisfying?
<img width="843" alt="image" src="https://github.com/user-attachments/assets/5aba24b9-f709-4727-af00-1b464341b0b2">

Thanks for reading!