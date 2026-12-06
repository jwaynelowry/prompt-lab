# PL-159 · Coin Dozer Royale

**Level:** Hard  
**Tech:** Three.js  
**Kind:** machines  
**On the website:** [https://wikiwayne.com/prompts/coin-dozer-royale](https://wikiwayne.com/prompts/coin-dozer-royale) (preview, model runs, playable builds)  

## What it tests

A coin-pusher arcade cabinet: a reciprocating shelf with friction, 160 non-overlapping coins, exact coin conservation and prize-triggered jackpots.

## Checks

- First frame: cabinet playfield and coins fill at least 55% of the screen height, coinsOnDeck >= 140, and no two coins on the same tier overlap by more than 20% of a coin diameter.
- Pusher transport & scrape-off: coins placed on the upper pusher shelf move forward with its extension stroke and are pushed onto the lower bed when the back wall scrapes them on retraction (zero coins pass through the back wall).
- Conservation of coins: across 15 s of rapid coin drops (`dropped` total), `initialDeck + dropped + jackpotSpawned === coinsOnDeck + coinsWon + sideLost` holds exact to 0 discrepancy, and no coin falls through the solid bed floor.
- Overhang cascade & prize jackpot: pushing a prize gem past the front lip increments prizesWon by 1, jackpots by 1, and spawns 24 falling bonus coins over ~2.5 s.
- Attract showcase: 28 s of hands-free advance() scores coinsWon >= 12, prizesWon >= 1 and jackpots >= 1 at smooth frame rate with zero console errors.

## Files

- [`prompt.txt`](prompt.txt): the exact prompt. Paste it unchanged into any model.
- [`any-tool.txt`](any-tool.txt): the same prompt wrapped as a build request. Upload it to an AI tool and it builds instead of summarizing.
