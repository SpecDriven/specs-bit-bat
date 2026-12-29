# Title screen

The first screen the player sees, and the one every exit leads back to. It is drawn on the 40 by 25 text grid in the title colours: a blue frame, grey text, and the remake line in light cyan.

![The title screen](/.images/title-screen-26477fc5.png)

## S1: The title names the game and asks for a key @v1 [proposed]

- **Given** the page has just opened and no high score is stored
- **When** the first frame is drawn
- **Then** the screen shows, centred inside a blue frame, "B I T - B A T", "b y" and "ALBERT SAVOIA"
- **And** below them "A TYPESCRIPT + EFFECT REMAKE"
- **And** near the bottom "PRESS ANY KEY"
- **And** no high score line is shown

[test: names the game and its author, and asks for a key : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L21 ]

## S2: PRESS ANY KEY blinks @v1 [proposed]

- **Given** the title screen
- **When** time passes
- **Then** "PRESS ANY KEY" is shown for 0.4 seconds and hidden for 0.4 seconds, turn and turn about

[test: blinks PRESS ANY KEY : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L38 ]

## S3: Any key moves on to the instructions @v1 [proposed]

- **Given** the title screen
- **When** the player presses a key, whether or not the game has another use for it
- **Then** the instructions screen is shown

[test: title -> instructions -> ready -> playing : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L19 ]
[test: counts any other key as a key press and nothing more : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L105 ]

## S4: The title moves on by itself after five seconds @v1 [proposed]

- **Given** the title screen
- **When** five seconds pass without a key being pressed
- **Then** the instructions screen is shown

[test: the title moves on by itself : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L36 ]

## S5: The title shows the high score once there is one @v1 [proposed]

- **Given** a high score of 48210
- **When** the title screen is shown
- **Then** "HIGH SCORE 48210" is shown between the remake line and "PRESS ANY KEY"

![The title screen with a high score](/.images/title-screen-high-score-markup-d859d191.png)

[test: shows the high score once there is one : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L33 ]
[test: shows the stored high score from the first frame : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L324 ]
