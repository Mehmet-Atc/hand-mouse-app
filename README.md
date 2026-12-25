# Hand Mouse

Control the Windows mouse with your hand and an ordinary webcam. Move your hand to move the cursor, pinch to click, and draw on the screen in the air. It is built to keep working when you step back from the laptop, for example when it is connected to a TV.

Developed by **[Mehmet Atıcı](https://github.com/Mehmet-Atc)**.

![The gesture guide page in Hand Mouse](images/guide.png)

## What it does

- **Mouse:** move, left click, double click, right click, drag, scroll and switch windows.
- **Video and sound:** play or pause, seek, volume up and down.
- **Air pen:** draw over anything on the screen, change colour, undo, erase.
- **Pen commands:** draw your own symbol in the air, wait 2 seconds, and it opens a website or program, presses keys or locks the screen.
- **Custom gestures:** teach your own hand pose and link it to a keyboard shortcut, a program, a website or the lock screen.
- **English and Turkish:** follows the Windows language. You can change it in Settings.
- **Private:** camera pictures are processed on your computer. They are never saved or sent anywhere.

## Download

1. Download **HandMouse-windows.zip** from the [latest release](https://github.com/Mehmet-Atc/hand-mouse-app/releases/latest).
2. Right-click the file, choose **Extract All** and open the extracted **Hand Mouse** folder.
3. Double-click **HandMouse.exe**. Keep the `_internal` folder next to it.

You need 64-bit Windows 10 or 11 and a webcam. There is nothing else to install.

**Windows may warn you or block the program.** Hand Mouse does not have a paid code-signing certificate yet, so Windows cannot verify the publisher. SmartScreen may show a warning first. On computers where **Smart App Control** is on, Windows blocks unsigned programs completely and Hand Mouse will not open.

## First try

1. Sit about 1 metre from the camera.
2. Hold your open palm still for about half a second. The program wakes up.
3. Move your hand to move the cursor. Touch your thumb to your index finger and let go to click.
4. Move back gradually. The live view shows your approximate distance.

Press **Ctrl+Alt+M** to pause. This also turns the camera off. Closing the window only hides it; to quit, right-click the hand icon next to the clock.

## Gestures

| Gesture | Action |
|---|---|
| Open palm, half a second | Wake up |
| Move your hand | Move the cursor |
| Pinch thumb and index finger, let go | Left click (twice for double click) |
| Pinch and move | Drag |
| Thumb, index and middle fingers open, other two closed | Right click |
| Index and middle fingers up, move up or down | Scroll |
| Index and middle fingers up, slide right or left | Switch windows (Alt+Tab); lower your fingers to pick one |
| Index, middle and ring fingers up, move left or right | Seek (arrow keys) |
| Index and little fingers up, half a second | Play or pause |
| Thumb up / thumb down | Volume up / down |
| Short fist | Hold the cursor while you reposition your hand |
| Fist for 1.5 seconds | Sleep |
| Phone sign, about 1 second | Air pen on or off |

With the pen on, pinch to draw, thumb up to change colour, thumb down to undo, and hold a fist to erase everything.

## Pen commands

1. Open **Settings** and go to **Pen commands** at the bottom.
2. Enter a name and what it should do, for example `Instagram` and `https://www.instagram.com`, then press **Add and draw symbol**.
3. The pen turns on. Draw your symbol, wait 2 seconds, then draw it once more.

To use it, turn the pen on, draw the symbol and wait 2 seconds. Size and position do not matter. Simple, distinctive symbols work best. Your symbols stay on your computer.

## How well it works

These figures come from synthetic tests that use real hand photos scaled to each distance. They are not measurements with a live camera.

| Approximate distance | Hand found, normal light | Hand found, dim light |
|---|---|---|
| 1 m | 12 of 12 | 11 of 12 |
| 2 m | 12 of 12 | 9 of 12 |
| 3 m | 10 of 12 | 8 of 12 |
| 4 m | 11 of 12 | 7 of 12 |
| 5 m | 10 of 12 | 7 of 12 |

For people who were not in the training data, the pose model was right 93.6% of the time on the smallest hands and 97.8% on the largest.

Known limits:

- Dim light is the weak point. Tracking becomes less steady, and it does not work in the dark. A small lamp helps a lot.
- Windows does not let it control programs that run as administrator.
- Use over a TV connection and with several screens has not been tested yet.

## Troubleshooting

| Problem | Try this |
|---|---|
| It does not see your hand from far away | Turn on a light, face the camera, enable 1080p in Settings |
| The cursor is too slow or too fast | Settings, Cursor speed |
| It wakes up by itself | Settings, raise Wake hold time |
| The cursor moves the wrong way | Settings, change the mirror option |
| The camera cannot be opened | Close other programs that use it and check Windows camera permissions |

## License and credit

Copyright 2026 Mehmet Atıcı. All rights reserved.

Hand Mouse is free to use, and you may share complete, unmodified copies free of charge. Wherever you publish, offer or present it, you must name **Mehmet Atıcı** as the developer and keep the license. Copies must also link to this page. Modified versions may not be published without permission. The full terms are in [LICENSE](LICENSE).

The program includes components made by others under their own licenses. They are listed in [THIRD_PARTY.txt](THIRD_PARTY.txt).
