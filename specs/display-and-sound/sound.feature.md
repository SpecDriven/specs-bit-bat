# Sound

The footage the remake was built from is silent on what the PC speaker did, so the sounds are the remake's own, kept in the speaker's style: one square-wave voice playing one note at a time, quietly.

## S1: Each event in the game has its cue @v1 [proposed]

- **Given** a game with sound on
- **When** <event>
- **Then** the <cue> cue is played

| event                                    | cue       |
| ---------------------------------------- | --------- |
| the cave has been drawn and play begins  | start     |
| the gun fires                            | shoot     |
| a bat is shot                            | bat-hit   |
| a spider or a blob is shot               | big-hit   |
| the gun is destroyed                     | gun-lost  |
| the level steps up                       | level-up  |
| an extra gun is earned                   | extra-gun |
| the game ends                            | game-over |

[test: draws the cave in, then hands over the gun : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L32 ]
[test: fires from the muzzle, straight up at 250 pixels a second : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L288 ]
[test: a spider or a blob that is shot plays the big-hit cue, a bat its own : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L432 ]
[test: takes one from the rack and gives a moment's grace : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L126 ]
[test: step up every 70 seconds and bring one more bat : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L176 ]
[test: awards an extra gun every 50,000 points : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L89 ]
[test: ends the game when it is lost at GUNS 0, and records a new high score : https://github.com/SpecDriven/bit-bat/blob/main/test/Game.test.ts#L140 ]
[test: polls input, ticks, plays cues and presents a frame per refresh : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L269 ]

## S2: A cue is a short run of square-wave notes @v1 [proposed]

- **Given** sound is on
- **When** the <cue> cue is played
- **Then** <notes> square-wave notes are heard one after another, each starting as the one before stops, going <direction> in pitch

| cue       | notes | direction |
| --------- | ----- | --------- |
| start     | 3     | up        |
| shoot     | 2     | down      |
| bat-hit   | 3     | down      |
| big-hit   | 4     | up        |
| gun-lost  | 7     | down      |
| level-up  | 4     | up        |
| extra-gun | 4     | up        |
| game-over | 4     | down      |

The shoot cue, for one, is 990 Hz for 25 milliseconds and then 740 Hz for 30.

[test: plays each cue as a run of square-wave notes, one at a time : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L408 ]
[test: the %s cue is %i notes going %s : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L436 ]

## S3: M mutes and unmutes @v1 [proposed]

- **Given** any screen of the game
- **When** the player presses M
- **Then** no cue is heard until the player presses M again
- **And** the game itself goes on as before

[test: M mutes and unmutes whatever screen is showing : https://github.com/SpecDriven/bit-bat/blob/main/test/App.test.ts#L309 ]
[test: is silent while muted and back when unmuted : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L449 ]

## S4: Sound starts with the first cue @v1 [proposed]

- **Given** a browser that allows sound only after the player has pressed a key
- **When** the first cue is played
- **Then** the browser's audio is started then, not when the page opens
- **And** audio the browser has put to sleep is woken for each cue

[test: starts the browser's audio on the first cue, and wakes it if the browser suspended it : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L463 ]

## S5: A browser without sound does not stop the game @v1 [proposed]

[negative]

- **Given** a browser that has no audio or refuses to start it
- **When** a cue is played
- **Then** nothing is heard
- **And** the game goes on

[test: stays quiet, and the game goes on, in a browser without audio : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L480 ]
[test: stays quiet, and the game goes on, when the browser refuses audio : https://github.com/SpecDriven/bit-bat/blob/main/test/Services.test.ts#L488 ]
