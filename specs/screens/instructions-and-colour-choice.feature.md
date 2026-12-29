# Instructions and colour choice

After the title the game lists its keys as the original did, with one line added for the keys a modern keyboard has, and asks the original's question: colour or not. Once that is answered the same screen asks for the space bar to start.

![The instructions with the colour prompt](/.images/instructions-colour-prompt-c204b4f4.png)

## S1: The instructions list the keys and ask about colour @v1 [proposed]

- **Given** the title screen
- **When** the player presses a key
- **Then** the screen is headed "INSTRUCTIONS"
- **And** it lists these lines, each key between an apostrophe and a backtick as on the original:

```text
PRESS 'DEL` TO MOVE RIGHT.
PRESS 'INS` TO MOVE LEFT.
PRESS SPACE BAR TO FIRE.
PRESS 'P` TO PAUSE.
PRESS 'X` TO EXIT TO SYSTEM.
```

- **And** under them, in light cyan, "(ARROW KEYS OR A/D MOVE TOO)"
- **And** below the frame it asks "DO YOU WANT COLOR ?  (Y/N)"

[test: lists the keys and asks whether to play in colour : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L53 ]

## S2: Y chooses colour @v1 [proposed]

- **Given** the colour prompt
- **When** the player presses Y
- **Then** the start prompt is shown
- **And** the game that follows is drawn in the colours of its level

[test: title -> instructions -> ready -> playing : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L19 ]

## S3: N chooses monochrome @v1 [proposed]

- **Given** the colour prompt
- **When** the player presses N and starts a game
- **Then** the game is drawn in black and three greys
- **And** it stays grey on every level

![A game without colour](/.images/monochrome-1c1407d9.png)

[test: N at the colour prompt plays in monochrome : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L42 ]
[test: takes its palette from the level, or grey for a game without colour : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L171 ]

## S4: Only Y and N answer the colour prompt @v1 [proposed]

[negative]

- **Given** the colour prompt
- **When** the player presses the space bar, X or any other key, or presses nothing for ten seconds
- **Then** the colour prompt is still shown

[test: X does nothing at the colour prompt : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L94 ]
[test: title -> instructions -> ready -> playing : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L19 ]

## S5: The start prompt asks for the space bar @v1 [proposed]

- **Given** the colour prompt
- **When** the player answers Y or N
- **Then** the keys are still listed
- **And** the prompt below the frame reads "PRESS SPACE BAR TO START OR 'X' TO EXIT"

![The start prompt](/.images/start-prompt-56bee122.png)

[test: then asks for the space bar, with the keys still listed : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L61 ]

## S6: The space bar starts a game @v1 [proposed]

- **Given** the start prompt and a high score of 500
- **When** the player presses the space bar
- **Then** a new game begins with the cave being drawn
- **And** its status line shows HIGH 500

[test: title -> instructions -> ready -> playing : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L19 ]

## S7: Only the space bar starts the game @v1 [proposed]

[negative]

- **Given** the start prompt
- **When** the player presses Return, Y, N, P or a movement key
- **Then** the start prompt is still shown
- **And** a space bar that was already held down when the prompt appeared does not start the game either

[test: only the space bar leaves the start prompt for the game : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L84 ]

## S8: X at the start prompt goes back to the title @v1 [proposed]

- **Given** the start prompt and a high score of 300
- **When** the player presses X
- **Then** the title screen is shown, with its five seconds starting again
- **And** the high score is still 300

[test: X at the start prompt goes back to the title : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L77 ]
