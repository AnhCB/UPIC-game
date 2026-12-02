# U-pic — HD Campus Map Update

## Run in Visual Studio 2022
1. Extract this folder.
2. Open the folder in Visual Studio 2022 (File → Open → Folder), or open `index.html` in your browser.
3. Keep `index.html`, `style.css`, `script.js`, and the `assets` folder together.
4. The campus illustration is `assets/campus-map-uvic.svg` (real UVic layout, traced from UVic's Nov 2025 campus map). The older `assets/campus-map-hd.png` is no longer used.

The map artwork is a background image. The building labels, clickable hotspots, progress counter, locked/unlocked states, and character remain HTML/CSS/JavaScript elements.

For the most reliable local run, open a terminal in this folder and run `python -m http.server 8000`, then visit http://localhost:8000/index.html.


## Real photo clues

Each puzzle has eight real stock photographs, split into two sets of four. The Swap Pictures button switches between photos 1–4 and photos 5–8; it does not randomly rearrange the same four photos. The answer remains the same, and entered letters are cleared when switching sets. The clue images are real stock photographs loaded from Pexels. An internet connection is required while playing because the photo files are served from Pexels' image CDN. The Pexels License allows free use and does not require attribution; credits are included here as a courtesy.

- Reading (McPherson Library): [Liudmyla Honcharova](https://www.pexels.com/photo/a-person-reading-a-book-beside-a-bookshelf-11954964/), [Mikhail Nilov](https://www.pexels.com/photo/close-up-shot-of-a-person-reading-a-book-9158359/), [Ahmet Polat](https://www.pexels.com/photo/man-reading-a-book-in-a-library-40249095/), [Tima Miroshnichenko](https://www.pexels.com/photo/an-open-book-9572525/)
- Mind (Cornett): [Marlon Schmeiski](https://www.pexels.com/photo/portrait-of-thinking-man-20186029/), [Timur Weber](https://www.pexels.com/photo/woman-sitting-and-thinking-8560800/), [August de Richelieu](https://www.pexels.com/photo/a-man-thinking-7428308/), [Vitaly Gariev](https://www.pexels.com/photo/39842863/)
- Study (Strong): [Yan Krukau](https://www.pexels.com/photo/people-studying-in-library-8199762/), [Tima Miroshnichenko](https://www.pexels.com/photo/students-studying-in-the-library-9572464/), [Polina Tankilevitch](https://www.pexels.com/photo/young-women-studying-together-5234735/), [Tima Miroshnichenko](https://www.pexels.com/photo/student-studying-on-a-table-with-books-6549368/)
- Teach (MacLaurin): [Mikhail Nilov](https://www.pexels.com/photo/a-teacher-teaching-in-the-classroom-8923154/), [Max Fischer](https://www.pexels.com/photo/teacher-teaching-his-students-5212342/), [Max Fischer](https://www.pexels.com/photo/teacher-teaching-his-students-5212337/), [Yan Krukau](https://www.pexels.com/photo/a-teacher-teaching-his-students-8617816/)
- Coding (ECSS): [Mikhail Nilov](https://www.pexels.com/photo/a-person-doing-computer-programming-7988086/), [Mizuno K](https://www.pexels.com/photo/programming-on-all-in-one-computer-12899157/), [Mikhail Fesenko](https://www.pexels.com/photo/man-writing-a-code-on-a-computer-and-laptop-9553905/), [Mikhail Nilov](https://www.pexels.com/photo/a-man-looking-at-a-computer-screen-with-data-6963944/)
- Science (Bob Wright Centre): [RDNE Stock project](https://www.pexels.com/photo/tray-of-forceps-beside-a-microscope-6129892/), [Jonathan Borba](https://www.pexels.com/photo/scientist-in-a-laboratory-15831835/), [Polina Tankilevitch](https://www.pexels.com/photo/scientist-in-laboratory-3735786/), [Pavel Danilyuk](https://www.pexels.com/photo/scientists-in-a-laboratory-8442282/)
- Events (Jamie Cassels Centre): [Jakub Zerdzicki](https://www.pexels.com/photo/capturing-the-moment-at-a-live-event-37805464/), [Caleb Oquendo](https://www.pexels.com/photo/a-person-holding-a-microphone-and-performing-in-front-of-the-audience-7431367/), [Dominika Poláková](https://www.pexels.com/photo/crowd-attending-an-event-19234633/), [Stephen Leonardi](https://www.pexels.com/photo/diverse-crowd-cheering-at-night-event-35120738/)
- Language (Clearihue): [Polina Zimmerman](https://www.pexels.com/photo/photo-of-alphabet-tiles-on-wooden-surface-3747580/), [Alexey Demidov](https://www.pexels.com/photo/smartphone-with-language-app-on-screen-33210883/), [Leeloo The First](https://www.pexels.com/photo/a-cup-of-black-coffee-on-a-notebook-with-notes-of-foreign-language-with-translation-5408919/), [Ling App](https://www.pexels.com/photo/learn-languages-text-on-dice-14814047/)

All selected photo pages were listed as free to use on Pexels when selected. Review the [Pexels License](https://www.pexels.com/license/) for the current terms.


### Additional photo set (photos 5–8)

These are the four additional photos used by the Swap Pictures button in each round:

- Reading (McPherson Library): [Tima Miroshnichenko](https://www.pexels.com/photo/a-man-reading-a-book-in-a-library-6550123/), [miniperde](https://www.pexels.com/photo/people-reading-in-library-15361558/), [Nina Hill](https://www.pexels.com/photo/man-reading-in-library-10803232/), [Tima Miroshnichenko](https://www.pexels.com/photo/an-elderly-man-reading-a-book-at-a-library-9572569/)
- Mind (Cornett): [Pouya Hajiebrahimi](https://www.pexels.com/photo/face-of-thinking-woman-16771324/), [Atahan Demir](https://www.pexels.com/photo/portrait-of-thinking-woman-15169174/), [Vitaly Gorbachev](https://www.pexels.com/photo/portrait-of-thinking-woman-26934508/), [Timur Weber](https://www.pexels.com/photo/portrait-of-a-woman-thinking-8560857/)
- Study (Strong): [Yan Krukau](https://www.pexels.com/photo/students-studying-in-classroom-8197511/), [jessica olivella](https://www.pexels.com/photo/students-collaborating-in-a-classroom-setting-37810244/), [Pavel Danilyuk](https://www.pexels.com/photo/students-on-a-classroom-8423404/), [Yan Krukau](https://www.pexels.com/photo/people-sitting-at-a-classroom-8199160/)
- Teach (MacLaurin): [Mikhail Nilov](https://www.pexels.com/photo/teacher-and-students-having-a-lesson-in-a-classroom-8923076/), [Yan Krukau](https://www.pexels.com/photo/teacher-and-students-in-the-classroom-8617967/), [Mikhail Nilov](https://www.pexels.com/photo/a-teacher-teaching-the-students-in-the-classroom-8923042/), [Max Fischer](https://www.pexels.com/photo/teacher-with-his-students-in-the-classroom-5212335/)
- Coding (ECSS): [Nemuel Sereti](https://www.pexels.com/photo/programming-code-on-laptop-screen-6424590/), [Daniil Komov](https://www.pexels.com/photo/close-up-of-computer-screen-with-code-displayed-34803966/), [Julien BRION](https://www.pexels.com/photo/macbook-pro-102061/), [cottonbro studio](https://www.pexels.com/photo/coding-on-a-laptop-5483075/)
- Science (Bob Wright Centre): [Mikhail Nilov](https://www.pexels.com/photo/scientists-experimenting-in-the-laboratory-9243743/), [Mikhail Nilov](https://www.pexels.com/photo/scientists-experimenting-in-the-laboratory-9243728/), [Mikhail Nilov](https://www.pexels.com/photo/scientists-experimenting-in-the-laboratory-9243745/), [Artem Podrez](https://www.pexels.com/photo/a-scientist-doing-experiment-using-a-microscope-8532849/)
- Events (Jamie Cassels Centre): [Yan Krukau](https://www.pexels.com/photo/a-stage-set-up-ready-for-a-live-performance-9001997/), [Caleb Oquendo](https://www.pexels.com/photo/live-music-concert-with-audience-participation-38756923/), [Maor Attias](https://www.pexels.com/photo/audience-on-concert-5192291/), [Luis Quintero](https://www.pexels.com/photo/crowd-in-the-audience-at-a-concert-13899690/)
- Language (Clearihue): [jessica olivella](https://www.pexels.com/photo/close-up-of-writing-hands-in-classroom-setting-37825335/), [Serena Barbera](https://www.pexels.com/photo/a-kid-writing-on-a-notebook-11958995/), [Vitaly Gariev](https://www.pexels.com/photo/close-up-of-person-writing-in-notebook-30535635/), [Anil Sharma](https://www.pexels.com/photo/child-learning-with-alphabet-letters-hands-on-40282961/)


## Version 14 update

- Replaced Level 2 (MIND) and Level 8 (LANGUAGE) clue sets with custom local vector illustrations. Each level has two distinct four-image sets for the swap-pictures feature.
- Reworked the campus activity toolbar so it sits above the map instead of covering building markers. It now explains Daily Quests, Treasures, and Campus Trivia at a glance and adapts to smaller screens.
- Reduced the map menu dropdown width and constrained its height for laptop and phone screens.
- Added clearer instructions to the daily quest panel, including where to find each task and when trivia unlocks.
- Treasure puzzles now use their matching four illustrated clue cards and visible captions, rather than reusing the main-level photos that did not match the treasure answer.


## Campus discovery upgrade (added after playtest)

- **Grey map:** the campus starts grey; each solved building blooms back into colour. All 8 = "Campus complete" celebration.
- **Free route:** play buildings in any order. "Play next" in the win popup points to the next unsolved building.
- **Campus discovery challenge:** after a building unlocks, the map asks where you'd go for something (e.g. "borrow a book") and highlights 3 buildings (A/B/C) to choose from.
- **Navigation missions:** "Find your next class! You're leaving X and need to reach Y." Tap the destination on the map; a miss gives a compass hint (e.g. "head south-east"), and "Show me" makes the answer glow. Challenges alternate between the two types. First-try answers earn +1 hint.
- **Campus Passport (📘):** a stamp card for each solved building, plus "📍 Found on map" for buildings found in challenges. Tap a card for building info.
- **Trivia for hints (🧠, top bar):** up to 3 hints per hour.
- **Puzzle:** close-guess feedback (letters in the right spot glow green), a "letters placed" counter, and a "Swap pictures" button.
- **Playful voice:** "Even fourth-years get lost sometimes", "One less building to get lost in", and more.
- **Layout:** counters in the top bar so nothing covers the map; bigger map; slim building panel (Play + Building info); win popup fits without scrolling.
- **Files:** `wallet.js`/`wallet.css` (rewards, passport, layout), `discovery.js` (challenges + missions). `script.js` has a small `window.UPic` API and events (`upic:unlock`, `upic:maprender`, `upic:reset`).


## Alpha playtest fixes

Changes made from the alpha playtest report:

- **Levels go clockwise (1–8) around the map,** starting at McPherson Library. After each level, the guide walks to the next unsolved building. (Old saved progress is reset, because the level numbers changed.)
- **"View in map" just shows the map.** The automatic map quiz is off (`AUTO_CHALLENGES` in `discovery.js`).
- **Trivia is about the building you just unlocked.** The 🧠 button in the top bar pulses when a question is waiting. The answer is in that building's information ("Read the building info first" opens it). Correct answers give +1 bonus hint, up to 5, so trivia stays worth doing even when regular hints are full.
- **First-time map tour:** after Level 1, the win popup sends players to the map once, and three tips explain building info, trivia and the next level. Shown once; reset with "Reset map progress".
- **Laptop keyboard:** players can type letters on their physical keyboard. Backspace removes the last letter.
- **Variety and difficulty:** each puzzle (and each "Swap pictures") draws a random mix of that building's photos, always including the real building photo. Later levels add more decoy letters (10 tiles at Level 1 up to 18 at Level 8).
- **Coins and avatar shop (`rewards.js`):** players earn 🪙 10 coins per solved puzzle and 5 per building trivia answer (each paid once). The 🪙 button in the top bar opens a shop with four avatars that walk the map: First-year student (free), Campus bunny (20), Late-night raccoon (40), Legendary graduate (60). The full game pays exactly 120 coins, enough for all of them. Purchases are saved in the browser and cleared by "Reset map progress".
- **More varied clue photos:** in the six photo-based puzzles, 2–3 repetitive photos were replaced with indirect clues (Pexels, free licence): glasses on a book and bookmarks for *reading*; highlighters and sticky notes for *study*; a chalkboard and apples for *teach*; glowing keyboards for *coding*; telescopes for *science* (fits Bob Wright's astronomy); and balloons and confetti for *events*, which also hint that the answer is plural.
- **Not done yet:** redrawing the map to match UVic's real layout.


## Step 3 — real UVic map
- New map `campus-map-uvic-v2.png` (drawn as `campus-map-uvic.svg`, saved as PNG so every browser shows it; main folder; falls back to `assets/campus-map-hd.png` if missing): Ring Road, The Quad, Petch Fountain, walkways, Finnerty Gardens, Cunningham Woods, Mystic Vale, residences and parking, drawn from UVic's official campus map.
- The 8 level buildings sit in their real spots (each with its own roof colour); clickable spots and labels were moved to match.
- Level order is unchanged (it already followed the real clockwise route from McPherson).

## Step 4 — playtest follow-ups (Evi)
- **Rotating answers:** each building has 4 words that fit its pictures (e.g. McPherson: reading / books / library / pages). A different word is picked each time a level is played, so knowing last time's answer doesn't give it away. Any word from the building's list that fills the slots is accepted.
- **Trivia checkpoints:** after levels 2, 4, 6 and 8 a 2-question checkpoint opens automatically for the two buildings just unlocked. The next level waits until it's answered (wrong answers can retry; "Read the building info first" still works). Each correct answer: +1 hint, +5 coins.
- **Top bar:** 4 pills that each connect to play: 📘 Passport (buildings unlocked) · 🧠 Trivia (countdown to next checkpoint) · 💡 hints you can use · 🪙 coins / avatar shop. Removed the duplicate "buildings" pill and "hints found" (stuck at 0/8 because discovery challenges are off).

## Updated Pexels photo clues — December 2026

The following clue sets now use updated Pexels photo IDs in `script.js`. Each building still has eight clues split into two groups of four. The Pexels photo pages below are the selected references; the game loads the corresponding images from the Pexels image CDN, so an internet connection is required. Pexels labels these pages as free to use; check the current [Pexels License](https://www.pexels.com/license/) before submission.

- **Level 1 — READING (McPherson Library):** [newspaper and tea set](https://www.pexels.com/photo/tea-set-and-newspaper-placed-on-round-table-near-comfortable-chair-3837409/), [newspaper on bench](https://www.pexels.com/photo/newspaper-on-bench-20646145/), [newspaper on table](https://www.pexels.com/photo/newspaper-on-brown-wooden-round-table-11364195/), [coffee, newspaper and notebook](https://www.pexels.com/photo/top-view-of-coffee-cup-on-wooden-table-with-newspaper-31851157/), [person reading newspaper](https://www.pexels.com/photo/a-woman-in-a-long-coat-reading-a-newspaper-15166918/), [hand pointing at a book](https://www.pexels.com/photo/a-person-s-hand-pointing-at-a-book-9490406/), [reader in library](https://www.pexels.com/photo/woman-wearing-eyeglasses-and-holding-book-in-library-6609350/), [book and glasses](https://www.pexels.com/photo/a-woman-wearing-eyeglasses-reading-a-book-6549591/).
- **Level 2 — LABORATORY (Bob Wright Centre):** [petri dish under microscope](https://www.pexels.com/photo/scientist-putting-petri-dish-under-microscope-3912365/), [lab equipment close-up](https://www.pexels.com/photo/close-up-shot-of-a-person-experimenting-in-the-lab-8392582/), [scientist using microscope](https://www.pexels.com/photo/man-using-a-microscope-inside-the-laboratory-4033020/), [microscope close-up](https://www.pexels.com/photo/close-up-shot-of-a-scientist-using-a-microscope-4031655/), [beaker and dropper](https://www.pexels.com/photo/beaker-with-water-and-dropper-8392533/), [pipette and petri dish](https://www.pexels.com/photo/a-person-using-a-pipette-on-a-petri-dish-in-a-lab-8539895/), [petri dishes and samples](https://www.pexels.com/photo/laboratory-equipment-and-petri-dish-10187649/), [bacterial colonies](https://www.pexels.com/photo/bacterial-colonies-shown-under-a-light-19728525/).
- **Level 3 — TECHNOLOGY (ECSS):** [motherboard components](https://www.pexels.com/photo/close-up-of-computer-motherboard-components-28675583/), [fiber-optic device](https://www.pexels.com/photo/blue-coated-wire-2420212/), [server cables](https://www.pexels.com/photo/cables-connected-on-server-2881229/), [electronic cables](https://www.pexels.com/photo/cables-of-electronic-devices-12266915/), [fiber-optic connections](https://www.pexels.com/photo/fiber-optic-device-with-many-connected-cables-4373998/), [plugged cables](https://www.pexels.com/photo/close-up-photo-of-plugged-cables-1624895/), [Ethernet server rack](https://www.pexels.com/photo/ethernet-cables-plugged-on-a-server-rack-1054397/), [optical network switch](https://www.pexels.com/photo/modern-fiber-optic-device-with-colorful-plastic-connectors-4280702/).
- **Level 4 — EDUCATION (MacLaurin Building):** six project-owner supplied photographs remain local in `assets/clues/education-1.webp` through `education-6.webp`; the additional Pexels image is [a person holding a diploma](https://www.pexels.com/photo/a-person-holding-a-diploma-12752023/), and the eighth clue remains the local globe illustration `assets/clues/education-8.svg`.
- **Level 5 — PSYCHOLOGY (Cornett Building):** [brain model](https://www.pexels.com/photo/monochrome-photo-of-a-brain-6192331/), [portrait optical illusion](https://www.pexels.com/photo/playful-portrait-of-man-indoors-with-optical-illusion-36781260/), [checkerboard illusion](https://www.pexels.com/photo/abstract-black-and-white-checkerboard-pattern-38718301/), [illusion room](https://www.pexels.com/photo/person-in-optical-illusion-room-with-mannequins-28492923/), [face-covering emotional portrait](https://www.pexels.com/photo/gray-scale-photo-of-man-covering-face-with-his-hands-3601097/), [thoughtful portrait](https://www.pexels.com/photo/portrait-of-a-man-sitting-and-thinking-15022164/), [visual representation of thoughts](https://www.pexels.com/photo/an-illustration-of-a-person-s-mind-8378740/), [checkerboard tunnel](https://www.pexels.com/photo/a-couple-standing-together-in-a-checkerboard-projection-6491957/).
- **Level 6 — AUDITORIUM (David Strong Building):** [empty theatre seats](https://www.pexels.com/photo/rows-of-empty-seats-22863010/), [cinema hall](https://www.pexels.com/photo/photo-of-a-cinema-hall-14746411/), [speaker at indoor event](https://www.pexels.com/photo/professional-speaker-at-indoor-event-34774345/), [presentation in auditorium](https://www.pexels.com/photo/woman-giving-presentation-in-modern-auditorium-29708283/), [conference microphone setup](https://www.pexels.com/photo/elegant-conference-room-with-microphone-setup-32649676/), [performer facing seats](https://www.pexels.com/photo/young-man-preparing-for-performance-on-stage-34753438/), [classroom presentation space](https://www.pexels.com/photo/students-in-classroom-8197511/), [stage prepared for performance](https://www.pexels.com/photo/a-stage-set-up-ready-for-a-live-performance-9001997/).
- **Level 7 — INFORMATION (Jamie Cassels Centre):** [forms and stationery](https://www.pexels.com/photo/close-up-shot-of-documents-6928997/), [person completing a document](https://www.pexels.com/photo/person-writing-on-paper-on-a-clipboard-6170191/), [people signing paperwork](https://www.pexels.com/photo/people-doing-paperwork-at-a-desk-8152735/), [professional organizing records](https://www.pexels.com/photo/close-up-shot-of-a-person-holding-a-paperwork-beside-a-pen-6077600/), [filed documents](https://www.pexels.com/photo/close-up-photo-of-file-of-papers-8382613/), [planner and organized papers](https://www.pexels.com/photo/close-up-view-of-planner-on-desk-10341112/), [staff explaining a brochure](https://www.pexels.com/photo/a-woman-explaining-the-contents-of-the-brochure-6812443/), [people reviewing a brochure](https://www.pexels.com/photo/coworkers-discussing-about-the-brochure-information-7180485/).
- **Level 8 — HUMANITIES (Clearihue Building):** [antique manuscript in museum](https://www.pexels.com/photo/antique-manuscript-display-in-dimly-lit-museum-29182967/), [classical marble sculptures](https://www.pexels.com/photo/classical-marble-sculptures-in-art-museum-29684715/), [abstract museum sculpture](https://www.pexels.com/photo/photo-of-a-sculpture-13025638/), [marble statue](https://www.pexels.com/photo/photo-of-a-marble-statue-3143922/), [historical artwork in museum](https://www.pexels.com/photo/museum-exhibit-with-historical-artwork-in-istanbul-35870233/), [ancient papyrus](https://www.pexels.com/photo/close-up-of-historic-antique-papyrus-in-museum-15850552/), [old book and manuscript](https://www.pexels.com/photo/close-up-photo-of-an-old-book-12526392/), [historic museum sculpture](https://www.pexels.com/photo/queen-victoria-statue-in-victoria-memorial-museum-in-kolkata-19109591/).

Note: Level 7's clues are deliberately broad, but a few are less directly tied to the word INFORMATION than the other sets. Review those eight images in the game and swap out any that feel too ambiguous. The photo page links are included so the source can be checked and credited if your course requires it.

## Version 14 update

- Replaced Level 2 (MIND) and Level 8 (LANGUAGE) clue sets with custom local vector illustrations. Each level has two distinct four-image sets for the swap-pictures feature.
- Reworked the campus activity toolbar so it sits above the map instead of covering building markers. It now explains Daily Quests, Treasures, and Campus Trivia at a glance and adapts to smaller screens.
- Reduced the map menu dropdown width and constrained its height for laptop and phone screens.
- Added clearer instructions to the daily quest panel, including where to find each task and when trivia unlocks.
- Treasure puzzles now use their matching four illustrated clue cards and visible captions, rather than reusing the main-level photos that did not match the treasure answer.


## Campus Wallet + grey map (added)

- **Grey map:** the campus starts in greyscale. Each building you unlock blooms back into colour; unlock all 8 and the whole map turns colour with a "Campus complete" celebration.
- **Campus Wallet:** every solved level adds a collectible map-piece card (cropped from the campus art) to the wallet. Open it from the 👛 button above the map or from the ⋯ menu. Tap a collected card to read that building's info. Locked pieces show blurred and grey.
- **Celebration:** solving a puzzle plays a short fanfare, fires confetti, and deals the new card into the win popup. Back on the map, the card flies into the wallet before the building colours in. Sounds follow the existing Settings · Audio toggle; animations are skipped for players with "reduce motion" turned on.
- **Files:** new `wallet.js` and `wallet.css`. `script.js` only gained a small `window.UPic` API and three events (`upic:unlock`, `upic:maprender`, `upic:reset`); `index.html` loads the two new files.

## UPIC revision notes (December 2026)
- Added physical keyboard input for the puzzle: only letters present in the randomized on-screen tile set are accepted; Backspace removes the latest unhinted letter.
- Changed the post-puzzle map action to return to the map and guide the avatar to the building just completed.
- Added a brief visual highlight to the campus trivia controls after returning from a completed puzzle.
- After the first completed level, the player is directed to the map and shown a short introduction to map activities before continuing.

Further planned work: confirm and implement the clockwise 1–8 building order, expand building-specific trivia guidance, add avatar purchases with trivia-earned coins, and curate less-obvious but fair image clue sets.
## Level order

The eight puzzle levels follow this order: 1) McPherson Library, 2) Bob Wright Centre, 3) Engineering & Computer Science (ECSS), 4) MacLaurin Building, 5) Cornett Building, 6) David Strong Building, 7) Jamie Cassels Centre, and 8) Clearihue Building.


## Level 4 image update — EDUCATION

- Updated MacLaurin Building's puzzle answer from `TEACH` to `EDUCATION`.
- Replaced the previous highly repetitive teacher-focused clue set with eight varied clues: six photographs supplied by the project owner, one Pexels graduation-cap/diploma photograph, and one original globe illustration.
- The eight images are displayed as two sets of four by the existing clue-set switching logic.
- Captions describe the image without directly giving away the answer.
- User-provided photographs are included locally in `assets/clues/education-1.webp` through `education-6.webp`.
- Pexels photo: [Close-Up Shot of a Person Holding a Diploma](https://www.pexels.com/photo/close-up-shot-of-a-person-holding-a-diploma-12752023/). Listed as free on its Pexels photo page. The game loads this image from Pexels, so an internet connection is needed.
- The globe illustration (`education-8.svg`) was created for this game.


## Final puzzle answer sequence

The current puzzle answers follow the agreed clockwise level order:

1. McPherson Library — READING
2. Bob Wright Centre — LABORATORY
3. Engineering & Computer Science (ECSS) — TECHNOLOGY
4. MacLaurin Building — EDUCATION
5. Cornett Building — PSYCHOLOGY
6. David Strong Building — AUDITORIUM
7. Jamie Cassels Centre — INFORMATION
8. Clearihue Building — HUMANITIES

The answer and clue captions have been updated together. Existing clue image sources are retained where possible; the clue set should still be visually reviewed in-browser before final submission to ensure every photograph matches its updated caption and intended answer.


## December 2026 gameplay and information-panel updates

- Added the three supplied campus-life photographs to each unlocked Building Information panel.
- Building Information now includes a responsive Campus Life photo gallery with captions.
- Campus trivia is optional: it no longer interrupts puzzle completion or blocks the next level.
- Optional trivia remains tied to unlocked buildings and rewards the player when answered correctly.
- The map trivia launchers pulse when unanswered trivia is available.
- Completing all eight buildings immediately reveals the full-colour map and a congratulations banner.
- The updated first-map tour uses a new completion key so the revised guide is shown once after the first level.

- Added a dedicated **Play Trivia** button to the level-complete popup. It returns to the map and opens the newly unlocked building's optional trivia; **Play next level** remains available separately.
