<div align="center">

<img src="img/logo-mark.svg" width="96" alt="Foresail: a boat with a green and a red sail">

# Foresail

**Read the wind. Take a side.**

Yes or no markets on crypto prices, and a daily race between coins.
The price on the chain decides, the contract pays, nobody can change the result.

<img alt="Live: status" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.adaptivesystems.dev%2Fapi%2Fbadge%2Fstatus&style=flat-square">
<img alt="Live: block" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.adaptivesystems.dev%2Fapi%2Fbadge%2Fblock&style=flat-square">
<img alt="Live: markets" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.adaptivesystems.dev%2Fapi%2Fbadge%2Fmarkets&style=flat-square">
<img alt="Live: staked" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.adaptivesystems.dev%2Fapi%2Fbadge%2Fstaked&style=flat-square">
<img alt="Live: held" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.adaptivesystems.dev%2Fapi%2Fbadge%2Fheld&style=flat-square">
<img alt="Live: wallets" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.adaptivesystems.dev%2Fapi%2Fbadge%2Fwallets&style=flat-square">

<sub>These are live: read from the chain by the site, a few minutes old at most.</sub>

**[Play on the test network](https://foresail.adaptivesystems.dev)** · [Status](https://foresail.adaptivesystems.dev/status) · [Manual](https://foresail.adaptivesystems.dev/docs) · [The way out](https://adaptivesystemsdev.github.io/Foresail-Emergency/)

</div>

<p align="center"><img src="img/home-day.png" alt="The home page by day: twelve boats, each in its coin's colours, race across turquoise water" width="100%"></p>
<p align="center"><img src="img/home-night.png" alt="The same page at night, under stars and northern lights" width="49%"> <img src="img/market.png" alt="A market page: odds, the price against the line, and the stake panel" width="49%"></p>

> [!NOTE]
> **Test network.** Everything runs on Base Sepolia with worthless test money. Mainnet comes only after an outside audit.

## Two games

**Markets.** Pick a coin, a price and a time: "Will BTC be above $49,600 on 30 Dec 2026, 13:00 UTC?" Stake on yes or no. At that moment the contract
takes the price on the chain. The winning side gets its stakes back and shares the losing pool, minus 3%.

<p align="center"><img src="img/maker.png" alt="Making a market: the past price, a funnel of typical moves and the price line to drag" width="100%"></p>

**The Regatta.** Twelve coins race for 24 hours, every day from 16:00 UTC. All boats start at the same second, from zero, and stakes close before that. Wild coins carry a handicap, as in real regattas: distance is the coin's change measured
against how far it usually moves in a day, ten miles for one usual day. The longest distance wins and its backers share the pot. If nobody backed the winner, the pot becomes treasure for the next race.

Watch it in 3D: follow any boat, look from above, or play the last hours again in seconds.

<p align="center"><img src="img/regatta.png" alt="The Regatta: the race, its standings and the panel to back a boat" width="100%"></p>

## What is different here

- **The picture is the data.** Each boat stands where its coin's real price change puts it. The front sail is green when the coin is up and red when it is down.
- **No obvious questions.** "BTC above a million in ten minutes?" is refused by the contract: the price must be within twice the coin's typical move for the time left. The same is asked at every stake, so nobody can join the sure side late.
- **One pot, pay with anything.** Everybody plays in the same USDC pot. Pay with EURC, ETH or cbBTC: it is swapped on Uniswap in the same transaction, with a floor you can see. We add nothing.
- **Paid without asking.** Winnings and refunds are sent to the wallet that staked, usually within minutes. Anybody can send them, nobody can redirect them.
- **No network fee, no app.** Make a wallet with your fingerprint or face (Coinbase Wallet) and we pay the network fee. Approval and stake are one confirmation. Ordinary wallets work as always and pay their own fee.
- **One dollar cannot take a big pot.** A side wins at most 30 times what it staked together; what the losers held beyond that goes back to them without a fee.
- **Early wind.** A stake at the opening counts 1.5x when the losing pool is shared, falling to 1x at the close.
- **Free calls.** Say which coin wins the next race with a signature: no money, no gas.

## Who can do what

| | Owner | Anyone |
|---|---|---|
| Pick or change a result | **no** | no |
| Settle with the one valid price | yes | **yes** |
| Stop payouts or refunds | **no** | no |
| Take money out of a pool | **no** | only the wallet that staked |
| Pause new stakes, limit pools, change fees for *new* markets (5% at most) | yes | no |

The contracts cannot be upgraded. If a price feed dies, everybody can take their stake back three days after the end.
If the site disappears, [one file on your own disk](https://github.com/adaptivesystemsdev/Foresail-Emergency) gets your money out.

## Where the prices come from

| What | Source |
|---|---|
| Results | Live prices from several exchanges, checked against Chainlink and published on the chain by Foresail. The contracts read them there, and a published price never changes |
| The boats on the water | Combined from several exchanges, every few seconds. The table shows the price on the chain beside it. Only that one decides |

## Contracts on Base Sepolia

| | |
|---|---|
| Markets | [`0x2C9fBf091a61c74764A59811819B21619060d4b1`](https://sepolia.basescan.org/address/0x2C9fBf091a61c74764A59811819B21619060d4b1) |
| Regatta | [`0xD808050101F3b34397ffC2F6b75d471c95B7Acf4`](https://sepolia.basescan.org/address/0xD808050101F3b34397ffC2F6b75d471c95B7Acf4) |
| Swap and stake | [`0x1D0D5cAc85c2692B6496FEC9510747f00aBEdE77`](https://sepolia.basescan.org/address/0x1D0D5cAc85c2692B6496FEC9510747f00aBEdE77) |

Function names, events and the public API are in the [manual for developers](https://foresail.adaptivesystems.dev/docs/developers).

<div align="center"><sub>Stake only what you can afford to lose. © Foresail. All rights reserved.</sub></div>
