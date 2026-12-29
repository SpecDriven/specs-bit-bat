# Keyboard

The original was played with Ins and Del under the left hand. Few keyboards still have an Insert key there, so the arrow keys and A and D move the gun too. Keys are told apart by where they are on the keyboard, not by the letter they type, so the layout in use does not matter.

## S1: Each key has its meaning @v1 [proposed]

- **Given** the page has the keyboard's attention
- **When** the player presses <key>
- **Then** the game takes it as <meaning>
- **And** when the key is let go, the gun stops moving or firing

| key                                  | meaning                               |
| ------------------------------------ | ------------------------------------- |
| Ins, ←, A or 0 on the number pad     | move left, for as long as it is held  |
| Del, →, D or . on the number pad     | move right, for as long as it is held |
| the space bar                        | fire, for as long as it is held       |
| P                                    | pause or resume                       |
| X                                    | exit to the title screen              |
| Return, or Enter on the number pad   | start a new game after game over      |
| Y                                    | yes to colour                         |
| N                                    | no to colour                          |
| M                                    | mute or unmute                        |

[test: reads %s as %s : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L89 ]

## S2: Any key at all is a key press @v1 [proposed]

- **Given** the title screen, which waits for any key
- **When** the player presses a key the game has no other use for, such as Q or F5
- **Then** it counts as a key press, and as nothing else

[test: counts any other key as a key press and nothing more : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L105 ]

## S3: A key held down is one press @v1 [proposed]

- **Given** the player presses the space bar and keeps it down, so that the keyboard repeats it
- **Then** the game sees one press of the space bar, and the bar held for as long as it is down
- **And** pressing it again after letting go is a new press

[test: reports a key held down as one press, however long it repeats : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L115 ]

## S4: Two keys for one direction work as one @v1 [proposed]

- **Given** the player holds ← and Ins together
- **When** the player lets go of ←
- **Then** the gun is still asked to move left
- **And** holding a left key and a right key together asks for both directions at once

[test: moves both ways at once when two movement keys are down : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L147 ]

## S5: Keys pressed with Cmd, Ctrl or Alt are left to the browser @v1 [proposed]

[negative]

- **Given** the page has the keyboard's attention
- **When** the player presses Cmd+X, Ctrl+P or Alt+←
- **Then** the game takes no notice
- **And** the browser does with the key what it always does

[test: leaves keys pressed with Cmd, Ctrl or Alt to the browser : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L163 ]

## S6: The game's keys do not scroll the page @v1 [proposed]

- **Given** the page has the keyboard's attention
- **When** the player presses the space bar, Return or any arrow key, up and down included
- **Then** the page does not scroll or act on the key
- **And** keys the game does not use, such as Tab and F5, still do what the browser does with them

[test: keeps the game's keys and the arrow keys from scrolling the page : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L175 ]

## S7: Held keys are let go when the window loses focus @v1 [proposed]

- **Given** the player is holding → and the space bar
- **When** the browser window loses focus
- **Then** the gun stops moving and firing, although no key was seen to come up

[test: lets go of every held key when the window loses focus : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L183 ]

## S8: A quick tap is never lost @v1 [proposed]

- **Given** the game looks at the keyboard once for every frame the display shows
- **When** the player presses and lets go of Y and then the space bar between two frames
- **Then** both presses are seen at the next frame
- **And** on a display faster than the game's 60 ticks a second, a press waits for the next tick instead of being dropped

[test: gathers everything pressed between two polls : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L134 ]
[test: does not drop key presses on displays faster than the tick rate : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L278 ]
