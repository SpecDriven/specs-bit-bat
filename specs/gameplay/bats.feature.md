# Bats

Bats are the cave's standing garrison: three on level one and one more on each level after it, up to eight. A bat is 11 pixels wide and 5 tall. It flutters: it steers towards a heading and picks a new one every half a second to two seconds, faster on later levels. Rock does not stop a bat, so it can fly in front of a stalactite where no shot can reach it. Bats drop bombs, which have a feature of their own.

## S1: Three bats fly in at the start, one after another @v1 [proposed]

- **Given** a new game on level one
- **When** the cave has been drawn and play begins
- **Then** bats fly in 0.3, 1.0 and 1.7 seconds later
- **And** each appears at the top of the cave, row 12, already heading down

[test: sends in three bats on level one : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L45 ]
[test: fly in one after another from the roof at the start of a game : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L32 ]

## S2: Bats stay inside the cave @v1 [proposed]

- **Given** a game in play on any level
- **Then** no bat is left of column 8 or right of column 301
- **And** no bat is above row 12 or below the dive limit of its level
- **And** there are never more bats, flying or about to fly in, than the level has

The dive limit is row 150 on level one and four rows lower on each level, down to row 166 from level five.

[test: stays within its limits over ten minutes of frantic play : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L228 ]
[test: lets bats dive lower on later levels, down to row 166 : https://github.com/SpecDriven/bit-bat/blob/main/test/Level.test.ts#L46 ]

## S3: A bat that is shot bursts @v1 [proposed]

- **Given** a bat in the path of a shot
- **When** the shot reaches it
- **Then** the bat and the shot are gone and the bat's points are scored
- **And** nine specks of debris in the bat's colour fly out, fall and fade within a second
- **And** the bat-hit cue is played

[test: scores ten points per row for a bat, so low bats are worth more : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L53 ]
[test: burst into debris that falls and fades : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L70 ]
[test: a spider or a blob that is shot plays the big-hit cue, a bat its own : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L432 ]

## S4: A bat that is shot is replaced @v1 [proposed]

- **Given** level one with its three bats
- **When** one of them is shot
- **Then** two bats are left for at least one second
- **And** a new bat flies in from the top of the cave no more than 2.6 seconds after the hit

[test: are replaced one to 2.6 seconds after being shot : https://github.com/SpecDriven/bit-bat/blob/main/test/Enemies.test.ts#L46 ]

## S5: Bats flap their wings @v1 [proposed]

- **Given** a bat in flight
- **Then** it is drawn with its wings up and with its wings down in turn
- **And** it changes seven times a second, three and a half wing beats

[test: flaps a bat's wings about three and a half times a second : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L160 ]
