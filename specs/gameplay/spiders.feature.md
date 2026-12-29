# Spiders

Now and then a spider lets go of the roof above the gun and drops straight down on it. A spider is 9 pixels wide and 8 tall, and worth 3,000 points to a player quick enough to shoot it on the way down.

![A spider dropping towards the gun](/.images/spider-dropping-03b383ab.png)

## S1: A spider lets go of the roof above the gun @v1 [proposed]

- **Given** a game in play with no spider, and the gun at column <gun>
- **When** the spider's wait is over
- **Then** a spider appears hanging from the rock, between columns <leftmost> and <rightmost>

On level one the wait is 22 to 36 seconds. The spider appears within 26 pixels either side of the gun, but never left of column 14 or right of column 280.

| gun | leftmost | rightmost |
| --- | -------- | --------- |
| 20  | 14       | 45        |
| 157 | 130      | 182       |
| 300 | 273      | 280       |

[test: let go of the roof above the gun when their wait is over : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L167 ]
[test: level %i bats wait %f to %f s between bombs and spiders %f to %f s : https://github.com/SpecDriven/bit-bat/blob/main/test/Level.test.ts#L38 ]

## S2: A spider drops straight down @v1 [proposed]

- **Given** a spider in the air on level <level>
- **When** a second passes
- **Then** it is <pixels> pixels lower, in the same column

| level | pixels |
| ----- | ------ |
| 1     | 58     |
| 4     | 85     |

[test: drop straight down, faster on later levels : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L184 ]
[test: level %i has %i bats, bombs at %i px/s homing at %i up to %i px/s, %i in the air, spiders at %i px/s : https://github.com/SpecDriven/bit-bat/blob/main/test/Level.test.ts#L18 ]

## S3: A spider that is shot scores 3,000 @v1 [proposed]

- **Given** a spider dropping above the gun
- **When** the player's shot reaches it
- **Then** the spider and the shot are gone and 3,000 points are scored
- **And** the big-hit cue is played

[test: pays 3,000 for a spider and 5,000 for a blob : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L104 ]
[test: a spider or a blob that is shot plays the big-hit cue, a bat its own : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L432 ]

## S4: A spider that lands on the gun destroys it @v1 [proposed]

- **Given** a spider dropping above the gun
- **When** it reaches the gun
- **Then** the gun is destroyed and the spider is gone
- **And** nothing is scored

[test: cost a gun when they land on it : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L195 ]

## S5: A spider that misses is gone at the floor @v1 [proposed]

- **Given** a spider dropping away from the gun
- **When** it reaches the floor
- **Then** it is gone, with no gun lost and no sound
- **And** the next spider waits its 22 to 36 seconds

[test: are gone at the floor when they miss, and the next waits its turn : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L210 ]

## S6: Only one spider drops at a time @v1 [proposed]

[negative]

- **Given** a spider in the air
- **When** time passes
- **Then** no second spider appears, and the wait for the next one does not start until this one is gone

[test: come one at a time : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L221 ]
