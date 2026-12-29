# Scoring and extra guns

Points come only from shooting things. A bat is worth more the lower it is flying, which is where it is most dangerous; spiders and blobs have fixed prices. Every 50,000 points earn another gun.

## S1: A bat scores ten points for each row down the screen @v1 [proposed]

- **Given** a bat at row <row>
- **When** the player shoots it
- **Then** <points> points are scored

| row | points |
| --- | ------ |
| 40  | 400    |
| 100 | 1000   |
| 150 | 1500   |

[test: scores ten points per row for a bat, so low bats are worth more : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L53 ]

## S2: A spider scores 3,000 and a blob 5,000 @v1 [proposed]

- **Given** a <target> in the path of a shot
- **When** the shot reaches it
- **Then** <points> points are scored, wherever on the screen it was

| target | points |
| ------ | ------ |
| spider | 3000   |
| blob   | 5000   |

[test: pays 3,000 for a spider and 5,000 for a blob : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L104 ]

## S3: The score is always a multiple of ten @v1 [proposed]

- **Given** a game of any length
- **Then** its score ends in 0

[test: stays within its limits over ten minutes of frantic play : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L228 ]

## S4: Every 50,000 points earn an extra gun @v1 [proposed]

- **Given** a score of 49,500 and GUNS 4
- **When** the player shoots a bat at row 100
- **Then** the score is 50,500 and the status line shows GUNS 5
- **And** the extra-gun cue is played
- **And** the next extra gun comes at 100,000

[test: awards an extra gun every 50,000 points : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L89 ]
