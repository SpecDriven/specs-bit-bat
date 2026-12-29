# Status lines

During a game the top text row carries the score, the guns left and the high score, and the bottom text row names the keys. Both are outside the cave, which lies between them, and both are drawn in the text colour of the level: brown on a green cave, light grey on a cyan cave, green on a brown cave.

![A game on level one, with its status lines](/.images/level-1-green-cave-23407d4b.png)

## S1: The top line shows the score, the guns left and the high score @v1 [proposed]

- **Given** a game with a score of <score>, <guns> guns left and a high score of <high>
- **When** the screen is drawn
- **Then** the top row reads <row>, with the score starting in column 8, the guns right-aligned in columns 21 and 22, and the high score starting in column 33

| score | guns | high  | row                                     |
| ----- | ---- | ----- | --------------------------------------- |
| 12340 | 4    | 50000 | `SCORE  12340   GUNS  4    HIGH  50000` |
| 0     | 12   | 0     | `SCORE  0       GUNS 12    HIGH  0`     |

[test: show the score, the guns left and the high score along the top : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L69 ]

## S2: The bottom line names the keys @v1 [proposed]

- **Given** a game
- **When** the screen is drawn
- **Then** the bottom row reads `<P>ause  e<X>it  INS/DEL  <SPACE>`

[test: name the keys along the bottom : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L77 ]
