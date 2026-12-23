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

<p align="center"><img src="img/home-day.png" alt="The home page by day: boats with coin names on their sails race across turquoise water, the leader has a yellow sail" width="100%"></p>
<p align="center"><img src="img/home-night.png" alt="The same page at night, under stars and northern lights" width="49%"> <img src="img/market.png" alt="A market page: odds, the price against the line, and the stake panel" width="49%"></p>

> [!NOTE]
> **Test network.** Everything runs on Base Sepolia with worthless test money. Mainnet comes only after an outside audit.

## Two games

**Markets.** Pick a coin, a price and a time: "Will BTC be above $49,600 on 30 Dec 2026, 13:00 UTC?" Stake on yes or no. At that moment the contract
takes the Chainlink price in force. The winning side gets its stakes back and shares the losing pool, minus 3%.

**The Regatta.** Eight coins race for 24 hours, every day from 16:00 UTC. Back a boat before the start; the best percentage change wins and its
backers share the pot. If nobody backed the winner, the pot becomes treasure for the next race.

<p align="center"><img src="img/regatta.png" alt="The Regatta: the race, its standings and the panel to back a boat" width="100%"></p>

## What is different here

- **The picture is the data.** Each boat stands where its coin's real price change puts it. A coin without a price since the start says so and waits.
- **Four currencies.** USDC, EURC, ETH and cbBTC. Each market has one; the race has a pot in each.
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
| Results | Chainlink feeds, read by the contract itself. On the test network BTC, ETH and LINK are Chainlink's own; the other coins are copies of Chainlink's mainnet prices, carried over by our keeper |
| "Wind" on the race page | Coinbase's public price list: how far the market has moved since Chainlink's last price. It is shown and never decides anything |

## Contracts on Base Sepolia

| | |
|---|---|
| Markets | [`0xf7A6f9B8802B44F3e9730cbc3579883F0893bD42`](https://sepolia.basescan.org/address/0xf7A6f9B8802B44F3e9730cbc3579883F0893bD42) |
| Regatta | [`0xf3134dfAFb097B0a343c83A85df675f7512d9ef8`](https://sepolia.basescan.org/address/0xf3134dfAFb097B0a343c83A85df675f7512d9ef8) |

Function names, events and the public API are in the [manual for developers](https://foresail.adaptivesystems.dev/docs/developers).

<div align="center"><sub>Stake only what you can afford to lose. © Foresail. All rights reserved.</sub></div>
