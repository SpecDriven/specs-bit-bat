# Game over

The game ends when the gun is lost with none left in the rack. The cave stays on screen, empty, with the messages over it, until the player starts again or leaves.

![Game over with a new high score](/.images/game-over-high-score-fe020bea.png)

## S1: Losing the gun at GUNS 0 ends the game @v1 [proposed]

- **Given** a game showing GUNS 0
- **When** the gun is hit and the 1.8 seconds of its destruction have passed
- **Then** "GAME OVER", "PRESS RETURN TO START A NEW GAME" and "PRESS 'X' TO STOP PLAYING" are shown over the cave
- **And** the game-over cue is played

[test: ends the game when it is lost at GUNS 0, and records a new high score : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L140 ]
[test: say that the game is over and how to go on : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L93 ]

## S2: The cave empties when the game ends @v1 [proposed]

- **Given** a game with bats, bombs, a spider and a blob in the cave
- **When** the game ends
- **Then** the bats, the bombs, the spider and the blob are gone, and no gun is drawn
- **And** the score and GUNS 0 stay on the status line
- **And** the controls do nothing; only debris still in the air finishes falling

[test: empties the cave : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L403 ]
[test: leaves nothing to play with, only the debris settling : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L417 ]
[test: is not drawn while it is destroyed or after the game is over : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L130 ]

## S3: A new high score is congratulated and kept @v1 [proposed]

- **Given** a game with a score of 4200 and a high score of 1000
- **When** the game ends
- **Then** "CONGRATULATIONS YOU HAVE THE HIGH SCORE." is shown across the top of the cave
- **And** the status line shows HIGH 4200
- **And** 4200 is stored as the high score

[test: ends the game when it is lost at GUNS 0, and records a new high score : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L140 ]
[test: congratulate a new high score : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L102 ]
[test: stores a new high score when a game ends, and only then : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L331 ]

## S4: A score that does not beat the high score changes nothing @v1 [proposed]

[negative]

- **Given** a game with a score of <score> and a high score of 1000
- **When** the game ends
- **Then** no congratulation is shown
- **And** the high score is still 1000 and nothing is stored

| score |
| ----- |
| 900   |
| 1000  |

![Game over without a new high score](/.images/game-over-cfdfe1af.png)

[test: leaves the high score alone when it was not beaten : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L150 ]
[test: counts a score equal to the high score as no new one : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L159 ]
[test: say that the game is over and how to go on : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L93 ]

## S5: Return starts a new game @v1 [proposed]

- **Given** a game that is over, with a high score of 900
- **When** the player presses Return
- **Then** a new game begins in a new cave, which is drawn in
- **And** it has a score of 0, GUNS 4 and HIGH 900
- **And** it is in colour or without, as the player chose for the game before

[test: RETURN starts a new game after game over : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L63 ]
[test: the next game keeps the colour choice and gets a new cave : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L156 ]

## S6: The space bar does not start a new game @v1 [proposed]

[negative]

- **Given** a game that is over
- **When** the player presses the space bar, Y or any key other than Return and X
- **Then** the game-over messages stay as they are

[test: the space bar and P do nothing : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L141 ]

## S7: X after game over goes back to the title @v1 [proposed]

- **Given** a game that ended with a new high score of 900
- **When** the player presses X
- **Then** the title screen is shown
- **And** it shows "HIGH SCORE 900"

[test: X goes back to the title, which now shows the new high score : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L149 ]

## S8: Return does nothing while a game is in play @v1 [proposed]

[negative]

- **Given** a game in play
- **When** the player presses Return
- **Then** the game goes on as if no key had been pressed

[test: RETURN does nothing while a game is in play : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L124 ]
