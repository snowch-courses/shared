# The player

The player shows a course: pages, choices, sound, progress and offline saving. It belongs here. A course has only its own content.

## Where it is today

Two courses each have a copy, and the copies have grown apart. A comparison on 24 December 2026:

| Part | State |
| --- | --- |
| Offline tests, playback test, sound encoding, hosted-site check | The same in both |
| Fonts and their licences | The same in both |
| Offline worker | The same but for one fix: only one copy sends its messages to its own course's pages and no others |
| Offline panel | Small differences in its words and buttons |
| Build | About 20 lines differ |
| Page template | About 125 lines differ. Course text and player code are mixed in one file |
| Pictures | Different in each course, as they should be |

## What to make

1. Compare the copies line by line. For each difference, decide which one is better for the learner.
2. Take the course's own text out of the template. Name, headline, colours, the home page and the address of the series come from the course's data.
3. Keep each course's names for saved answers and offline files its own. The offline files are already named by the course's address. The name for the answers is typed into each template, and must come from the course's data. All courses of this organisation share one web address, so one course must never delete or read what another has saved.
4. Put the player here with its tests, the fonts and all notices.

## How a course takes it in

The course keeps a copy of the player's files, and one line that names the commit here. A script copies them in, and a test fails when a file was changed by hand. A new version comes by pull request in the course. So a change here never changes a live course by itself.

## Tests that every version passes

- Every page of the course opens at 320, 390 and 820 px, with no sideways scrolling and no cut words.
- The whole course works by keyboard.
- Sound: play, pause, go back, and the next page.
- Save, end the connection, open every page and play every recording.
- An update keeps the answers.
- Two courses on one web address leave each other's answers and files alone.
