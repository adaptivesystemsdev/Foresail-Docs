<div align="center">

<img src="img/logo-mark.svg" width="96" alt="Foresail: a boat with a green and a red sail">

# Foresail

**Read the wind. Take a side.**

Yes or no markets on crypto prices, and a daily race between coins.
Chainlink decides, the contract pays, nobody can change the result.

<img alt="Live: status" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.adaptivesystems.dev%2Fapi%2Fbadge%2Fstatus&style=flat-square">
<img alt="Live: block" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.adaptivesystems.dev%2Fapi%2Fbadge%2Fblock&style=flat-square">
<img alt="Live: markets" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.adaptivesystems.dev%2Fapi%2Fbadge%2Fmarkets&style=flat-square">
<img alt="Live: staked" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.adaptivesystems.dev%2Fapi%2Fbadge%2Fstaked&style=flat-square">
<img alt="Live: held" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.adaptivesystems.dev%2Fapi%2Fbadge%2Fheld&style=flat-square">
<img alt="Live: wallets" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.adaptivesystems.dev%2Fapi%2Fbadge%2Fwallets&style=flat-square">

<sub>These are live: read from the chain by the site, a few minutes old at most.</sub>

**[Play on the test network](https://foresail.adaptivesystems.dev)** · [Status](https://foresail.adaptivesystems.dev/status) · [Manual](https://foresail.adaptivesystems.dev/docs) · [The way out](https://adaptivesystemsdev.github.io/Foresail-Emergency/)

</div>

<p align="center"><img src="img/home-day.png" alt="The home page by day: eight boats, each in its coin's colours, race across turquoise water" width="100%"></p>
<p align="center"><img src="img/home-night.png" alt="The same page at night, under stars and northern lights" width="49%"> <img src="img/market.png" alt="A market page: odds, the price against the line, and the stake panel" width="49%"></p>

> [!NOTE]
> **Test network.** Everything runs on Base Sepolia with worthless test money. Mainnet comes only after an outside audit.

## Two games

**Markets.** Pick a coin, a price and a time: "Will BTC be above $49,600 on 30 Dec 2026, 13:00 UTC?" Stake on yes or no. At that moment the contract
takes the Chainlink price in force. The winning side gets its stakes back and shares the losing pool, minus 3%.

<p align="center"><img src="img/maker.png" alt="Making a market: the past price, a funnel of typical moves and the price line to drag" width="100%"></p>

**The Regatta.** Eight coins race for 24 hours, every day from 16:00 UTC. All boats start at the same second, from zero, and stakes close before that. The best percentage change wins and its
backers share the pot. If nobody backed the winner, the pot becomes treasure for the next race.

<p align="center"><img src="img/regatta.png" alt="The Regatta: the race, its standings and the panel to back a boat" width="100%"></p>

## What is different here

- **The picture is the data.** Each boat stands where its coin's real price change puts it. The front sail is green when the coin is up and red when it is down.
- **No obvious questions.** "BTC above a million in ten minutes?" is refused by the contract: the price must be within twice the coin's typical move for the time left. The same is asked at every stake, so nobody can join the sure side late.
- **One pot, pay with anything.** Everybody plays in the same USDC pot. Pay with EURC, ETH or cbBTC: it is swapped on Uniswap in the same transaction, with a floor you can see. We add nothing.
- **Paid without asking.** Winnings and refunds are sent to the wallet that staked, usually within minutes. Anybody can send them, nobody can redirect them.
- **Early wind.** A stake at the opening counts 1.5x when the losing pool is shared, falling to 1x at the close.
- **Free calls.** Say which coin wins the next race with a signature: no money, no gas.

## Who can do what

| | Owner | Anyone |
|---|---|---|
| Pick or change a result | **no** | no |
| Settle with the one valid Chainlink round | yes | **yes** |
| Stop payouts or refunds | **no** | no |
| Take money out of a pool | **no** | only the wallet that staked |
| Pause new stakes, limit pools, change fees for *new* markets (5% at most) | yes | no |

The contracts cannot be upgraded. If a price feed dies, everybody can take their stake back three days after the end.
If the site disappears, [one file on your own disk](https://github.com/adaptivesystemsdev/Foresail-Emergency) gets your money out.

## Where the prices come from

| What | Source |
|---|---|
| Results | Chainlink feeds, read by the contract itself. On the test network BTC, ETH and LINK are Chainlink's own; for the other coins our keeper writes the middle price of three exchanges, checked against Chainlink on Base mainnet |
| The boats on the water | The middle of Coinbase, Kraken and Binance, every few seconds. The table shows the price on the chain beside it. Only that one decides |

## Contracts on Base Sepolia

| | |
|---|---|
| Markets | [`0x3004750a9bf0e30BA4591B2992673202Faa055E1`](https://sepolia.basescan.org/address/0x3004750a9bf0e30BA4591B2992673202Faa055E1) |
| Regatta | [`0x1AC9d11C7d8857c9431705B1A68539d791b98580`](https://sepolia.basescan.org/address/0x1AC9d11C7d8857c9431705B1A68539d791b98580) |
| Swap and stake | [`0x8b7C9e66b4c60680E23EDc0a0E9e0360E286fe2f`](https://sepolia.basescan.org/address/0x8b7C9e66b4c60680E23EDc0a0E9e0360E286fe2f) |

Function names, events and the public API are in the [manual for developers](https://foresail.adaptivesystems.dev/docs/developers).

<div align="center"><sub>Stake only what you can afford to lose. © Foresail. All rights reserved.</sub></div>
