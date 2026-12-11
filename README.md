# Retro Controller Tester

A browser-based tester for retro controllers connected through USB adapters (built and tested around raphnet adapters). It shows the controller's real layout and ignores the extra "phantom" axes, such as the Z axis, that adapters report and generic testers display.

**Systems:** PS2 DualShock 2 · PS1 Digital · N64 · GameCube · SNES/SFC · NES · Genesis 6-button

## Use it

Open `index.html` in Chrome or Edge, or turn on GitHub Pages for this repo and open the page link. Plug in the adapter and press any button so the browser detects the controller.

### Quick test (no setup)
- Every button appears as a numbered circle. It lights up while you hold it and turns green once it has worked. A counter shows how many have responded out of what the system should have.
- A button that stays lit for more than 4 seconds without being touched is flagged red as possibly stuck.
- The D-pad appears as a cross that lights up in the direction you press.
- Sticks are detected automatically and show live position, rest drift and range in each direction.
- Axes that never move are hidden and listed as ignored.
- If a stick doesn't draw a full circle, click **Set up this stick** and push it fully right, then fully down.

### Layout view
Shows the drawn controller for the selected system. Click **Learn mapping** once and press each highlighted control. After that, every button lights up in its correct place on the picture. The mapping is saved in your browser for each system and adapter.

### Other
- **Rumble test** works in browsers that support controller vibration, such as Chrome and Edge.
- **Raw adapter data** shows exactly what the adapter sends.

## Tips
- **PS2:** press **ANALOG** so the red LED is on. In digital mode the sticks are off.
- **N64:** leave the stick centered when you plug it in, because it sets its center at power-up.
- **Genesis:** if X, Y, Z or MODE don't respond, the pad may be in 3-button mode. Replug it without holding MODE.

Single file, with no build step and no dependencies.
