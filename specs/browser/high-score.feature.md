# High score

One high score is kept, in the browser the game is played in, so it is there on the next visit. It is shown as HIGH on the status line and, once there is one, on the title screen.

## S1: The high score is kept between visits @v1 [proposed]

- **Given** a visit in which a game ended with a new high score of 51000
- **When** the player opens the page again in the same browser
- **Then** the title screen shows "HIGH SCORE 51000" from its first frame

The score is kept in the browser's local storage under the name `bit-bat/high-score`.

[test: is written under bit-bat/high-score and read back on the next visit : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L288 ]
[test: is read from the browser's storage : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L279 ]
[test: shows the stored high score from the first frame : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L324 ]

## S2: A first visit has no high score @v1 [proposed]

- **Given** a browser the game has never been played in
- **When** the page is opened
- **Then** the high score is 0
- **And** the title screen shows no high score line

[test: is zero on a first visit : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L298 ]
[test: names the game and its author, and asks for a key : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L21 ]

## S3: The high score is stored when a game ends with a new one @v1 [proposed]

- **Given** a visit with no high score yet
- **When** the player plays a game to its end and has scored something
- **Then** that score is stored once, as the game ends
- **And** nothing was stored while the game was being played

[test: stores a new high score when a game ends, and only then : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L331 ]

## S4: A stored value that is not a score counts as none @v1 [proposed]

[negative]

- **Given** the browser's storage holds "<stored>" where the high score should be
- **When** the page is opened
- **Then** the high score is 0

| stored   |
| -------- |
| abc      |
| -500     |
| 1200.5   |
|          |
| NaN      |
| Infinity |
| 1e400    |

[test: reads a stored %s as no high score : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L310 ]

## S5: Without working storage the high score lasts for the visit @v1 [proposed]

[negative]

- **Given** a browser that has no storage, or refuses to let the page use it, as some do in private windows
- **When** a game ends with a new high score of 7300
- **Then** the game goes on without an error
- **And** the high score is 7300 until the page is closed

[test: is kept in memory for the visit when storage refuses to work : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L319 ]
[test: is kept in memory when there is no storage at all : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L333 ]
