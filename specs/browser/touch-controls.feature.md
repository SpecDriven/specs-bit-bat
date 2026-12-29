# Touch controls

On a phone or tablet there is no keyboard, so five buttons appear under the screen. FIRE is also the "yes" of the screens around the game: it leaves the title, answers the colour prompt, starts the game and starts a new one after game over. There is no button for N or M, so a game played by touch is always in colour and cannot be muted.

![The page on a phone, with the touch buttons](/.images/touch-controls-ac5cabbe.jpg)

## S1: A touch screen gets buttons instead of key hints @v1 [proposed]

- **Given** a device whose main pointer is a finger
- **When** the page is opened
- **Then** five buttons are shown under the screen: ◀, ▶, FIRE, P and X
- **And** the line of key hints is not shown
- **But** on a device with a mouse or trackpad the buttons are not shown and the key hints are

[test: shows the touch buttons instead of the key hints on a touch screen only : https://github.com/SpecDriven/bit-bat/blob/main/test/Page.test.ts#L34 ]
[test: has the five touch buttons, each naming the keys it presses : https://github.com/SpecDriven/bit-bat/blob/main/test/Page.test.ts#L23 ]

## S2: Each button presses its keys for as long as it is touched @v1 [proposed]

- **Given** the touch buttons
- **When** the player touches <button>
- **Then** the game takes it as <meaning>, and as a key press
- **And** the browser does not also scroll, zoom or select on that touch
- **And** when the finger lifts from the button, the gun stops moving or firing

| button | meaning                                              |
| ------ | ---------------------------------------------------- |
| ◀      | move left, for as long as it is touched              |
| ▶      | move right, for as long as it is touched             |
| FIRE   | fire for as long as it is touched, Y, and Return     |
| P      | pause or resume                                      |
| X      | exit to the title screen                             |

[test: the %s button presses its keys for as long as it is touched : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L213 ]

## S3: Lifting the finger anywhere lets go of every button @v1 [proposed]

- **Given** the player is touching ▶ and FIRE
- **When** a finger lifts away from the buttons, or the device cancels the touch
- **Then** both buttons are let go: the gun stops moving and firing

[test: are all let go when the finger lifts or the touch is cancelled away from them : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L234 ]

## S4: A touch outside the buttons does nothing @v1 [proposed]

[negative]

- **Given** the page on a touch screen
- **When** the player touches the game's screen or the page around the buttons
- **Then** the game takes no notice, not even as a key press
- **And** the page behaves as any page does

[test: ignore a touch anywhere else on the page : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L249 ]
