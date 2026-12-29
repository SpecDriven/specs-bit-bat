# CGA display

The game looks like the original because it is drawn like the original: a 320 by 200 screen in the four colours of an IBM Colour Graphics Adapter, with sprites XORed onto it. Text sits on the 40 by 25 grid of 8 by 8 character cells, each cell black behind its letter.

Colour 0 is always black. The other three depend on the palette:

| palette | used for                           | colour 1        | colour 2             | colour 3             |
| ------- | ---------------------------------- | --------------- | -------------------- | -------------------- |
| green   | green and brown caves              | green `#62dc45` | red `#a81f1f`        | brown `#b5601f`      |
| cyan    | cyan caves                         | cyan `#5fcfbd`  | magenta `#b030b0`    | light grey `#b8b8b8` |
| mono    | a game without colour              | grey `#8a8a8a`  | light grey `#c6c6c6` | white `#f4f4f4`      |
| text    | the title and instructions screens | blue `#0000aa`  | light cyan `#55ffff` | grey `#c0c0c0`       |

## S1: The screen is 320 by 200 pixels in four colours @v1 [proposed]

- **Given** any screen of the game, from the title through thirty seconds of play
- **When** it is drawn
- **Then** it is 320 pixels wide and 200 high
- **And** every pixel is one of four colours: black and the three of the palette in use

[test: only ever writes the four CGA colour indices : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L170 ]
[test: are black plus three colours each : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L612 ]

## S2: A pixel takes its colour from the palette in use @v1 [proposed]

- **Given** a frame holding one pixel of each of the four colours
- **When** it is shown with the green palette and then with the cyan palette
- **Then** the pixels are black, `#62dc45`, `#a81f1f` and `#b5601f` the first time
- **And** black, `#5fcfbd`, `#b030b0` and `#b8b8b8` the second time

[test: paints each pixel in its palette colour : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L567 ]

## S3: Sprites are XORed onto the screen @v1 [proposed]

- **Given** a green cave, a bat in open air, a bat in front of the rock and a blob in front of the rock
- **When** the screen is drawn
- **Then** the bat in open air is red
- **And** the bat in front of the rock is brown, so it can still be seen against the green
- **And** the blob, which is drawn in the cave's own colour, shows black against the rock

[test: XORs sprites onto the screen, so a bat changes colour over rock and a blob shows black : https://github.com/SpecDriven/bit-bat/blob/main/test/Screens.test.ts#L142 ]

## S4: The screen is stretched to four by three with hard-edged pixels @v1 [proposed]

- **Given** a page with the game's screen on it
- **When** a frame is shown
- **Then** it fills a canvas of 1600 by 1200: each pixel five wide and six tall, as on a 4:3 monitor
- **And** the pixels are not smoothed

[test: stretches the 320x200 screen onto a 1600x1200 canvas with hard-edged pixels : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L552 ]
[test: has one screen for the game to draw on, kept at four by three : https://github.com/SpecDriven/bit-bat/blob/main/test/Page.test.ts#L16 ]
