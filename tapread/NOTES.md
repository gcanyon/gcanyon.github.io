# Tap & Read: working notes

Notes for picking up development. User-facing docs are in README.md.

## Goals
- A real early-reading resource. American English only, and the app doesn't call that out.
- A calling card for 0-1 AI/technical PM work, aimed at the founder of Bloomy Learning. It's not a product or acquisition pitch.
- Ship with 5–10 stories per level. Chapter books are the exception, since personal preference matters more there.

## Workflow
- `index.html` is the whole app (~288 KB). Edit it directly; there's no build step.
- Claude writes files into this repo through the desktop link. Geoff runs git himself: `git add`, `git commit`, `git push`.
- Testing: Playwright (headless Chromium) on a local copy, plus real-device checks in the desktop app's browser pane.
- Live at geoffcanyon.com/tapread.

## Architecture
- **Storage:** IndexedDB stores `kv`, `readers`, `stories`, `events` (indexed by reader), `words` (indexed by reader), `audio`.
- **Voices:**
  - Web Speech API by default.
  - Kokoro-82M via kokoro-js 1.2.1 in a module worker. WebGPU must run in **fp32**; fp16 gave garbled audio. The CPU fallback is q8.
  - PocketTTS in a classic worker, with parent voice cloning. Model files are cached in Cache Storage (`tapread-pocket-v1`) because Hugging Face's signed redirects defeat the HTTP cache.
- **Playback:** one HTMLAudioElement playing WAV blobs, with an unlock step and a fallback to the device voice. This is needed because Safari gesture rules and the iOS silent switch blocked Web Audio. A **150 ms lead-in** (`LEAD`) is added to every clip so word starts don't get cut off.
- **Whistle speech recognition:** vendored cactus-needle 0.3.0.
  - Runs a pitch-shift ensemble at [1, 0.9, 0.8, 0.72] with a "close" verdict.
  - Read-aloud takes the union across the ensemble runs.
  - The Speech lab has a "Compare methods" tool.
  - Safari needs the `play-and-record` audio session while recording.
- **Page turns:** StPageFlip 2.0.7, vendored. Workarounds:
  - Portrait mode is forced with `minWidth = ceil(w/2)+1`.
  - A MutationObserver adds `sp-back` to clone pages so the backs of turning pages are blank.
  - `flipBack()` works around flipPrev doing nothing in portrait mode.
  - Taps are delegated from `#board`.
  - `.page-inner` is a flex column so page numbers sit at the bottom.
- **Chapter-book layout (Level 11, `TOP_LEVEL`):** books are laid out with a hidden measuring element (`flowPages`) and split at word boundaries. Progress is stored as a word offset.
- **UI:** skeuomorphic: a bookcase, cloth books, bookends per level, an open hardcover on a table. The headphones icon is `HP_ICON` / `.hp-btn`.

## Levels
- **Shown as Level 1–11** with colors and no grade or age. The internal band is the level minus 1. The scheme changed from 8 levels to 11 on Nov 15, 2026 (`LEVEL_SCHEME` 3).
  - Defined in `leveling/scope.js` and in `LEVELS` in index.html. Keep the two in sync. `TOP_LEVEL` (11) is chapter books.
  - The sequence: 1 First sounds · 2 Short a and i · 3 All short vowels · 4 Digraphs · 5 Blends · 6 Silent e · 7 Vowel teams · 8 R-controlled vowels · 9 More vowel sounds · 10 Big words · 11 Chapter books.
  - Pairs 4/5, 6/7 and 8/9 share length limits. The split came from a review of the 8-level scheme: old Level 4 mixed digraphs with blends, old 5 mixed silent e with vowel teams, and old 6 mixed r-controlled vowels with everything else.
  - Migration: stories with a manual level and readers' starting levels are mapped old→new (`SCHEME2_TO_3`: 1→1, 2→2, 3→3, 4→5, 5→7, 6→9, 7→10, 8→11); scored stories are rescored. Backups are migrated on restore.
- **Word levels:** each word is checked for decodability against the CMU dictionary using the phonics scope, plus Dolch sight words by band. The results are precomputed in `vendor/levels/wordlevels.json` (built by `leveling/build-wordlevels.js`).
  - Rules in `leveling.js`: blends at `BLEND_BAND` (digraphs and doubled letters count as one consonant, so `ship` isn't a blend but `shr-` is); a vowel + r before a consonant or the end is r-controlled; a weak vowel in a closed later syllable (rab-bit) from Level 7, schwa anywhere from Level 9.
  - Endings (`ENDINGS` in scope.js) carry two levels: base unchanged (jumping 5, jumped 6) and base doubled or e dropped (hopping, taking: 7).
  - Stems and compounds must match the dictionary pronunciation, so kitten isn't kit + ten and baked isn't "bak" + ed.
- **Story score:** the lowest level that passes all four tests:
  - known-word floor (80%; 75% at Level 10)
  - new tricky words per page (1, 1.5, 2, 2.5, 2.5, 3, 3, 4, 4, 6)
  - words per page at the 90th percentile (10, 18, 25, 35, 35, 55, 55, 85, 85, 160)
  - words per sentence at the 90th percentile (8, 8, 8, 9, 9, 11, 11, 13, 13, 17)
  - The 90th percentile is nearest-rank, `sorted[ceil(0.9·n)]` counting from 1, so a 10-page book can have one page over the cap. (Before Nov 15 it took the longest page in books of 10 pages or fewer.)
- **Built-in story levels** (rescored Nov 15): Cap 1, Big Pig 2, Bug 3, Up Up Up 7, Tortoise 7, Fox 8, Pip 10. "Up, Up, Up!" lands at 7 because balloon, says, goes and house repeat and pull it under the 80% floor at Level 5.
- **Writing for a level:** give each story one focus pattern from its level. Introduce sight words a few per story rather than all at once (especially at Level 1). Tap help is the safety net, so the tricky-word budget allows a few out-of-level words.
- **Reader level:** the share of words read without a tap over the last 60 days, ignoring pages that were read aloud to the child.
  - Comfortable: the highest level read at ≥95%.
  - Drops one level after two readings below 88%.
  - Next step: comfortable + 1.
- **Story format:** `# Title`, `@names`, `@author`, `@pic`, with `---` page breaks.
  - `@level` makes the level **manual** and skips scoring.
  - Paste several stories separated by `=== next story ===`.
  - Stories export in the same format. Exports from before Nov 15 carry old `@level` numbers, which are read as the new scheme.
- **Scoring drafts:** `node leveling/score-drafts.js drafts.txt`. It uses `@target N` and needs the CMU dictionary at `leveling/deps/cmudict/data/cmudict.dict`.

## Open threads (as of Nov 15, 2026)
1. **Story library:** the target is 5–10 per level. There are 7 built-ins now, at Levels 1, 2, 3, 7, 7, 8 and 10; Levels 4, 5, 6 and 9 are empty.
   - Someone wrote an alternative "Bug Gets on the Bus." It scores Level 5, not 3. The Level 3 requirements and critique are in a Claude doc: https://claude.ai/artifact/ER5CPcCCTP3QCjryG9kYnB
   - Option: keep it as a Level 5 book and have a Level 3 version of the same story written.
   - **Classic candidates (Nov 15):** 94 short stories and 17 chapter books from Project Gutenberg, in `library/candidates/` (one .txt per story in paste format, by level). `library/candidates/REVIEW.md` lists each with its phonics-fit level, the app's own score as written, what it misses, content notes and spelling changes; `candidates.csv` has the same data. None are in the app yet: pick the keepers, then bundle them.
   - Sources: Project Gutenberg only. LOC refused automated requests (its 24 books overlap Gutenberg's anyway), UFDC is a JavaScript site of page scans, and childrensbooksonline.org's terms limit its text to personal use, so it was used only as a title list.
   - Level 1 has no classic candidates (1880–1920 primers teach whole words) and Level 2 has one, so those levels need new writing.
2. **Focus labels for parents:** built Oct 26. `focus` is in `LEVELS` (index.html and scope.js), and `levelLabel(n)` returns "Level 3 · All short vowels". It's used on the Progress pill, the next-level line, the Starting level dropdown and the Library level dropdowns. Kids' screens (bookends, book labels) still show only the number. The `about` copy says "Focuses on…", not "teaches".
   - The `levelNotes` headline uses `levelPhrase(n)`, "Level 5 (blends)". The per-book notes still use bare numbers.
5. **Library shelves:** a "📖 Recent books" shelf sits above "Picked for you". It holds every book in progress (latest first), then the last three finished. It replaced the "Keep reading" button. Picked for you now shows only books not started yet.
3. **Chapter books:** present Level 11 as "Chapter books," not as another rung on the ladder.
   - Plan: a bundled shelf of 10–20 public-domain American books, cleaned up and checked by hand (Baum's Oz, Thornton Burgess, Uncle Wiggily).
   - Plus a search-and-import in the parent area. To check: whether Gutendex allows browser fetches.
   - EPUB/TXT import already exists and strips Gutenberg boilerplate. Imports should be scored, not assumed to be Level 11.
   - Still needed: a table of contents and "continue from chapter X."
4. Skipped from the last round: item 11, at Geoff's request.
6. **Story previews (future):** a "words in this story" warm-up before reading — show and say each word outside the reader's level, reusing the word games. It would make the tricky-word budget principled. Not built; tap help stays the safety net.
7. **Test with children:** have a child read a fresh word or sentence with the level's pattern before audio plays; use the results to tune the 80% floor, tricky budget and length limits.
