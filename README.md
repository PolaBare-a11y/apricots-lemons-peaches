# Apricots, Lemons & Peaches

A quick two-player card game of traps, mirrors and kamikaze Jacks, played with a standard deck. It is inspired by a half-remembered childhood card game.

**[Play it in your browser](https://polabare-a11y.github.io/apricots-lemons-peaches/)**, on a computer or a phone. There is nothing to install and no account.

![A game in progress: each player has two lanes, with a front card and a face-down Life card in each](assets/screenshot-table.png)

## How it works

You and your opponent each have two lanes. Break through a lane to reach what is behind it, and watch out for face-down cards: a 3 sends your own attack back at double strength, and a Jack takes its attacker down with it.

There are two ways to play:

- **Original** is the game as remembered. You each hide two Life cards, and you win by destroying both of your opponent's.
- **Standard** gives each player 40 life points, and you win by bringing your opponent to 0.

On a first visit, the start screen offers a short lesson and then a game against Peachy, the easy computer. Both use the Original rules, and there is a demo to watch too. The full rules for both games are in [RULES.md](RULES.md).

You can play against the computer or pass one device between two people. The computer has five characters: Peachy (easy), Mellow Apricot (cautious), Fruit Salad (balanced), Zesty (aggressive) and Sour Lemon (hard).

When a game ends, **Review my game** picks out up to three moments: wins you missed, stronger moves, and attacks that were just unlucky. It judges you only on the cards you could see, and it runs in your browser.

## Playtesting

Choose **Feedback** (💬) on the start screen, during a game or when it ends, and answer three short questions. **Send feedback** then sends your answers, the log of your current or last game and your screen size to a private sheet that only the game's maker reads. The log includes the player names you typed. You can read all of it before you send it, and nothing is sent until you tap the button. If sending fails, you can share or copy it instead.

The version number is on the start screen and in every log.

## Your saved games

The game keeps logs of your recent games in your own browser and sends nothing anywhere, unless you choose to send feedback. To read or download them, choose **Export** beside the battle log, then **All saved games**. Clearing your browser's data for this site deletes them.

## Running your own copy

The whole game is `index.html`, in plain JavaScript with no build step. Download the repository and open that file.

## Licence

The game is under the [MIT licence](LICENSE), so you can copy and adapt it. The fonts, Baloo 2 and Nunito, are under the SIL Open Font License; their licences are in the [fonts](fonts) folder.
