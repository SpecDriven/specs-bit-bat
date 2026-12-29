# Game speed

The game advances in fixed ticks, sixty to the second, however often the display is redrawn. A frame shows the game as it stands after the ticks that were due. Because a tick depends on nothing but the game before it, the controls and the random numbers drawn, a game can be replayed exactly.

## S1: The game runs at the same speed on any display @v1 [proposed]

- **Given** a display that refreshes <rate> times a second
- **When** the title screen is left alone
- **Then** it gives way to the instructions after five seconds, as on any other display

| rate |
| ---- |
| 30   |
| 60   |
| 75   |
| 144  |
| 240  |

[test: runs at the same speed on a %i Hz display : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L287 ]
[test: polls input, ticks, plays cues and presents a frame per refresh : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L269 ]

## S2: After a stall the game catches up by a tenth of a second at most @v1 [proposed]

- **Given** the title screen, half a second after the page opened
- **When** the next frame comes a whole minute late, as when the tab was in the background
- **Then** the game has moved on by a tenth of a second, not by a minute
- **And** the title screen is still shown

[test: catches up by at most a tenth of a second after a stall : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L296 ]

## S3: The same random numbers give the same game @v1 [proposed]

- **Given** two games started from the same random seed and given the same controls tick for tick
- **When** each has been played for 40 seconds
- **Then** the two are alike in every detail: the cave, the score, every bat and bomb
- **But** a game started from another seed has a different cave

[test: is reproducible from a seed : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L213 ]
[test: is the same cave for the same seed : https://github.com/SpecDriven/bit-bat/blob/main/test/Cave.test.ts#L26 ]
