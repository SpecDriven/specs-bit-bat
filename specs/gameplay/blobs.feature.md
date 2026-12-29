# Blobs

From the second level on, blobs drift across the cave from left to right, sinking as they go. A blob is 9 pixels wide and 8 tall. It is the richest target in the cave, 5,000 points, and the slowest danger: left alone it comes round again and again, a little lower each time, until it slides along the floor into the gun. Only one blob is in the cave at a time.

![A blob drifting across the cyan cave of level two](/.images/level-2-cyan-cave-blob-f94f2e0f.png)

## S1: No blobs on level one @v1 [proposed]

[negative]

- **Given** a game on level one
- **When** time passes
- **Then** no blob appears

[test: stay away on level one : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L231 ]
[test: makes blobs faster and heavier level by level : https://github.com/SpecDriven/bit-bat/blob/main/test/Level.test.ts#L50 ]

## S2: From level two a blob drifts in from the left @v1 [proposed]

- **Given** a game on level two or later with no blob, and the blob's wait is over
- **When** the next tick runs
- **Then** a blob comes in from beyond the left edge of the screen, at row 14, just under the top of the cave

[test: drift in from the left under the roof from level two : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L238 ]

## S3: The first blob of a level arrives within two seconds @v1 [proposed]

- **Given** a game on level one whose 70 seconds are nearly up
- **When** level two begins
- **Then** a blob drifts in no more than two seconds later

[test: arrive within two seconds of a new level : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L245 ]

## S4: A blob drifts right and sinks @v1 [proposed]

- **Given** a blob in the air on level two
- **When** a second passes
- **Then** it is 29 pixels further right and 3.7 pixels lower

On each later level a blob is 3 pixels a second faster and sinks 0.7 pixels a second faster, up to 50 across and 8 down from level nine.

[test: drift right and sink a little as they go : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L255 ]
[test: makes blobs faster and heavier level by level : https://github.com/SpecDriven/bit-bat/blob/main/test/Level.test.ts#L50 ]

## S5: A blob that leaves on the right comes round again @v1 [proposed]

- **Given** a blob in the air at the right edge of the screen
- **When** it drifts off the edge
- **Then** it comes in again from beyond the left edge, still sinking from the height it had

[test: come round again from the left until they reach the floor : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L265 ]

## S6: A blob that reaches the floor slides off and is gone @v1 [proposed]

- **Given** a blob that has sunk to the floor, to the right of the gun
- **When** it slides off the right edge of the screen
- **Then** it does not come round again
- **And** no gun is lost, nothing is scored and no sound is played
- **And** the next blob is 16 to 30 seconds away

![A blob sliding along the floor towards the gun](/.images/blob-on-the-floor-2f3e9c75.png)

[test: settle on the floor, slide off to the right and are gone : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L273 ]

## S7: A blob that is shot scores 5,000 @v1 [proposed]

- **Given** a blob drifting over the gun
- **When** the player's shot reaches it
- **Then** the blob and the shot are gone and 5,000 points are scored
- **And** the big-hit cue is played

[test: pays 3,000 for a spider and 5,000 for a blob : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L104 ]
[test: a spider or a blob that is shot plays the big-hit cue, a bat its own : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L432 ]

## S8: A blob that reaches the gun destroys it @v1 [proposed]

- **Given** a blob sliding along the floor to the left of the gun
- **When** it reaches the gun
- **Then** the gun is destroyed and the blob is gone

[test: cost a gun when they reach it : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L290 ]
