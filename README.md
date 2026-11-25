# TW2Tools

A free, unofficial toolkit for Tribal Wars 2 players: calculators, planners and more. Use it at **[tw2tools.ame180.dev](https://tw2tools.ame180.dev)**. There's nothing to install and no account.

## Accuracy

Some game mechanics run on the game server and aren't public. Those formulas are fitted to observed in-game results, so some numbers may be slightly off.

## Running locally

The site is plain HTML and JavaScript with no build step. It loads `data.json` at runtime, so serve it over HTTP instead of opening the file directly:

    npx serve

Tests need Node:

    node --test 'tests/*.test.mjs'

## Disclaimer

Unofficial fan-made tool. Not affiliated with, endorsed by, or connected to InnoGames GmbH. Tribal Wars 2 is a trademark of InnoGames GmbH. The license covers this project's code only; game names and terms belong to their owners.
