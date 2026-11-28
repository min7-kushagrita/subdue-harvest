# Submission Night: Hostel Escape

A browser-based 3D first-person escape room set in an engineering hostel, built as a single HTML file, where you solve engineering-flavoured puzzles across four levels to escape before the warden catches you.

## About

It is the night before a 9 AM project deadline. The hostel is locked, the power is flickering, your roommate has vanished, and the warden is making his rounds. You have 45 minutes to find the project file, the lab record and the gate code, then get out.

The game mixes relatable hostel humour with puzzles drawn from first-year engineering: ciphers, binary, circuits, gears, Morse code and pattern spotting. No engineering degree is required, and every puzzle can be solved with the clues in the game.

## Features

- First-person 3D hostel built entirely from simple low-poly shapes (no downloaded models or textures)
- 4 story levels across 8 connected spaces
- Puzzles with a three-step hint system
- 45-minute countdown with time penalties for hints and wrong codes
- Dark "power cut" level lit only by a torch
- Sound effects and ambience generated in code (no audio files), with a mute button
- Works on desktop and mobile
- Single HTML file, so it runs by simply opening it

## Levels and spaces

| Level | Story | Spaces |
|---|---|---|
| 1 | Last Night Before the Submission | Room A, Room B |
| 2 | Power Cut | Corridor 1, Room C |
| 3 | The Missing Roommate | Recreation Hall, Mess |
| 4 | Warden's Round | Corridor 2, Warden's Office |

## How to play

1. Click **Start** and read the briefing.
2. Walk around and inspect objects for clues.
3. Enter codes on locks, panels and doors to unlock the next space.
4. Collect items and keep track of the codes you enter, because you will need them again later.
5. Escape through the gate before the timer reaches 00:00.

**Rules**
- Each hint costs 1:00 (3 hints per puzzle).
- Each wrong code costs 0:15.
- Finish with more time left, fewer hints and fewer wrong codes for a higher star rating.

## Controls

| Action | Desktop | Mobile |
|---|---|---|
| Move | W A S D | On-screen joystick |
| Look | Mouse | Swipe |
| Interact / inspect | Click | Tap |
| Pause / release mouse | Esc | Pause button |
| Mute | Speaker icon | Speaker icon |

## Tech stack

- Built entirely as a **single HTML file** (`index.html`): no frameworks, no build tools, no installs
- The styling (CSS) and game logic (JavaScript) are written inside that same HTML file, which is how browsers run interactive pages
- [Three.js](https://threejs.org/) r128, added with one script tag from cdnjs, for 3D graphics
- Browser built-ins for sound (Web Audio API) and mouse look (Pointer Lock API)

## Getting started

1. Download or clone this repository.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari).
3. An internet connection is needed the first time to load Three.js from the CDN.

To run it from a local server instead:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Project structure

```
.
├── index.html   # the whole game: HTML, CSS and JavaScript
└── README.md    # this file
```

Inside `index.html` the code is split into commented sections: setup, sound module, helper functions, room builders, puzzle data, UI and game loop.

## Customising the game

- **Puzzles and clues:** edit the puzzle data section to change questions, answers and hints.
- **Timer and penalties:** change the countdown, hint cost and wrong-code cost constants near the top of the script.
- **Your own hostel:** swap the room names, menu items, door numbers and in-jokes for ones from your own college.

## Roadmap

- [ ] More puzzles per space
- [ ] Multiple code variants so replays feel fresh
- [ ] Better visuals (lighting, textures, animations)
- [ ] Leaderboard for fastest escapes
- [ ] Multiplayer or co-op mode

## Credits

Created by [Your Name]. Story, puzzles and design by the project team.

## License

Add a license of your choice (for example MIT) before publishing.
