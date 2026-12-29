# Losing a gun

A bomb, a spider or a blob that touches the gun destroys it. GUNS on the status line counts the guns in the rack, not the one on the floor: a game starts with GUNS 4, so with five guns in all. The brief safety of a new gun is an addition of this remake.

![The gun destroyed by a bomb](/.images/gun-lost-ed6aa2bf.png)

## S1: A game starts with GUNS 4 @v1 [proposed]

- **Given** a new game
- **Then** the status line shows GUNS 4

[test: starts at four : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L325 ]
[test: draws the cave in, then hands over the gun : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L32 ]

## S2: A hit destroys the gun @v1 [proposed]

- **Given** a game in play, with a shot in the air
- **When** a bomb, a spider or a blob touches the body of the gun
- **Then** the gun bursts into debris and is no longer drawn
- **And** the shot in the air is gone
- **And** the gun-lost cue is played

[test: takes one from the rack and gives a moment's grace : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L126 ]
[test: the shot in the air goes with it : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L348 ]
[test: is not drawn while it is destroyed or after the game is over : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L130 ]

## S3: The cave carries on for 1.8 seconds without the gun @v1 [proposed]

- **Given** a gun that has just been destroyed
- **When** the player holds a movement key and the space bar
- **Then** nothing moves on the floor and no shot is fired
- **And** the bats fly on but drop no bombs, and no spider lets go of the roof
- **And** bombs already falling keep falling, without steering, and hit nothing

[test: the bats fly on but drop nothing, no spider lets go, and the controls do nothing : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L361 ]
[test: bombs already falling stop homing and cannot hit anything : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L379 ]

## S4: A new gun takes the place of the lost one @v1 [proposed]

- **Given** a gun destroyed with GUNS 4 showing
- **When** 1.8 seconds have passed
- **Then** the status line shows GUNS 3
- **And** a new gun stands where the old one stood
- **And** every bomb in the air is gone

[test: takes one from the rack and gives a moment's grace : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L126 ]

## S5: One hit costs one gun @v1 [proposed]

- **Given** a bomb and a spider that reach the gun on the same tick
- **When** the gun is destroyed
- **Then** GUNS goes down by one, not two

[test: is counted down once per gun lost, whatever hit it : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L306 ]

## S6: A new gun cannot be hit for a second and a half @v1 [proposed]

[negative]

- **Given** a new gun that took its place less than 1.5 seconds ago
- **When** a bomb reaches it
- **Then** the gun is not destroyed

[test: is not possible during the grace period : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L167 ]
[test: takes one from the rack and gives a moment's grace : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L126 ]

## S7: A new gun blinks while it is safe @v1 [proposed]

- **Given** a new gun that cannot yet be hit
- **Then** it is drawn for a tenth of a second and left out for a tenth of a second, in turn
- **And** it is drawn steadily once it can be hit again

[test: blinks while it cannot be hit : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L119 ]

## S8: Losing the gun with none in the rack ends the game @v1 [proposed]

- **Given** a game showing GUNS 0
- **When** the gun is destroyed
- **Then** no new gun takes its place and the game is over

[test: ends the game when it is lost at GUNS 0, and records a new high score : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L140 ]
