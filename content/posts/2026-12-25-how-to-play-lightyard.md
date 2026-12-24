---
title: How to Play Lightyard
date: 2026-12-25
topic: games
dek: Rules, pieces, color mixing, building and sharing puzzles, and the daily puzzle, with a video tour of the game.
thumb: /img/lightyard-sizzle-poster.jpg
---
:::play Lightyard | Pick a puzzle, place mirrors, press play. The ? button has the full rules. Opens in a new tab. | /lightyard.html

Lightyard is a puzzle game about guiding packets of colored light. This page covers the rules, every piece on the board, and the extras: creating puzzles, sharing them, and the daily puzzle. The ? button inside the game has the same rules in more detail. For the story of how the game got built, read [Building Lightyard](/posts/building-lightyard/).

:::player /img/lightyard-sizzle.mp4 | /img/lightyard-sizzle-poster.jpg | A tour of Lightyard. Press play, turn the sound on, or go full screen.

## The goal

Each puzzle is a grid with at least one **emitter** and one **receiver**. An emitter sends out a fixed sequence of colored packets of light when the run starts. A receiver wants a particular sequence of colored packets to arrive. You place pieces on the board so that every receiver gets exactly what it wants, in order, with nothing left over.

You place pieces, press play, and watch. A failed packet is marked where it went wrong, and the rest of the packets keep going so you can see everything that happens in the run. The speed slider changes playback rate, Step advances one square at a time, and Reset takes you back to the start.

A receiver can accept packets from more than one side. It cycles through its enabled sides clockwise (north, east, south, west), skipping any that are off, and each packet has to arrive from the side that is next in line. A receiver with north and east enabled, wanting red, green, blue, needs red from the north, green from the east, then blue from the north. The next entry side is highlighted on the board.

## Colors

Packets come in seven colors: red, green and blue; yellow (red and green), magenta (red and blue) and cyan (green and blue); and white, which has all three primaries.

When two packets meet or cross at the same time, both take on the union of their colors:

- Red meets blue: both become magenta.
- Red meets green: both become yellow.
- Green meets blue: both become cyan.
- Magenta meets green: both become white.
- Magenta meets red: both stay magenta, since red is already part of magenta.
- White meets anything: both become white.

Crossing is the main way to blend colors. Send two packets through the same square on the same tick and they come out changed. Timing matters, which is why the second packet sometimes needs a longer path.

## Splitting and combining packets

Two things combine packets, and one thing splits them.

- **Merging.** Packets that arrive at the same mirror face together merge into one packet with the combined color. A prism merges packets that arrive on its non-base sides in the same way, and the result leaves through the base.
- **Splitting.** A packet that hits the flat base of a prism splits in two. Primaries and white become two copies of themselves; a secondary color splits into its two components, so magenta becomes blue and red.
- **Crossing without merging.** Packets that reflect off opposite faces of a regular mirror at the same time stay separate and keep their own colors.

## The pieces you place

- **Mirror.** Reflects a packet 90°. It has two orientations, and can optionally flip each time a packet hits it.
- **Half-mirror.** One side reflects and the other lets packets straight through. The bright line is the reflective side. It can face any of four directions, and can follow a pattern of up to four orientations as packets hit it.
- **Prism.** A triangle with a flat base. It splits packets that hit the base and merges packets that come in from the other sides. It also faces four directions, with the same optional orientation pattern.
- **Mirror colors.** Some puzzles let a mirror or half-mirror reflect only one color. A packet reflects if it contains every component of that color, and passes straight through otherwise. A red mirror reflects red, yellow, magenta and white; a white mirror reflects only white. The mirror never changes the packet's color.

Each puzzle says which tools you get. Regular mirrors are always available; half-mirrors, prisms and mirror colors can each be turned off by the puzzle's designer.

## What's already on the board

Some pieces come with the puzzle and can't be moved. They sit on slightly lighter squares.

- **Emitters and receivers**, described above.
- **Crystals.** A crystal slows any packet passing through it to half speed. A clear crystal leaves the color alone. A black crystal absorbs everything. A colored crystal only lets through packets that contain all of its color's components, and the packet leaves as exactly that color, so a cyan packet entering a blue crystal comes out blue. Everything else is absorbed. Some crystals have a durability number and crumble after that many packets.
- **Transformers.** A transformer moves a packet one step along the color spectrum, red, yellow, green, cyan, blue, magenta, or the reverse, as its strip shows. Packets passing through at the same time change independently and don't mix inside. White has no place on the spectrum, and neither does a packet already at the end of it.

## How a run fails

A run fails if a packet hits an emitter, leaves the board, enters a receiver from the wrong side, or arrives at a receiver in the wrong color. Packets left over after every receiver is full also count as a failure. Some puzzles add their own rules:

- **No Interactions:** packets can't mix or merge at all, even when they are the same color.
- **Strict Count:** the number of packets can't change through merging, splitting or absorption.
- **Strict Crystals:** a crystal can't absorb any packet.

## Solving

Open the game, pick a puzzle in Solve mode, and choose New Solution. Pick a piece from the toolbar and click an empty square to place it; click a placed piece to configure it. You can drag across empty squares to place several at once. Clone copies a piece you've placed, and Eraser removes pieces.

A solved puzzle gets a star, and the game records how many pieces you used and how many ticks the run took. Some puzzles show goals for both, and you can try to beat them. Each puzzle can hold many solutions, so you can keep an old attempt around while you try another idea. Undo and redo cover everything you do on the board.

The gear menu holds your settings. See Colorblind mode and Sound below.

## Colorblind mode and sound

Open the gear button in the header for **Preferences**.

- **Colorblind mode** adds a letter to each moving packet, each colored crystal, and each mirror color badge, so every color can be identified by its letter as well as its hue. Emitter and receiver sequences show color letters when their configuration is open.
- **Sound** turns on audio for packet interactions and for the celebration when you solve a puzzle. The copy on this site starts with sound on; switch it off in Preferences any time.
- **Show element sequences** displays the programmed orientations of half-mirrors and prisms in small panes before a run, so you can see what each one will do next.
- **Player name** is the name used in the solved-puzzle celebration.

These preferences are saved in your browser.

## Creating puzzles

Switch to Create mode to design your own. Puzzles are organized into sets, and you can reorder them by dragging. In the design workspace you place the fixed pieces: emitters, receivers, crystals, transformers, and mirrors, half-mirrors and prisms that solvers can't change.

- Emitters and receivers each take a sequence of up to ten colors and one or more directions.
- Setup lets you name the puzzle, set the grid size (5 to 15 rows by 5 to 11 columns), and write an optional introduction that players see when they start a new solution.
- Setup also holds the rule switches (No Interactions, Strict Count, Strict Crystals) and which solution tools players get.
- **Try It Now** opens a fresh solution on your puzzle so you can test it right away.

Built-in puzzles are read-only, but you can clone one into your own set and change it.

## Sharing puzzles and solutions

Everything you create is saved in your browser. To move it somewhere else, each level of the game (a solution, all the solutions to a puzzle, a puzzle, a whole set) can be copied and pasted through the clipboard, or exported and imported as a file.

When the game is connected to its online service, there are two more options on the menus:

- **Share Puzzle Online** gives your puzzle a link that anyone can open and play. Shared puzzles show up under Community in the Online tab.
- **Upload Solution** sends a solution to the puzzle's online board. The server replays the layout to check it, and marks it as verified along with the number of ticks it took. A layout that can't be checked yet is listed as unverified.

The Online tab lets you browse daily, built-in and community puzzles. Other players' solutions stay hidden until you ask to see them, so you can solve a puzzle first and compare afterwards.

## The daily puzzle

The Daily tab has a new puzzle each day. A day's puzzle opens at 10 pm Eastern the evening before and closes at midnight Eastern. Solve it before then and you earn a gold star; solve it after the deadline and the star is blue. Only gold stars count toward your streak, and the tab shows your current and longest streaks.

Daily stars and streaks are saved in your browser. Sign in with your email to carry them across devices. Once a day ends, its puzzle moves into the daily archive in the Online tab, along with everyone's solutions.

:::play Lightyard | Pick a puzzle, place mirrors, press play. The ? button has the full rules. Opens in a new tab. | /lightyard.html
