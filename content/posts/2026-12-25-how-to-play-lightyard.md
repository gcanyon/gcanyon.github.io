---
title: How to Play Lightyard
date: 2026-12-25
topic: games
dek: Rules, pieces, color mixing, building and sharing puzzles, and the daily puzzle, with a video tour of the game.
thumb: /img/lightyard-sizzle-poster.jpg
---
:::play Lightyard | Pick a puzzle, place mirrors, press play. The ? button has the full rules. Opens in a new tab. | /lightyard.html

Lightyard is a puzzle game about guiding packets of colored light. This page covers the rules, the pieces on the board, and the extras: creating puzzles, sharing them, and the daily puzzle. The ? button inside the game also lists the rules. For the story of how the game got built, read [Building Lightyard](/posts/building-lightyard/).

:::player /img/lightyard-sizzle.mp4 | /img/lightyard-sizzle-poster.jpg | A tour of Lightyard. Press play, turn the sound on, or go full screen.

## The goal

Each puzzle is a grid with **emitter(s)** and **receiver(s)**. An emitter sends out a fixed sequence of colored packets of light when the run starts. The packets all travel at the same speed: one square per tick, unless they are slowed down passing through a crystal (see below). A receiver wants a particular sequence of colored packets to arrive. You place pieces on the board so that every receiver gets exactly what it wants, in order, with nothing left over.

You place pieces, press play, and watch. A failed packet is marked where it went wrong, and the rest of the packets keep going so you can see everything that happens in the run. The speed slider changes playback rate, Step advances one square at a time, and Reset takes you back to the start, to try the run as many times as you need.

A receiver can accept packets from more than one side. It cycles through its enabled sides clockwise (north, east, south, west), skipping any that are off, and each packet has to arrive from the side that is next in line. A receiver with north and east enabled, wanting red, green, blue, needs red from the north, green from the east, then blue from the north. The next entry side is highlighted on the board.

## Colors

Packets come in seven colors: red, green and blue; yellow (red and green), magenta (red and blue) and cyan (green and blue); and white, which has all three primaries.

<div class="palette"><span class="chip"><span class="sw big" style="background:#ff4d4d"></span><b>Red</b><i>primary</i></span><span class="chip"><span class="sw big" style="background:#32e428"></span><b>Green</b><i>primary</i></span><span class="chip"><span class="sw big" style="background:#4d4dfe"></span><b>Blue</b><i>primary</i></span><span class="chip"><span class="sw big" style="background:#ffd94d"></span><b>Yellow</b><i>red + green</i></span><span class="chip"><span class="sw big" style="background:#e45cff"></span><b>Magenta</b><i>red + blue</i></span><span class="chip"><span class="sw big" style="background:#28f0ff"></span><b>Cyan</b><i>green + blue</i></span><span class="chip"><span class="sw big" style="background:#f5f6fa"></span><b>White</b><i>all three</i></span></div>

Crossing blends colors. Send two packets through the same square on the same tick and they come out with their colors combined. Timing matters, so one packet will often need a longer path.
When two packets meet or cross at the same time, both take on the union of their colors:

- <span class="sw" style="background:#ff4d4d"></span>red meets <span class="sw" style="background:#4d4dfe"></span>blue: both become <span class="sw" style="background:#e45cff"></span>magenta.
- <span class="sw" style="background:#ff4d4d"></span>red meets <span class="sw" style="background:#32e428"></span>green: both become <span class="sw" style="background:#ffd94d"></span>yellow.
- <span class="sw" style="background:#32e428"></span>green meets <span class="sw" style="background:#4d4dfe"></span>blue: both become <span class="sw" style="background:#28f0ff"></span>cyan.
- <span class="sw" style="background:#e45cff"></span>magenta meets <span class="sw" style="background:#32e428"></span>green: both become <span class="sw" style="background:#f5f6fa"></span>white.
- <span class="sw" style="background:#e45cff"></span>magenta meets <span class="sw" style="background:#ff4d4d"></span>red: both become <span class="sw" style="background:#e45cff"></span>magenta, since red is already part of magenta.
- <span class="sw" style="background:#f5f6fa"></span>white meets anything: both become <span class="sw" style="background:#f5f6fa"></span>white.

## The pieces you place

<span class="pic"><svg viewBox="0 0 44 44" width="44" height="44" aria-hidden="true"><rect width="44" height="44" rx="8" fill="#131820"/><line x1="11" y1="33" x2="33" y2="11" stroke="#e8ecf5" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/></svg></span>**Mirror.** Reflects a packet 90°. It has two possible orientations, you choose which, and you can optionally set it to flip each time a packet hits it.

<span class="pic"><svg viewBox="0 0 44 44" width="44" height="44" aria-hidden="true"><rect width="44" height="44" rx="8" fill="#131820"/><polygon points="9,35 35,9 35,35" fill="rgba(255,255,255,.12)"/><line x1="9" y1="35" x2="35" y2="9" stroke="#e8ecf5" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/></svg></span>**Half-mirror.** The bright side reflects like a regular mirror, and the other side lets packets straight through. It can face any of four directions, and can follow a pattern of up to four orientations as packets hit it.

<span class="pic"><svg viewBox="0 0 44 44" width="44" height="44" aria-hidden="true"><rect width="44" height="44" rx="8" fill="#131820"/><polygon points="22,8 37,34 7,34" fill="rgba(255,255,255,.08)" stroke="#cfd5e3" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/><line x1="7" y1="34" x2="37" y2="34" stroke="#e8ecf5" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/></svg></span>**Prism.** A triangle with a flat base. It redirects packets that hit from any of the non-base sides to exit from the base. It also faces four directions, and can follow a pattern of up to four orientations as packets hit it.

<span class="pic"><svg viewBox="0 0 44 44" width="44" height="44" aria-hidden="true"><rect width="44" height="44" rx="8" fill="#131820"/><line x1="11" y1="33" x2="33" y2="11" stroke="#ff4d4d" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/><circle cx="33" cy="33" r="5" fill="#28f0ff"/></svg></span>**Mirror colors.** Some puzzles let a mirror or half-mirror have a color. A packet reflects if it contains every component of the mirror's color, and passes straight through otherwise. For example:

- a <span class="sw" style="background:#ff4d4d"></span>red mirror reflects <span class="sw" style="background:#ff4d4d"></span>red, <span class="sw" style="background:#ffd94d"></span>yellow, <span class="sw" style="background:#e45cff"></span>magenta and <span class="sw" style="background:#f5f6fa"></span>white;
- a <span class="sw" style="background:#28f0ff"></span>cyan mirror reflects <span class="sw" style="background:#28f0ff"></span>cyan and <span class="sw" style="background:#f5f6fa"></span>white and passes everything else;
- a <span class="sw" style="background:#f5f6fa"></span>white mirror reflects only <span class="sw" style="background:#f5f6fa"></span>white.

The mirror doesn't change the packet's color.

Each puzzle says which tools you get. Regular mirrors are always available; half-mirrors, prisms and mirror colors can each be turned off in the puzzle's design.

## Splitting and combining packets

Half-mirrors can combine packets.

Prisms can split and combine packets.

**Merging.**

- Merging combines colors the same way crossing packets does.
- Packets that arrive at a prism from its non-base sides at the same time emerge from its base combined. Up to three packets can be merged this way.
- Packets that arrive at the reflective side and back of a half-mirror at the same time and emerging in the same direction will combine. Two sets of two packets can be merged this way in a single tick.

**Splitting.**

- A packet that hits the flat base of a prism splits in two, coming out the two non-base sides.
- Primaries and white become two copies of themselves.
- Secondary colors split into their two components, so for example <span class="sw" style="background:#e45cff"></span>magenta becomes <span class="sw" style="background:#4d4dfe"></span>blue and <span class="sw" style="background:#ff4d4d"></span>red.

**Passing without merging.** Packets that reflect off opposite faces of a regular mirror at the same time stay separate and keep their own colors.

## What's already on the board

Some pieces come with the puzzle and can't be moved. They sit on slightly lighter squares.

<span class="pic"><svg viewBox="0 0 44 44" width="44" height="44" aria-hidden="true"><rect width="44" height="44" rx="8" fill="#131820"/><circle cx="15" cy="22" r="6.5" fill="#ff4d4d"/><line x1="22" y1="22" x2="36" y2="22" stroke="#e8ecf5" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/><polyline points="31,17 37,22 31,27" stroke="#e8ecf5" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/></svg></span><span class="pic"><svg viewBox="0 0 44 44" width="44" height="44" aria-hidden="true"><rect width="44" height="44" rx="8" fill="#131820"/><rect x="21" y="12" width="16" height="20" rx="3" stroke="#cfd5e3" stroke-width="2.5" fill="none"/><line x1="6" y1="22" x2="23" y2="22" stroke="#e8ecf5" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/><polyline points="18,17 24,22 18,27" stroke="#e8ecf5" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/><circle cx="29" cy="37" r="2" fill="#4d4dfe"/><circle cx="35" cy="37" r="2" fill="#32e428"/></svg></span>**Emitters and receivers.** Described above.

<span class="pic"><svg viewBox="0 0 44 44" width="44" height="44" aria-hidden="true"><rect width="44" height="44" rx="8" fill="#131820"/><polygon points="22,7 35,22 22,37 9,22" fill="rgba(40,240,255,.22)" stroke="#28f0ff" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/></svg></span>**Crystals.**

- A crystal slows any packet passing through it to half speed.
- Clear crystals leave the color unchanged.
- Black crystals absorb everything, removing the packet from the board. For some puzzles this is a failure; for others it's a key part of the solution.
- Crystal with a color only let through packets that contain all of their color's components. The packet leaves as exactly the color of the crystal. So for example, a <span class="sw" style="background:#4d4dfe"></span>blue crystal will: absorb a <span class="sw" style="background:#ff4d4d"></span>red packet; pass through a <span class="sw" style="background:#4d4dfe"></span>blue packet; pass through a <span class="sw" style="background:#28f0ff"></span>cyan packet, transforming it to <span class="sw" style="background:#4d4dfe"></span>blue.
- Some crystals have a durability number and crumble after that many packets hit them.

<span class="pic"><svg viewBox="0 0 44 44" width="44" height="44" aria-hidden="true"><rect width="44" height="44" rx="8" fill="#131820"/><defs><linearGradient id="tg"><stop offset="0" stop-color="#ff4d4d"/><stop offset=".2" stop-color="#ffd94d"/><stop offset=".4" stop-color="#32e428"/><stop offset=".6" stop-color="#28f0ff"/><stop offset=".8" stop-color="#4d4dfe"/><stop offset="1" stop-color="#e45cff"/></linearGradient></defs><rect x="7" y="16" width="30" height="12" rx="3" fill="url(#tg)"/><polyline points="30,35 36,35" stroke="#e8ecf5" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/></svg></span>**Transformers.**

- A transformer moves a packet one step along the color spectrum, <span class="sw" style="background:#ff4d4d"></span>red, <span class="sw" style="background:#ffd94d"></span>yellow, <span class="sw" style="background:#32e428"></span>green, <span class="sw" style="background:#28f0ff"></span>cyan, <span class="sw" style="background:#4d4dfe"></span>blue, <span class="sw" style="background:#e45cff"></span>magenta, or the reverse, as its strip shows.
- Packets passing through at the same time change independently and don't mix inside.
- <span class="sw" style="background:#f5f6fa"></span>white has no place on the spectrum, and will fail if it hits a transformer.
- A packet already at the end of the transformer's spectrum will fail if it hits the transformer.

<span class="pic"><svg viewBox="0 0 44 44" width="44" height="44" aria-hidden="true"><rect width="44" height="44" rx="8" fill="#2a3340"/><line x1="11" y1="33" x2="33" y2="11" stroke="#e8ecf5" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/></svg></span>**Other controls.**

- A puzzle design can include pre-placed mirrors, half-mirrors, and prisms. These cannot be configured, moved, nor removed.


## How a run fails

A run fails if a packet hits an emitter, leaves the board, enters a receiver from the wrong side, or arrives at a receiver in the wrong color. Packets left over after every receiver is full also count as a failure. Some puzzles add their own rules:

- **No Interactions:** packets can't mix or merge at all, even when they are the same color.
- **Strict Count:** the number of packets can't change through merging, splitting or absorption. Note that it is possible to merge two packets while splitting another to maintain the count.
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

Built-in puzzles are read-only, but you can clone one into your own set and change the clone.

## Sharing puzzles and solutions

Everything you create is saved in your browser. To move it somewhere else, each level of the game (a solution, all the solutions to a puzzle, a puzzle, a whole set) can be copied and pasted through the clipboard, or exported and imported as a file.

When the game is connected to its online service, there are two more options on the menus:

- **Share Puzzle Online** gives your puzzle a link that anyone can open and play. Shared puzzles show up under Community in the Online tab.
- **Upload Solution** sends a solution to the puzzle's online board. The server replays the layout to check it, and marks it as verified along with the number of ticks it took. A layout that can't be checked yet is listed as unverified.

The Online tab lets you browse daily, built-in and community puzzles. Other players' solutions stay hidden until you ask to see them, so you can solve a puzzle first and compare afterwards.

## The daily puzzle

The Daily tab has a new puzzle each day. A day's puzzle opens at 10 pm Eastern the evening before and closes at midnight Eastern. Solve it before then and you earn a <span class="star gold">★</span> gold star; solve it after the deadline and the star is <span class="star blue">★</span> blue. Only gold stars count toward your streak, and the tab shows your current and longest streaks.

Daily stars and streaks are saved in your browser. Sign in with your email to carry them across devices. Once a day ends, its puzzle moves into the daily archive in the Online tab, along with everyone's solutions.

:::play Lightyard | Pick a puzzle, place mirrors, press play. The ? button has the full rules. Opens in a new tab. | /lightyard.html
