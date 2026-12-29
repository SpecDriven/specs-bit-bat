# Levels

The game has no end and no screens to clear. Instead it steps up every 70 seconds: the cave changes colour, one more bat joins, and everything that falls on the gun gets faster and more frequent. The cave itself stays the same for the whole game. The level is never shown as a number; the player sees it in the colours.

The speeds, waits and limits below were estimated from footage of the original, which only shows so much.

![Level five: the brown cave, with seven bats](/.images/level-5-brown-cave-df96e4ed.png)

## S1: The level steps up every 70 seconds of play @v1 [proposed]

- **Given** a game that has been on level one for 70 seconds
- **When** the next tick runs
- **Then** the game is on level two
- **And** the level-up cue is played

The 70 seconds run while the game is in play, including the time a destroyed gun is being replaced. They do not run while the cave is being drawn or the game is paused.

[test: step up every 70 seconds and bring one more bat : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L176 ]

## S2: Each level brings one more bat @v1 [proposed]

- **Given** level one with its three bats
- **When** level two begins
- **Then** a fourth bat flies in within a few seconds

[test: step up every 70 seconds and bring one more bat : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L176 ]

## S3: Each level is harder than the last @v1 [proposed]

- **Given** a game on level <level>
- **Then** it has <bats> bats
- **And** bombs fall at <bomb speed> pixels a second
- **And** bombs gain <homing> pixels a second of sideways speed towards the gun each second, up to <homing cap> pixels a second
- **And** at most <bombs> bombs are in the air
- **And** spiders drop at <spider speed> pixels a second

| level | bats | bomb speed | homing | homing cap | bombs | spider speed |
| ----- | ---- | ---------- | ------ | ---------- | ----- | ------------ |
| 1     | 3    | 52         | 0      | 0          | 3     | 58           |
| 2     | 4    | 59         | 16     | 9          | 5     | 67           |
| 3     | 5    | 66         | 32     | 18         | 7     | 76           |
| 4     | 6    | 73         | 48     | 27         | 9     | 85           |
| 5     | 7    | 80         | 64     | 36         | 11    | 94           |
| 6     | 8    | 87         | 80     | 45         | 13    | 103          |
| 7     | 8    | 94         | 96     | 54         | 14    | 112          |
| 8     | 8    | 101        | 110    | 60         | 14    | 120          |
| 9     | 8    | 108        | 110    | 60         | 14    | 120          |

[test: level %i has %i bats, bombs at %i px/s homing at %i up to %i px/s, %i in the air, spiders at %i px/s : https://github.com/SpecDriven/bit-bat/blob/main/test/Level.test.ts#L18 ]
[test: get harder, with more bats and faster bombs that home in : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L188 ]

## S4: The waits get shorter @v1 [proposed]

- **Given** a game on level <level>
- **Then** a bat waits <bomb wait> seconds between its bombs
- **And** <spider wait> seconds pass between one spider and the next

| level | bomb wait    | spider wait |
| ----- | ------------ | ----------- |
| 1     | 1.5 to 4.2   | 22 to 36    |
| 2     | 1.38 to 3.9  | 18.5 to 31  |
| 3     | 1.26 to 3.6  | 15 to 26    |
| 5     | 1.02 to 3.0  | 8 to 16     |
| 7     | 0.78 to 2.4  | 5 to 9      |
| 10    | 0.6 to 1.6   | 5 to 9      |

[test: level %i bats wait %f to %f s between bombs and spiders %f to %f s : https://github.com/SpecDriven/bit-bat/blob/main/test/Level.test.ts#L38 ]

## S5: Bats dive lower on later levels @v1 [proposed]

- **Given** a game on level <level>
- **Then** no bat flies below row <row>

| level | row |
| ----- | --- |
| 1     | 150 |
| 2     | 154 |
| 3     | 158 |
| 4     | 162 |
| 5     | 166 |
| 12    | 166 |

[test: lets bats dive lower on later levels, down to row 166 : https://github.com/SpecDriven/bit-bat/blob/main/test/Level.test.ts#L46 ]

## S6: Level ten is as hard as it gets @v1 [proposed]

- **Given** a game on level ten
- **When** it steps up to level eleven and beyond
- **Then** nothing gets faster, more frequent or more numerous; only the colours go on changing

[test: stops getting harder at level ten : https://github.com/SpecDriven/bit-bat/blob/main/test/Level.test.ts#L63 ]

## S7: The cave changes colour with the level @v1 [proposed]

- **Given** a game in colour on level <level>
- **Then** the cave is <cave>, the bats and bombs are <bats>, and the gun and the status lines are <gun>

| level | cave  | bats    | gun        |
| ----- | ----- | ------- | ---------- |
| 1     | green | red     | brown      |
| 2     | cyan  | magenta | light grey |
| 3     | green | red     | brown      |
| 4     | cyan  | magenta | light grey |
| 5     | brown | green   | green      |
| 6     | green | red     | brown      |

The five schemes repeat for as long as the game lasts: level six looks like level one, level seven like level two.

[test: cycles green, cyan, green, cyan, brown as in the footage : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L193 ]
[test: repeat every five levels : https://github.com/SpecDriven/bit-bat/blob/main/test/Level.test.ts#L70 ]
[test: draw the brown cave with green bats, gun and text : https://github.com/SpecDriven/bit-bat/blob/main/test/Level.test.ts#L77 ]
[test: takes its palette from the level, or grey for a game without colour : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L171 ]
