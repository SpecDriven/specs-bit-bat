# The cave

Every game is played in a cave of its own. The cave fills the 320 by 200 screen between the two status lines: rock hangs down from row 10, and the floor is a line at row 190. Its shape follows the original's: a high vault in the middle, long thin stalactites towards the sides, a steep wall on the left and a long slanting wall on the right. Sixty-four specks of mineral glint in the dark.

Positions in these specifications are in pixels of that 320 by 200 screen: columns 0 to 319 from the left, rows 0 to 199 from the top.

![A cave being drawn in from the left](/.images/cave-being-drawn-5baac881.png)

## S1: Every game gets a new cave @v1 [proposed]

- **Given** a game that is over
- **When** the player starts a new game
- **Then** the new game's cave has a different roof from the last one

[test: the next game keeps the colour choice and gets a new cave : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L156 ]

## S2: A cave is always playable @v1 [proposed]

- **Given** any newly made cave
- **Then** the rock reaches from the roof to the floor at both edges of the screen
- **And** somewhere between columns 120 and 220 the roof is higher than row 30
- **And** no rock hangs as low as the top of the gun, row 181, anywhere the gun can stand
- **And** every glint is in open air, not in the rock

[test: seed %s makes a playable cave : https://github.com/SpecDriven/bit-bat/blob/main/test/Cave.test.ts#L9 ]

## S3: The cave is rock above, a floor line below and glints between @v1 [proposed]

- **Given** a game on level one in a cave whose roof is at row 60
- **When** the screen is drawn
- **Then** every pixel from row 10 down to row 59 is the cave's colour
- **And** row 60 and below is black, but for a one-pixel floor line in the cave's colour at row 190
- **And** each glint is one pixel in one of the palette's three colours

[test: draws the rock, the floor line and the glints in the cave's colours : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L184 ]

## S4: The cave is drawn in from the left when a game starts @v1 [proposed]

- **Given** the start prompt
- **When** the player presses the space bar
- **Then** the cave appears from the left, four columns wider on every tick, with the gun already standing in the middle of the floor
- **And** after 80 ticks, one and a third seconds, the whole cave is shown
- **And** the start cue is played and play begins

[test: draws the cave in, then hands over the gun : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L32 ]
[test: draws the cave in from the left while it is revealed : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L184 ]
[test: shows the cave four more columns each tick while it is drawn in : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L196 ]

## S5: Nothing happens while the cave is being drawn @v1 [proposed]

[negative]

- **Given** a cave that is still being drawn
- **When** the player holds a movement key and the space bar
- **Then** the gun does not move and no shot is fired
- **And** no bat has flown in and no sound is played

[test: cannot move or fire while the cave is being drawn : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L335 ]
