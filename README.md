# Apricots, Lemons & Peaches

A quick two-player card game of traps, mirrors and kamikaze Jacks, played with a standard deck. It is inspired by a half-remembered childhood card game.

**[Play it in your browser](https://polabare-a11y.github.io/apricots-lemons-peaches/)**, on a computer or a phone. There is nothing to install and no account.

![A game in progress: each player has two lanes, with a front card and a face-down Life card in each](assets/screenshot-table.png)

## How it works

You and your opponent each have two lanes. Break through a lane to reach what is behind it, and watch out for face-down cards: a 3 sends your own attack back at double strength, and a Jack takes its attacker down with it.

There are two ways to play:

- **Original** is the game as remembered. You each hide two Life cards, and you win by destroying both of your opponent's.
- **Standard** gives each player 40 life points, and you win by bringing your opponent to 0.

New players can choose **Learn to play** or **Watch a demo** on the start screen. Both teach the Original rules. The full rules for both games are in [RULES.md](RULES.md).

You can play against the computer (Cautious, Balanced, Aggressive or Hard) or pass one device between two people.

## Your saved games

The game keeps logs of your recent games in your own browser and sends nothing anywhere. To read or download them, choose **Export** beside the battle log, then **All saved games**. Clearing your browser's data for this site deletes them.

## Running your own copy

The whole game is `index.html`, in plain JavaScript with no build step. Download the repository and open that file.

## Licence

The game is under the [MIT licence](LICENSE), so you can copy and adapt it. The fonts, Baloo 2 and Nunito, are under the SIL Open Font License; their licences are in the [fonts](fonts) folder.
