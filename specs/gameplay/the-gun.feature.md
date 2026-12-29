# The gun

The player's gun is 7 pixels wide and 9 tall: a block with a barrel on top. It slides along the floor of the cave and fires straight up. For what happens when it is hit, see "Losing a gun".

## S1: The gun starts in the middle of the floor @v1 [proposed]

- **Given** a new game
- **Then** the gun stands at column 157, the middle of the floor
- **And** no shot is in the air

[test: starts in the middle of the floor with nothing in the air : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L263 ]

## S2: The gun slides left and right at 92 pixels a second @v1 [proposed]

- **Given** a game in play
- **When** the player holds a key for moving <direction> for <seconds> seconds
- **Then** the gun is <pixels> pixels further <direction>

| direction | seconds | pixels |
| --------- | ------- | ------ |
| right     | 1       | 92     |
| left      | 0.5     | 46     |

[test: moves at 92 pixels a second : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L272 ]

## S3: The gun stops at the walls @v1 [proposed]

- **Given** a game in play
- **When** the player holds a key for moving <direction> for ten seconds
- **Then** the gun stands at column <column> and goes no further

| direction | column |
| --------- | ------ |
| left      | 8      |
| right     | 304    |

[test: keeps the gun on the floor between the walls : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L204 ]
[test: stays within its limits over ten minutes of frantic play : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L228 ]

## S4: Left and right held together cancel out @v1 [proposed]

[negative]

- **Given** a game in play
- **When** the player holds a key for moving left and a key for moving right together
- **Then** the gun stands still

[test: stands still when left and right are held together : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L281 ]

## S5: The space bar fires a shot straight up @v1 [proposed]

- **Given** a game in play with no shot in the air
- **When** the player presses the space bar
- **Then** a shot 4 pixels long leaves the gun's barrel, in the column of the gun's middle
- **And** it climbs straight up at 250 pixels a second
- **And** the shoot cue is played

[test: fires from the muzzle, straight up at 250 pixels a second : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L288 ]

## S6: Only one shot is in the air at a time @v1 [proposed]

[negative]

- **Given** a shot in the air
- **When** the player presses or holds the space bar
- **Then** no second shot is fired

[test: allows one shot in the air at a time : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L69 ]

## S7: Holding the space bar keeps firing @v1 [proposed]

- **Given** a game in play
- **When** the player holds the space bar
- **Then** a new shot leaves on the tick after the last one is gone, for as long as the bar is held

[test: keeps firing while the space bar is held, one shot after another : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L300 ]

## S8: Rock stops a shot @v1 [proposed]

- **Given** a bat above a stalactite and the gun under that stalactite
- **When** the player fires
- **Then** the shot is gone when it reaches the rock
- **And** the bat is not hit and nothing is scored

[test: is stopped by rock, so stalactites shelter the bats : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L75 ]

## S9: A shot that hits nothing is gone at the roof @v1 [proposed]

- **Given** a game in play with nothing above the gun
- **When** the player fires
- **Then** the shot climbs until it reaches the rock of the roof and is gone
- **And** nothing is scored

[test: loses a shot that misses at the cave roof : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L319 ]
