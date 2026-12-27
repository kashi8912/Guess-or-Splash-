# Guess or Splash

A Hangman game with balloons, a falcon and one hungry shark, built with plain JavaScript and HTML5 Canvas.

**[▶ Play it live](https://kashi8912.github.io/Guess-or-Splash-/)**

![Gameplay: a falcon dives at the balloons after a wrong guess](docs/gameplay.png)

## How to play

Guess the hidden word one letter at a time. Each wrong guess sends a falcon to pop one of your four balloons. Solve the word and a rescue jet picks you up. Lose every balloon, or run out of time, and you splash down next to the shark.

Use the on-screen keyboard or your own.

## Features

- Five categories (Animals, Countries, Programming, Food, Space) and three difficulty levels
- One hint per round
- Automatic letter reveals in the last 30 seconds, never including the last hidden letter
- Solo mode with a win streak, and a two-player Duel on one device
- Scores saved in your browser
- Spring-based balloon physics and a shark that reacts to your guesses
- Sound effects synthesized in the browser, with a mute button
- Layouts for desktop and phone screens

| Home | Rescue |
|---|---|
| ![Home screen](docs/home.png) | ![Rescue jet after a solved word](docs/rescue.png) |

## Rules in detail

| Level | Round time | Word points |
|---|---|---|
| Easy | 90 s | 10 per letter |
| Medium | 75 s | 20 per letter |
| Hard | 60 s | 30 per letter |

| Word length | Most letters revealed automatically |
|---|---|
| Under 6 | 2 |
| 6 or 7 | 3 |
| Over 7 | 4 |

A win also earns 25 points per remaining balloon and, in Solo, a streak bonus of 20 per consecutive win. The hint costs 15 points and each automatic reveal costs 10.

## Built with

- HTML5 Canvas for the scene and animation
- HTML and CSS for the interface panels
- Web Audio API for sound
- `localStorage` for scores

There are no libraries, image files or build step. The whole game is in [`index.html`](index.html).

## Run locally

```bash
git clone https://github.com/kashi8912/Guess-or-Splash-.git
```

Then open `index.html` in a browser.

## How the code works

- A round moves through set phases (play, falcon attack, settle, win or lose), so input is ignored while an animation is deciding the result.
- One `requestAnimationFrame` loop with a capped time step drives all movement.
- Starting a new round resets the scene, so no animation carries over.

## Limitations

- Duel is for one shared device. There is no online multiplayer.
- Scores are not shared between players or devices.
