# V2 Phaser Game

In this second version of the project, I decided to start fresh. With the idea of doing something original, creative, and inspired by other developers who turned their websites into games (like [bruno-simon.com](https://bruno-simon.com/)), I created a game to present my skills in different programming languages and frameworks in a fun and interactive way. 🚀

## Open The Game

To start playing the game open the modal by clicking the computer icon button on the right bottom corner, that will open up a modal with multiple options:

![Open Modal](./assets/V-PDF/Modal.png)

Click on the option: `Let's play a game`/`Jogar CV Interativo` and have fun:)

Or you can just click on this link: https://201flaviosilva.github.io/s/game

## Start Page

The initial scene of the game, where you can either enter the rabbit hole 🐇 and start playing —> exploring my skills through gamification.

This is where the game truly begins. In this interactive menu, the player controls a spaceship using the keyboard and can choose between several options:

- [Options](#options)
- [Pascal Game](#pascal-game)
- [Web Game](#web-game)
- [Gaming Game](#gaming-game)
- [Snake Game](#snake-game)

![Start Scene](./assets/V2/Start.png)

## Options

In this scene, the player can:

- Change the game language (Portuguese/English) 🌎
- Toggle fullscreen mode 🖥️
- Toggle sound 🔊

![Options Scene](./assets/V2/Options.png)

## Pascal Game

A Super Mario-style game (strongly inspired by its first level) where I pay tribute to the first two programming languages I learned: [Pascal/PascalZim](https://pascalzimbr.blogspot.com/) and [Lazarus](https://www.lazarus-ide.org/).

The Goombas are replaced by Duke, the Java mascot, symbolizing the language that gave me many headaches and sleepless nights. 😅

![Pascal Game](./assets/V2/Pascal.png)

## Web Game

In this shoot 'em up (or rather shoot 'em right) game, the player controls a spaceship that fires programming languages like HTML, CSS, SASS, JavaScript, and React, aiming to destroy all the Dukes (again). 🔥

Being a huge fan of particles, I tried to apply them everywhere to make this game an explosive experience! 💣

![Web Game](./assets/V2/Web.png)

## Gaming Game

Inspired by another arcade classic, Space Invaders 👾, I recreated the game in Phaser to represent the game development tools I know best: Phaser and Godot.

The spaceship's shots alternate between the Godot and Phaser logos, and each shot can only destroy the enemy that matches its sprite. 🚀

This time, to change things up, the player controls Duke — yes, I finally gave Duke the role of the good guy! 🦸‍♂️

![Gaming Game](./assets/V2/Game.png)

## Snake Game

Another game inspired by a classic: Snake 🐍. Here I showcase all the languages and frameworks where I feel I have some skill (not much, but enough to proudly display on my résumé).

Pascal, Lazarus, Visual Basic, HTML, CSS/SCSS, JavaScript, React, Godot, and Phaser. 💻

Once again, Duke (representing Java) makes a special appearance — this time as the protagonist: the snake itself! 🎮

![Snake Game](./assets/V2/Snake.png)

## Tech Stack

- [Phaser 4](https://phaser.io/) as the game engine, with Arcade Physics.
- [Vite 8](https://vite.dev/) for the dev server and the build. Phaser is bundled in its own chunk, so updates to the game code don't invalidate the cached engine.
- The game was first written for Phaser 3 and was upgraded to Phaser 4 in December 2026.

## Run Locally

From the root of the repository:

```bash
npm run start:game
```

- `npm run build:game` builds the game into `game/dist/`.
- Add `?debug=true` to the game's URL to turn on its debug mode, which is meant for development.

## Assets

Some of the assets were built by me using [Piskel App](https://www.piskelapp.com/), but others, mainly the ones used on the Pascal Game/Super Mario game, are from [gameart2d](https://www.gameart2d.com/) team.