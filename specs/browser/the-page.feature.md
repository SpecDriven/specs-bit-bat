# The page

The game is a single web page: the screen in a dark monitor case, and under it either a line of key hints or, on a touch screen, the touch buttons. It is served at https://bit-bat.specdriven.app.

![The page with a game in play](/.images/browser-page-1f6d6e28.jpg)

## S1: The page shows the game's screen at four by three @v1 [proposed]

- **Given** a browser of any size
- **When** the page is opened
- **Then** it shows one screen, labelled "Bit-Bat game screen", as wide as fits and three quarters as tall as it is wide
- **And** the game draws on that screen

[test: has one screen for the game to draw on, kept at four by three : https://github.com/SpecDriven/bit-bat/blob/main/test/Page.test.ts#L16 ]

## S2: The keys are listed under the screen @v1 [proposed]

- **Given** a browser with a mouse or trackpad
- **When** the page is opened
- **Then** under the screen it reads "Click the screen first. ← → or Ins / Del or A / D move · Space fire · P pause · X exit · M mute"
- **And** under that "An unofficial remake of Albert Savoia's 1980s DOS game, written in TypeScript with Effect."
- **And** the browser tab is titled "Bit-Bat"

[test: lists the keys under the screen and says what the game is : https://github.com/SpecDriven/bit-bat/blob/main/test/Page.test.ts#L39 ]

## S3: A page that cannot show the game says so @v1 [proposed]

[negative]

- **Given** a page with no screen for the game to draw on, or a browser that cannot draw on one
- **When** the page is opened
- **Then** the game does not start
- **And** the page reads "Bit-Bat could not start:" followed by the reason, such as `No <canvas> matches "#screen"` or "2D canvas is not available"

[test: says so on the page when the game cannot start : https://github.com/SpecDriven/bit-bat/blob/main/test/Page.test.ts#L47 ]
[test: fails with a message when the page has no screen to draw on : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L593 ]
[test: fails with a message when the browser cannot draw in 2D : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L602 ]

## S4: The game gives back what it took when it shuts down @v1 [proposed]

- **Given** a running game that listens to the keyboard and the touch buttons and has started the browser's audio
- **When** the game is shut down
- **Then** it no longer listens to anything on the page
- **And** the audio is closed

[test: stops listening when the game is shut down : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L195 ]
[test: starts the browser's audio on the first cue, and wakes it if the browser suspended it : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L463 ]
