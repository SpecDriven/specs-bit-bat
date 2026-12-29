# Pause and exit

P stops a game where it stands and starts it again. X, the original's "exit to system", leaves the game for the title screen from anywhere after the colour prompt.

![A paused game](/.images/paused-7dc64571.png)

## S1: P pauses the game @v1 [proposed]

- **Given** a game in play
- **When** the player presses P
- **Then** everything in the cave stands still
- **And** "PAUSED - PRESS P" is shown across the middle of the cave

[test: P pauses and resumes; X exits to the title and keeps the high score : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L48 ]
[test: say when the game is paused : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L85 ]

## S2: P again resumes the game @v1 [proposed]

- **Given** a paused game
- **When** the player presses P
- **Then** the game carries on from where it stopped
- **And** the pause message is gone

[test: P pauses and resumes; X exits to the title and keeps the high score : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L48 ]

## S3: A paused game ignores every other key @v1 [proposed]

[negative]

- **Given** a paused game
- **When** the player holds a movement key, holds the space bar or presses Return
- **Then** the gun does not move and no shot is fired
- **And** the game is still paused

[test: a paused game stands still whatever is pressed, and can still be left with X : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L101 ]

## S4: X leaves a game for the title screen @v1 [proposed]

- **Given** a game with a high score of 777, in play or paused
- **When** the player presses X
- **Then** the title screen is shown
- **And** the high score is still 777

[test: P pauses and resumes; X exits to the title and keeps the high score : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L48 ]
[test: a paused game stands still whatever is pressed, and can still be left with X : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L101 ]

## S5: A game left with X sets no high score @v1 [proposed]

[negative]

- **Given** a game in play with a score of 5000 and a high score of 100
- **When** the player presses X
- **Then** the high score is still 100
- **And** nothing is stored

[test: X abandons a game without recording its score : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L114 ]

## S6: P does nothing once the game is over @v1 [proposed]

[negative]

- **Given** a game that is over
- **When** the player presses P
- **Then** the game-over messages stay as they are
- **And** no pause message is shown

[test: the space bar and P do nothing : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L141 ]
[test: are not shown for a pause once the game is over : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L109 ]
