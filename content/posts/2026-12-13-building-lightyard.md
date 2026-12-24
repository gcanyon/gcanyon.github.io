---
title: Building Lightyard
date: 2026-12-13
topic: ai
also: coding
dek: One prompt, a lot of iterations, two AIs, and a small server. How Lightyard grew from a one-shot prototype into a game with verified leaderboards and a puzzle of the day.
hero: /img/building-lightyard-splash.jpg
thumb: /img/building-lightyard-splash.jpg
---
:::play Lightyard | Pick a puzzle, place mirrors, press play. The ? button has the full rules. Opens in a new tab. | /lightyard.html

I [announced Lightyard](/posts/introducing-lightyard/) a while ago with a short post about what it is. This is the longer story of how it was built, from the first prompt through the iterations, the switch from Claude to ChatGPT, and the server I added later. One problem along the way ate a surprising amount of time.

:::video /img/lightyard.mp4 | /img/lightyard-board.png | A puzzle being solved: packets of light run from the emitters to the receivers.

## One prompt

Lightyard started as a [single prompt](/prompts/lightyard-first-prompt.txt) to Claude. I wrote 25 numbered requirements for a game like [Trainyard](https://trainyard.ca), an iPhone puzzle game that I and my co-workers at Answers enjoyed about fifteen years ago. I used packets of light in place of trains, with the idea that setting up mirrors and prisms might make for more interesting gameplay than laying tracks. The prompt covered grid sizes, the seven colors and how they blend, emitters and receivers, mirrors, crystals, prisms, solutions you can save and clone, and a mode for creating your own puzzles. I wrote it as a spec because I wanted to see how far a spec alone would get.

It got remarkably far. The first response was a playable game with design mode and play mode. Nearly everything has been rebuilt or reworked since, but the bones are the same. Colors are bitmasks, with red as 1, green as 2, and blue as 4. Mixing red and green is a bitwise OR that gives you 3, yellow. All seven colors fit in three bits. The whole game still fits in one HTML file.

## Iterating

The rest of the work happened one request at a time. I played, thought of improvements, and described them. The first Claude conversation ran about forty rounds of that, covering puzzle sets and solution lists, import and export, prisms that rotate through a programmed sequence, transformers that step a color along the spectrum, colored crystals that filter light, and a strict mode that fails a run when the packet count changes.

Each round ended with Claude running its changes against a headless copy of the game. It replayed hundreds of randomly generated boards using a seeded random number generator, so a failure could be reproduced on exactly the same board. The habit of testing the real engine on a pile of boards ended up mattering a great deal when I needed to run the game on a server.

I've now made roughly two hundred changes to Lightyard from the first prototype to the most recent build.

## The tick problem

Most Lightyard packets travel one square per tick. The engine advances the game in whole ticks, while the animation shows packets moving between squares. Crystals slow packets to half speed, and a packet leaving the board or hitting the wrong receiver can visibly fail at the edge of a square. A forbidden merge should be recognizable just before two packets touch. A forbidden split is easier to understand just after the split.

![A Lightyard puzzle mid-run, with colored packets between the emitters and receivers](/img/building-lightyard-puzzle.jpg "A run in progress, four ticks in.")

I wanted each failure frozen in the act. A packet that falls off the board should sit on the edge. Two packets that shouldn't merge should stop just short of merging. I tried specifying where the animation should freeze for each case.

- leaving the board at the start of the tick
- hitting an emitter, a black crystal, or the wrong receiver 0.05 of the way through
- a bad merge in a prism 0.45 of the way through
- a bad split 0.55 of the way through

Claude's first attempt put the failed packets back on the board as ghosts with a dashed red ring. The next stopped the run early. The one after that was a full rewind. It took a snapshot at the start of every tick, ran the tick, then restored the snapshot on failure and drew every packet partway through its motion. Each version fixed what I'd complained about and broke something else. The packets I hadn't mentioned kept jumping ahead to their next square or stopping too early.

## Moving to ChatGPT

I took the game to ChatGPT for a fresh perspective. I described the problem and what I wanted, and it went away to think for almost half an hour.

The game you can play today marks each failed packet where it fails and lets the rest of the run play out. Receivers that can still complete their sequences do. Receivers that reject a packet turn red, and the first failure gets an explanation below the playback controls. The simulation records that the run failed even if subsequent packets finish their routes. That means I can see two independent routing mistakes in one run and decide which one to fix first.

Since then I've worked on Lightyard in ChatGPT, mostly out of inertia. I use Claude for other projects and mix and match between the two.

## What it is now

The development file as I write this is build 122, version 1.4.23:

- one HTML file, about 10,800 lines and 620 KiB, with the styles and scripts inline
- plain JavaScript with no client build step
- 153 built-in puzzles in the game as distributed, plus the puzzle of the day and any puzzles you create
- mirrors, half-mirrors, prisms, crystals, transformers, and optional strict and no-interaction rules per puzzle
- local browser storage with JSON import and export for puzzles and solutions

The game builds its own distribution file. **Save as Web App** takes the HTML and embeds the selected puzzle sets as JSON, along with the target counts for puzzles that have them. It leaves my saved attempts out of the file, so I can send it to a friend without giving away the answers. The distributed builds use the same browser storage keys, so a new version at the same web origin can pick up existing saves.

## Adding a server

For a long time Lightyard was entirely local. I wanted to let people share puzzles and compare solutions. If the game reports “solved in 12 ticks with 4 pieces,” anyone can open the browser console and change those numbers.

The server needs the layout as well as the result. It loads its stored copy of the puzzle, checks that the submitted pieces and positions are legal, counts the pieces, and replays the layout to determine whether it solves the puzzle and how many ticks it takes.

Doing that means the server needs the game's own rules. Claude wrote an extraction script that starts with the simulation and validation functions, follows their JavaScript dependencies, and copies those declarations out of the HTML. It stubs out the hooks that touch the page, like sound and drawing. The extracted copy is about 1,400 lines. It carries a rules version, so the server can tell whether a stored result was checked under the rules it's running now.

I ran 303 recorded layouts through the browser game and the server's copy. Of those, 299 matched exactly. The other four were invalid uploads that the server correctly rejected. All 180 recorded solves reproduced their tick counts.

## Cloudflare, and the free plan

I chose Cloudflare Workers with its D1 database. Workers run JavaScript, which made it straightforward to reuse the browser's engine. Supabase was the main alternative I considered. It looked easier to start with, but I found Cloudflare a better fit for the checking step.

Cloudflare's free plan gives each HTTP request 10 milliseconds of CPU time. Time spent waiting for the database or network doesn't count toward that budget. In my testing, one puzzle stood out. It takes what amounts to a drilling machine to tunnel through crystals, runs for several thousand ticks, and timed out during verification. [Cloudflare Workers limits](https://developers.cloudflare.com/workers/platform/limits/#cpu-time)

I split the upload and check into two requests. The first saves the layout as unverified. The second tries to replay it. If the Worker runs out of time, the layout is still there for others to try. A completed check can mark a layout solved or failed, and only a solve verified under the current rules qualifies for a record.

I made a few decisions along the way:

- **Sharing is optional.** The congratulations screen offers to upload your solution. You can also opt in to sharing future daily solutions automatically.
- **Players start with a generated public name** like “Amber Shimmer 7.” A custom name goes through a profanity filter.
- **Identical layouts count once per puzzle.** The server normalizes a layout before hashing it. When several accounts find it, the board shows one entry with “also found by N others.”
- **The solution list has several sort orders.** You can sort by fewest pieces, fewest ticks, most ticks, first, or most recent. For the piece and tick rankings, ties go to the other stat, then to whoever got there first.
- **Abuse limits live in the database.** There are limits on requests per network, solution submissions and puzzle shares per player, and the size of a request.

The server has its own database migrations and tests. The tests replay solutions, exercise the database code, and drive the game in a simulated browser.

## Accounts

The daily puzzle gave me a reason to add accounts. A streak works locally, but an account lets you carry it to another device or recover it if you clear your browser data. I chose Supabase Auth to handle email verification, password resets, and sessions. Resend delivers the six-digit codes. For account-specific requests, the Worker validates the player's session with Supabase. The player's daily history lives in D1.

There is a trade-off for a small game. Supabase can pause a free project after a period of low database activity. That puts account features at the mercy of a service that may see light use. [Supabase free project pausing](https://supabase.com/docs/guides/platform/free-project-pausing)

You can play any released daily puzzle as a guest. Your stars and streaks are kept in your browser, and you can sync them when you sign in. Leaderboard uploads require an account.

## The puzzle of the day

I'm a big fan of the [New York Times Crossword](https://www.nytimes.com/crosswords/game/daily/), so I gave Lightyard a daily puzzle. Each one opens at 10 p.m. Eastern the evening before and has an on-time deadline at midnight Eastern at the end of its day. You get a gold star before that deadline and a blue star if you solve it later. Gold stars count toward streaks. The server compares its own clock to the puzzle's release and deadline whenever someone asks, so there's no scheduled job to open or close a puzzle.

I schedule puzzles a month at a time from an admin view. Changes stay in a local draft in my browser until I publish them. A full publish applies as one database batch, and releasing a puzzle locks its design so it stays the same for everyone playing it.

That lock uncovered a problem. A change I made locally could still be in the draft when the puzzle opened. Then the server would reject the whole batch, including edits to other puzzles that were still weeks away. I added a way to publish the current puzzle on its own, and another to publish everything the server can accept and reload the published schedule. Related changes like swapping two dates are sent together, and if anything is skipped I can download a copy of the original draft.

Before a daily goes out, I test it and save my solutions in the admin view. The fewest pieces and the fewest ticks among those solutions become the targets for that day. They can come from two different layouts. When you solve the puzzle, the congratulations screen tells you whether you matched or beat each target.

Past dailies also appear under Online Puzzles, with layouts from players who chose to share them. The Online entry and its solutions become visible after the on-time deadline, so an answer doesn't show up there during the daily. The admin view shows how many signed-in accounts and guest browsers opened and finished each one.

## Takeaways

A detailed prompt got me to a playable game in one response. Playing the game showed me where the spec fell short. I spent a lot of time describing exactly where a failed run should freeze, when what I really wanted was to see what had gone wrong. Once the game was online, the questions were different again. What should a leaderboard do with a layout it can't verify? What happens to next month's edits if today's puzzle locks before I hit Publish?

The part of the early work that carried through was replaying boards. It gave me a way to tell whether the engine still behaved the same after a change, and later whether a second copy of it on a server could reproduce the same solve.

Come and try today's puzzle.

:::play Lightyard | Pick a puzzle, place mirrors, press play. The ? button has the full rules. Opens in a new tab. | /lightyard.html
