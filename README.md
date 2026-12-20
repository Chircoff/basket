# Basket

**English** | [Italiano](README.it.md)

A 3D basketball shooting game that runs in the browser, on desktop and phone. Draw the arc from the ball to the rim with your finger or mouse: the shape of the line sets the flight, and the speed of your stroke sets the power.

**[Play now](https://chircoff.github.io/basket/?lang=en)**

![The main menu, designed as a basketball backboard](docs/en/menu.jpg)

## Contents

- [The game in short](#the-game-in-short)
- [Screen flow](#screen-flow)
- [Flow of a shot](#flow-of-a-shot)
- [Game modes](#game-modes)
- [Scoring](#scoring)
- [Difficulty](#difficulty)
- [The three arenas](#the-three-arenas)
- [How it is built](#how-it-is-built)
- [Running it locally](#running-it-locally)
- [Credits](#credits)

## The game in short

1. Pick an arena, a difficulty and a mode on the backboard.
2. Touch the ball and draw the arc up to the rim.
3. As you draw, the color of the line tells you whether your speed is right: green is good, blue is too slow, red is too fast.
4. Lift your finger and the ball flies.

The game is available in English and Italian. It starts in your browser's language, and the IT/EN button in the menu switches it.

Curve the line sideways to put spin on the ball. End it on the backboard to bank the shot in.

![A game in progress: two shots made in a row, the crowd cheers and the LED boards show "SWISH! +1"](docs/en/game.jpg)

## Screen flow

```mermaid
flowchart TD
    L[Loading] --> M[Menu]
    M -->|Rules| R[Rules]
    R --> M
    M -->|Practice| A[Free practice]
    M -->|"Play: Shootout"| I[Meet the rival]
    M -->|"Play: other modes"| D[Meet the challenge]
    I --> C[Countdown]
    D --> C
    C --> P[Game]
    P <-->|"button, Esc, P or back"| Z[Pause]
    A <--> Z
    Z -->|Quit| M
    P --> F[Result]
    F -->|"round won"| I
    F -->|"final won"| V[Victory]
    F -->|"round lost: retry"| I
    F -->|"play again"| D
    F -->|Menu| M
    V -->|"play again"| I
    V -->|Menu| M
```

Each screen has its own address (`#menu`, `#regole`, `#turno`, `#partita`, `#allenamento`, `#risultato`, `#vittoria`), so the browser's back button works: during a game it pauses instead of leaving. The game also pauses by itself when you switch tabs.

![The first rival's introduction, with the choice of the gold rack](docs/en/round.jpg)

## Flow of a shot

```mermaid
flowchart TD
    S[The ball moves from the rack to your hand] --> T{Does the touch start on the ball?}
    T -->|no| H[Hint: start on the ball]
    H --> T
    T -->|yes| G[The stroke is recorded: points and timing]
    G --> X{Where does the line end?}
    X -->|"near the rim"| X1[Shot at the rim]
    X -->|"on the backboard"| X2[Bank shot]
    X -->|elsewhere| X3[Off target]
    X1 --> V[Stroke speed adjusts the depth]
    X2 --> V
    X3 --> B
    V --> B[Arc height picks the flight time, sideways curve adds spin]
    B --> N[Physics simulation: rim, backboard, net, floor]
    N --> E{Does it drop through the rim from above?}
    E -->|yes| E1[Points, streak, crowd celebration]
    E -->|no| E2[Streak reset and a tip on what to fix]
```

### From stroke to flight

`planShot()` does the work, in four steps:

| What you draw | What it controls | How it is computed |
|---|---|---|
| End point | Aim | A ray goes from the camera through the touched point and meets the plane of the rim or of the backboard |
| Speed | Power | Length of the line divided by the on-screen distance from ball to rim and by the duration. The gesture counts, not the size of the screen |
| Arc height | Flight | Flight times from 1.0 to 2.6 seconds are tried, keeping the one whose highest point on screen best matches the drawing |
| Sideways curve | Spin | The largest deviation from the straight line becomes a sideways acceleration and a rotation of the ball |

The ideal speed is `3.5 + 0.09 × distance in meters`, so longer shots need a slightly quicker stroke. Outside the tolerance, the target moves forward (too fast, long shot) or back (too slow, short shot). A small random shake is added at the end, and it is smallest when the speed is perfect.

The starting velocity comes from the target through the projectile motion formula. From there on physics decides: no basket is awarded in advance.

## Game modes

| Mode | Goal | Ends when |
|---|---|---|
| **Shootout** | Three rivals in a row, 25 balls from five spots in 60 seconds | Balls or time run out. You must beat the rival's score to advance |
| **Course** | Eight stages, from under the basket to half court. You only move on by scoring | All eight stages are done. Time counts |
| **Three lives** | Shots from ever-changing spots that tend to get farther away, 10 seconds each | Three misses |
| **One minute** | As many points as you can, with a new spot for every shot | Time runs out |
| **Sharpshooter** | Ten threes, two per spot | Ten shots |
| **Around the world** | Seven spots around the basket. Two misses from the same spot send you back to the start | The lap is complete. Time counts |

Course and Around the world end after four minutes in any case. There is also a **Practice** mode, with no clock and no opponents.

In Shootout the rivals get stronger and your hand shakes more:

| Round | Rival | Rival's points |
|---|---|---|
| First round | Bruno "Spring" Ferrante | 11–13 |
| Semifinal | Lia "Deadeye" Marangoni | 15–17 |
| Final | Teo "Ice" Valdés | 19–21 |

## Scoring

The points for a basket are three values multiplied together:

- **Base:** 1 point in Shootout. In Three lives and One minute it is 1, 2 or 3 depending on distance. In Sharpshooter it is 3 for a clean shot, 1 if the ball touches the rim or backboard.
- **Gold ball:** doubles the points. In Shootout the last ball at each spot is gold, plus one whole rack that you choose before the round.
- **Streak:** after three in a row the ball is *on fire* (×2), after six it is *red hot* (×3). One miss resets it.

A clean shot also gives you time: 1.5 seconds in Shootout, 2 in One minute. In Shootout, if you use up all the balls early you get one point for every 4 seconds left.

In Course and Around the world points do not count, only time does.

## Difficulty

The gesture is always the same. What changes is how much the game corrects your mistakes.

| | Easy | Normal | Realistic |
|---|---|---|---|
| Speed tolerance | ×4 | ×2.3 | ×1 |
| Sideways aiming error that remains | 12% | 32% | 68% |
| Effect of a wrong speed | 15% | 40% | 100% |
| Hand shake | 25% | 50% | 100% |
| Area that counts as "the rim" | ×2.6 | ×1.6 | ×1 |
| Arc drawn too flat | Raised | Raised a little | Left as it is |

All the values are in the `DIFF` table in `index.html`. Records are shared across the three levels.

## The three arenas

**Stadium.** A packed arena, LED ribbons with made-up ads and live game data, and a video board.

![Stadium arena](docs/en/stadium.jpg)

**Street.** A street court at sunset, with a mural, a fence, shops, roads and buildings. The net is made of chain, and it sounds like it too.

![Street arena](docs/en/street.jpg)

**Rooftop.** A court on top of a building at night, with the city lit up all around.

![Rooftop arena](docs/en/rooftop.jpg)

## How it is built

There is no build step: the game is a single HTML file plus its sounds.

```
index.html   page, styles and game code
sounds/      audio recordings and music
docs/        images for the READMEs (docs/en for the English one)
```

Names and comments in the code are mostly in Italian.

### The game loop

State lives in a single object, `S`: screen, mode, score, time, balls in flight. On every frame the game updates, in this order:

1. camera and time;
2. rules of the current mode;
3. ball physics;
4. net;
5. crowd, LED boards and particles;
6. 3D rendering and effects;
7. the player's line, drawn over the scene.

### Graphics

- **Engine:** [three.js](https://threejs.org) 0.170 loaded from a CDN, with soft shadows, bloom and ACES tone mapping.
- **Textures:** almost everything is drawn by code at startup. Hardwood, asphalt, facades, signs and the grain of the ball are not downloaded images.
- **Crowd:** 80 different people, each in 6 poses, painted into a single texture. The spectators are one `InstancedMesh`, and the shader picks each one's pose, the cheering and the wave.
- **City:** buildings, roads and cars are generated by code and merged by material, so the graphics card gets few draw calls.
- **Phone:** the internal resolution is capped to lighten the load, and the camera adapts to the shape of the screen.

### Physics

- **Ball:** steps of at most 1/240 of a second. It handles gravity, spin and bounces off the rim, backboard and floor. Rotation affects the bounce.
- **Net:** 84 nodes joined by elastic constraints (Verlet integration). The ball really pushes it, so every basket moves it differently.
- **Basket:** it only counts if the center of the ball crosses the plane of the rim from above.

### Audio

It uses the Web Audio API. Dribbles, rim, backboard, net and crowd are real recordings, cut into several variants and played at a slightly different pitch each time. If a recording fails to load, the game synthesizes a sound in its place. Reverb and background noise change with the arena.

### Languages

Text in the code is in Italian. The `_T()` function looks up each phrase in the `EN` dictionary, at the top of `index.html`, and returns the English version when needed. This also covers the text drawn inside the scene: LED boards, video board, court, ball rack and the crowd's signs. Shop signs and the names in the ads stay in Italian.

The language is chosen in this order: the `?lang=it` or `?lang=en` parameter in the address, the saved choice, the browser's language. If the browser is not in Italian, the game starts in English. Switching language reloads the page, because many textures are drawn at startup.

### Saved data

Records, stars, arena, mode, difficulty, language and audio preferences stay in the browser's `localStorage`. The game has no server and does not send this data to anyone. It only connects out to download three.js (jsDelivr) and the fonts (Google Fonts).

## Running it locally

You need a small web server, because if you open the file directly the browser blocks the sounds from loading. With Python installed, from the project folder:

```bash
python3 -m http.server 8765
```

Then open `http://localhost:8765`. You need an internet connection for three.js and the fonts.

## Credits

Public domain (CC0) recordings from [Freesound](https://freesound.org): dribbles by OBXJohn, rim by reedhos, backboard by PerMagnusLindborg, net by Hann90, crowd by kyles, SEF7, fattirewhitey and phmiller42.

Music from [OpenGameArt](https://opengameart.org): "Funked Up" by Joth and "Raspberry Jam".

The brands, rivals and ads you see in the game are made up.
