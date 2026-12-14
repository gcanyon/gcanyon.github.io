---
title: Foldline
date: 2026-12-14
topic: games
dek: Foldline is a puzzle game I made about folding a strip of colored triangles until it matches the front and back goal patterns. It is intended to reflect the difficulty of predicting protein folding.
thumb: /img/foldline-thumb.jpg
---
:::play Foldline | Pick a puzzle and start folding. The Help button has short animated demos of every control. Opens in a new tab. | /foldline.html

Foldline starts with a paper strip made of triangles. Each triangle has a single color front and back. You fold the strip along its creases until the result matches the front and back goal patterns.

It's inspired by the challenge of protein folding: a long chain that has to end up in one particular shape, where every fold changes what the next one can do.

:::video /img/foldline-match.mp4 | /img/foldline-match.jpg | The paper is a strip of triangles; the goals show what the folded stack has to look like.

## How it plays

Click a crease to fold the strip. The default is for the smaller side to fold up and over the larger. Shift-click folds the smaller under. You can also drag from one triangle into its neighbor to specify which side folds over; drag across a folded crease into empty space to unfold it.

:::video /img/foldline-click.mp4 | /img/foldline-click.jpg | Click a crease to fold the smaller side over.

:::video /img/foldline-drag.mp4 | /img/foldline-drag.jpg | Or drag across the crease.

## Two sides

The paper has a back, and both sides have to match. Tap the inset to turn the paper over and work on that face, and use the ⇄ button to swap the two goal images.

:::video /img/foldline-flip.mp4 | /img/foldline-flip.jpg | Turning the paper over.

![The Foldline workspace: goals at the top, the strip in the middle, and the reverse side in the inset.](/img/foldline-workspace.jpg "A new attempt at Across the stack: the strip, both goals, and the back of the paper in the inset.")

## Undo, replay, and step markers

Every move goes into a history you can undo, redo, and replay, including after you win. Choose Folds on the Creases menu, and the board will show numbered markers for each step, with arrows showing which set of triangles moves, and which way, over or under. Turn on Triangle depth to see how many layers are stacked on each triangle.

:::video /img/foldline-history.mp4 | /img/foldline-history.jpg | Undo, redo and replay.

## How it was made

Foldline was created using Claude Code and ChatGPT. 

## The puzzles

Foldline comes with over 200 puzzles in eight groups, starting with a handful of First Folds and climbing through goals of 4 to 10 triangles. You can also build your own in Create mode, and each puzzle keeps your attempts and stars.

![The Solve list, showing the First Folds group.](/img/foldline-solve.jpg "The Solve list.")

Foldline is a single self-contained web page, so there's nothing to install, and what you create is saved in your browser.

:::play Foldline | Pick a puzzle and start folding. The Help button has short animated demos of every control. Opens in a new tab. | /foldline.html
