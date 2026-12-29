# Bombs

Bats drop bombs on the gun. A bomb is 2 pixels wide and 3 tall. On level one it falls straight down; from level two it steers towards the gun as it falls. The numbers for each level are in "Levels".

## S1: A bat drops a bomb when its wait is over @v1 [proposed]

- **Given** level one, and a bat in open air whose wait is over
- **When** the next tick runs
- **Then** a bomb appears under the middle of the bat, falling straight down at 52 pixels a second
- **And** the bat waits between 1.5 and 4.2 seconds before its next bomb

[test: are dropped straight down from under a bat whose wait is over : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L87 ]

## S2: No more bombs are in the air than the level allows @v1 [proposed]

[negative]

- **Given** level one, with three bombs in the air
- **When** a bat's wait is over
- **Then** it drops nothing
- **And** it tries again 0.2 to 0.6 seconds later

[test: are held back while the level's limit is already in the air : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L108 ]
[test: stays within its limits over ten minutes of frantic play : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L228 ]

## S3: A bat over rock holds its bomb @v1 [proposed]

[negative]

- **Given** a bat flying in front of a stalactite, with rock under its middle
- **When** its wait is over
- **Then** it drops nothing
- **And** it tries again within 0.6 seconds

[test: are not dropped by a bat that is over rock : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L120 ]

## S4: Bombs fall straight down on level one @v1 [proposed]

- **Given** level one, a bomb to the left of the gun and a bomb to the right of it
- **When** a second passes
- **Then** each bomb is still in the column it was dropped in

[test: fall straight on level one and steer towards the gun from level two : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L132 ]

## S5: From level two bombs steer towards the gun @v1 [proposed]

- **Given** level two, a bomb to the left of the gun and a bomb to the right of it
- **When** they fall
- **Then** each is pulled sideways towards the gun's middle: its sideways speed grows by 16 pixels a second in every second
- **And** its sideways speed never passes 9 pixels a second
- **And** it falls no faster for that

[test: fall straight on level one and steer towards the gun from level two : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L132 ]
[test: get harder, with more bats and faster bombs that home in : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L188 ]

## S6: A bomb that hits the gun destroys it @v1 [proposed]

- **Given** a bomb just above the gun
- **When** it reaches the gun
- **Then** the gun is destroyed and the bomb is gone

[test: takes one from the rack and gives a moment's grace : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L126 ]

## S7: A bomb that misses is gone at the floor @v1 [proposed]

- **Given** a bomb falling away from the gun
- **When** it reaches the floor
- **Then** it is gone
- **And** no gun is lost and no sound is played

[test: vanish at the floor when they miss : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L155 ]
