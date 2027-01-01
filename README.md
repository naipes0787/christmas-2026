# Christmas 2026: make your own HTML games

This repository gives you an easy way to create browser games with AI, without knowing how to program. It also includes the games made for a family Christmas party, so you can see what is possible.

- **[Create a game](https://naipes0787.github.io/christmas-2026/game-generator-prompt.html)**
- **[Play the Christmas party](https://naipes0787.github.io/christmas-2026/)**

The games and the generator page are in Spanish (Argentina).

## Create your own game

Open the [generator](https://naipes0787.github.io/christmas-2026/game-generator-prompt.html), or open `game-generator-prompt.html` from a copy of this repository. The page doesn't build the game itself: it writes the prompt that you give to an AI chat.

1. Fill in the fields with your idea: what it is about, how you win, how you lose. The AI decides anything you leave blank.
2. Copy the finished prompt.
3. Paste it into a new chat with Claude, ChatGPT, Gemini or another AI.
4. Save the result as an `.html` file and double-click it to play.

The page also has a complete example, ready-made messages for fixing or improving your game, and a step-by-step guide to publishing it for free on GitHub Pages.

## Play the games

Every game runs in the browser, on a computer or a phone, with nothing to install.

### The Christmas party

[**Navidad del tío George**](https://naipes0787.github.io/christmas-2026/) (`index.html`) joins six games into one adventure. You play the levels in order, your score adds up, and winning a level unlocks the next. Your progress is saved in your browser.

Each level can also be played on its own:

| Level | Game | You play as | What you do |
| --- | --- | --- | --- |
| 1 | [Lancha Loca](https://naipes0787.github.io/christmas-2026/lancha-loca.html) | Víctor | Steer a speeding boat, dodge rocks and catch jumping fish. Survive 90 seconds. |
| 2 | [La Farmacia](https://naipes0787.github.io/christmas-2026/farmacia.html) | Jorge, then Joha | Mix remedies in the lab, then switch to the counter and serve the customers. Three mistakes and you lose. |
| 3 | [El Laboratorio](https://naipes0787.github.io/christmas-2026/laboratorio.html) | Muriel | Catch three rats, comb them for parasites and find the parasites under the microscope before time runs out. |
| 4 | [El Atelier](https://naipes0787.github.io/christmas-2026/atelier.html) | Alicia | Copy four paintings by choosing the right colors. Each wrong color costs time. |
| 5 | [Lo de Mario](https://naipes0787.github.io/christmas-2026/taller.html) | Mario | Open, clean and repair four PCs. Lose three customers and it's over. |
| 6 | [Cazabugs](https://naipes0787.github.io/christmas-2026/cazabugs.html) | Mimi | Fix three computers: a word search, a program with lines that make no sense, and a rain of code. |

### Other games

These three are not part of the party page:

- [**Penal para Boca**](https://naipes0787.github.io/christmas-2026/penal-para-boca.html): you are Isi, in a penalty shootout against your dad, Diego. Time your shots, and watch his eyes to guess where he will kick. It has two stadiums and two difficulty levels.
- [**Bailando por un sueño**](https://naipes0787.github.io/christmas-2026/bailando.html): a rhythm game where you are Jaz, competing against Isa. Hit the arrows on the beat and outscore Isa in 90 seconds. It has three songs and two difficulty levels.
- [**Mano a Mente**](https://naipes0787.github.io/christmas-2026/mano-a-mente.html): a trivia board game for two. Roll the die, answer a question from the category you land on, and reach the finish first. If you miss, your rival can steal the question. Play on two phones by sharing a room link, or take turns on one. It has three difficulty levels.

## Play offline

Download the repository (**Code > Download ZIP**), unzip it and double-click any `.html` file. Each one is self-contained, so there is nothing to build and no internet connection is needed. The one exception is Mano a Mente on two phones, which needs internet to connect the players; on a single phone it works offline.

## Change a game

Each game is a single file with its HTML, CSS and JavaScript. To adjust the difficulty, look for the `CFG` object in the script, which holds values such as time, lives and points. Mano a Mente has no `CFG`: its questions are in the `PREGUNTAS` section of the script and its rules are in `REGLAS`.

**The party page has its own copy of the six levels**, stored in the `NIVELES` list inside `index.html`. Editing `lancha-loca.html`, for example, changes only the standalone game. To change the party version, update its copy in `index.html` too, and keep the small script at the top of that copy, which reports the score to the party page.
