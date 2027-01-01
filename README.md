<div align="center">

```
                    |\            ███████╗ ██████╗ ██████╗ ███████╗███████╗ █████╗ ██╗██╗
              /|    | \           ██╔════╝██╔═══██╗██╔══██╗██╔════╝██╔════╝██╔══██╗██║██║
             / |    |  \          █████╗  ██║   ██║██████╔╝█████╗  ███████╗███████║██║██║
            /  |    |   \         ██╔══╝  ██║   ██║██╔══██╗██╔══╝  ╚════██║██╔══██║██║██║
           /NO |    |YES \        ██║     ╚██████╔╝██║  ██║███████╗███████║██║  ██║██║███████╗
          /____|    |_____\       ╚═╝      ╚═════╝ ╚═╝  ╚═╝╚══════╝╚══════╝╚═╝  ╚═╝╚═╝╚══════╝
         ____________________
         \__________________/          question ─▶ two pools ─▶ one price ─▶ paid      on Base
      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
```

**Read the wind. Take a side.**

Prediction markets on crypto prices, a daily 24-hour race between eleven coins, and a storm every hour in which they sink one by one.
Permissionless: anybody can open a market, bring its result and send the payouts. A price on the chain decides, and the contract pays.

<img alt="Live: status" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.xyz%2Fapi%2Fbadge%2Fstatus&style=flat-square">
<img alt="Live: block" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.xyz%2Fapi%2Fbadge%2Fblock&style=flat-square">
<img alt="Live: markets" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.xyz%2Fapi%2Fbadge%2Fmarkets&style=flat-square">
<img alt="Live: staked" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.xyz%2Fapi%2Fbadge%2Fstaked&style=flat-square">
<img alt="Live: held" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.xyz%2Fapi%2Fbadge%2Fheld&style=flat-square">
<img alt="Live: wallets" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fforesail.xyz%2Fapi%2Fbadge%2Fwallets&style=flat-square">

<sub>These are live: read from the chain by the site, a few minutes old at most.</sub>

**[Play](https://foresail.xyz)** · [Status](https://foresail.xyz/status) · [Manual](https://foresail.xyz/docs) · [The way out](https://adaptivesystemsdev.github.io/Foresail-Emergency/)

</div>

<p align="center"><img src="img/home-day.webp" alt="The home page by day: the fleet, each in its coin's colours, race across turquoise water" width="100%"></p>
<p align="center"><img src="img/home-night.webp" alt="The same page at night, under stars and northern lights" width="49%"> <img src="img/regatta.webp" alt="The Regatta: the race on the water and its standings" width="49%"></p>

> [!WARNING]
> **Real money.** Since 28 December 2026 Foresail runs on Base mainnet with real USDC. It is a hobby project. The contracts are tested, but code can have mistakes, and they cannot be changed afterwards. Stake only what you can afford to lose.

## In 30 seconds

```
 "BTC above 52,000 in a week"
        │   code words the question, so the same question is always the same pool
        ▼
  Will BTC be above $52,000 on 31 Dec 2026, 17:00 UTC?
        │
        ├── YES   100 USDC ───┐    pay with USDC, EURC, ETH or cbBTC:
        └── NO    200 USDC ───┤    one USDC pot, swapped on the way in
                              ▼
             last price on the chain at or before 17:00:00
                              │
              above ──────────┴────────── not above
                │                             │
    YES gets its 100 back             NO gets its 200 back
    + 194 of the other side           + 97 of the other side
                │                             │
                └───────────┬─────────────────┘
                            ▼
            3% of the losing side only:  ⅓ opener · ⅔ treasury
            (a race or a storm: 3% treasury, and 1% into a coming chest)
            sent to every wallet by itself, seconds to minutes later
```

- **Anybody can settle, and nobody can choose the round.** The caller names a price round, and the contract proves that it is the only right one.
- **We cannot block your payout.** A stake stays in until the market ends. Then you get your winnings, or a refund if there is no result: without a fresh price that takes three more days. The owner can pause new stakes, never results, claims or refunds. No proxy, no upgrade, no "withdraw all".
- **No house.** Players stake against each other. We earn a fee when somebody wins, and nothing on a refund.

## Three games

**Markets.** Pick a coin, a price and a time: "Will BTC be above $49,600 on 30 Dec 2026, 13:00 UTC?" Stake on yes or no. At that moment the contract
takes the price on the chain. The winning side gets its stakes back and shares the losing pool, minus 3%.

<p align="center"><img src="img/maker.webp" alt="Making a market: the past price, a funnel of typical moves and the price line to drag" width="100%"></p>

**The Regatta.** Eleven coins race for 24 hours, every day from 16:00 UTC. All boats start at the same second, from zero, and stakes close before that. When a price rises its boat
sails ahead, when it falls the boat drifts back, and the first boat home that somebody backed wins. Its backers share the pot: what everybody staked, and the chest. A stake never moves to a later race.

Watch it in 3D: follow any boat, look from above or from the masthead, let the film cut between the views, or play the last hours again in seconds. In browsers with WebGPU the sea has computed waves, shadows and a day that turns into night; all others get a simpler scene.

**The rolling chest.** When a race is finished, 1% of what the losing boats held goes into the chest of the race that takes bets then. Anybody can add a gift to the next race, or spread it over three or seven, in USDC, ETH, EURC or cbBTC. The chest floats ahead of the leader under the biggest giver's flag, and the winning backers get it on top of the stakes, without a fee.
What they cannot win, because of the limit of 30 times, goes on to a later race. The site shows what a gift does to the odds.
The chest on the water grows with what is in it and gold jumps out of it now and then; from 100 USDC on it glows. When the contract has named the winner there are fireworks in that boat's colour, and its chest bursts open.

**Every race can be sailed again.** The last hundred each keep [a page of their own](https://foresail.xyz/regatta): 24 hours in as many seconds, with the chart, every change of the lead, the result, and what became of the bets.

<p align="center"><img src="img/race-again.webp" alt="A finished race with its own page: the boats at the finish, the chest, the standings, and a button to watch the race again" width="100%"></p>

<p align="center"><img src="img/storm.webp" alt="Storm: the fleet in heavy seas before the next bell, with the standings" width="100%"></p>

**Storm.** Every full hour the same eleven coins set off together, all from zero. Every six minutes a bell rings and the boat that is last sinks, so after ten bells one is left. The backed boat that floats longest wins the pot, and its
backers are paid at once. A bell measures the average price of the minute before it, so a jump in the last second changes little. If a round cannot be played to its end, everybody gets the stake back. At first a boat takes 25 USDC at most.

**The wind** is the whole market: what the coin in the middle of the fleet did in the last hour. When it rose the wind comes from behind, when it fell it comes from ahead, and the arrows say how strong it is, from calm to storm.
The flags, the streaks in the air, the spray and the weather follow it: calm water when prices are quiet, clouds and rain when the whole fleet falls hard. It pushes all boats alike, so it does not pick the winner, and it is not a forecast.

<p align="center"><img src="img/race-table.webp" alt="The race in figures: the wind over it with its arrows, and a table with a bar, both prices and the change of each boat" width="100%"></p>

## A look around

| | |
|---|---|
| **Markets.** Every open question, the odds as two sails, and what is in the pool<br><img src="img/markets.webp" alt="The list of open markets with their odds, pools and closing times"> | **One market.** The price against the line, and what you get back if you are right<br><img src="img/market.webp" alt="A market page: odds, the price against the line, and the stake panel"> |
| **The race from above.** Each line in the water is half a percent<br><img src="img/regatta-above.webp" alt="The Regatta from above: the whole fleet between the lines of percent"> | **Follow a boat.** The leader flies the yellow spinnaker<br><img src="img/regatta-leader.webp" alt="The camera behind the leading boat, with its price now and at the start"> |
| **My stakes.** Your own pages: what you hold, how it went, your rank<br><img src="img/mine.webp" alt="My stakes: what is in play, how the markets stand, the result so far and what comes next"> | **Knots and ranks.** A record of being right; the size of a stake does not count<br><img src="img/ranks.webp" alt="The manual on knots, ranks and badges, with a slider that counts knots"> |
| **Status.** Live sources, every coin's price, how fast the last results came<br><img src="img/status.webp" alt="The status page: network, indexer, prices, stakes, results and keeper, all working"> | **Manual.** With drawings that do the contract's own sums<br><img src="img/docs.webp" alt="The manual's first page with its chapters and a moving drawing"> |
| **Connect.** A browser wallet, or one made with your fingerprint or face<br><img src="img/wallets.webp" alt="The list of wallets to connect with"> | **The way out.** Your money without our server<br><img src="img/exit.webp" alt="The way out: everything the contracts hold for a wallet, and one file to save"> |

**On a phone**

<p align="center"><img src="img/phone-home.webp" alt="The home page on a phone" width="24%"> <img src="img/phone-regatta.webp" alt="The race on a phone" width="24%"> <img src="img/phone-market.webp" alt="A market on a phone" width="24%"> <img src="img/phone-mine.webp" alt="My stakes on a phone" width="24%"></p>

## What is different here

- **The picture is the data.** Each boat stands where its coin's real price change puts it. The front sail is green when the coin is up and red when it is down, and it grows with the change. The flags show the wind of the whole market.
- **No obvious questions.** "BTC above a million in ten minutes?" is refused by the contract: the price must be within twice the coin's typical move for the time left. The same is asked at every stake, so nobody can join the sure side late.
- **One pot, pay with anything.** Everybody plays in the same USDC pot. Pay with EURC, ETH or cbBTC: it is swapped on Uniswap in the same transaction, with a floor you can see. We add nothing.
- **Paid without asking.** Winnings and refunds are sent to the wallet that staked, usually within minutes. Anybody can send them, nobody can redirect them.
- **No app needed.** Make a wallet with your fingerprint or face (Coinbase Wallet): approval and stake are one confirmation. Ordinary wallets work as always. The network fee is a fraction of a cent.
- **One dollar cannot take a big pot.** A side wins at most 30 times what it staked together; what the losers held beyond that goes back to them without a fee.
- **Drawings that count.** The [manual](https://foresail.xyz/docs) lets you move a market's money, its end and its time, and does the contract's own sums.
- **Early wind.** A stake at the opening counts 1.5x when the losing pool is shared, falling to 1x at the close.
- **Free calls.** Say which coin wins the next race with a signature: no money, no gas.

## The sums

```
 weight   = stake × (1 + ½ × time left ÷ staking time)      1.5x at the opening … 1x at the close
 at risk  = min(losing pool, 30 × winning pool)             the rest goes back to the losers, free
 fee      = 3% × at risk                                    a race: 1% more goes into a later chest
 winner   = stake + (at risk − fee) × weight ÷ Σ weights of the winning side
 loser    = stake × (losing pool − at risk) ÷ losing pool   mostly 0
```

## Which price decides

```
   round 41        round 42                 end                round 43
 ─────●───────────────●──────────────────────┃────────────────────●──────▶ time
                      ▲
      settle(id, 42)  ✔ published before the end, and 43 after it
      settle(id, 41)  ✘ 42 was also in time
      settle(id, 43)  ✘ too late
```

Anybody may bring the round number. The contract looks at the neighbouring round and accepts exactly one.

## Who can do what

| | Owner | Anyone |
|---|---|---|
| Change a result, or choose which price round counts | **no** | no |
| Open a market | yes | **yes** |
| Publish the prices that results are read from, Storm's bells included | yes, through Foresail's own program | no |
| Settle with the one valid price, send payouts | yes | **yes** |
| Stop payouts or refunds | **no** | no |
| Take money out of a pool | **no** | only the wallet that staked |
| Pause new stakes, limit pools, take a coin out, change fees for *new* markets and races (5% at most, the chest's part included) | yes | no |

The contracts cannot be upgraded. For the prices you rely on Foresail: the check against Chainlink is done by our program, not by the contract. An old price never decides: a market without a fresh one has no result, and everybody can take their stake back three days after the end. In a race the boat
without a fresh price drops out, its backers are refunded, and the others race on.
If the site disappears, [one file on your own disk](https://github.com/adaptivesystemsdev/Foresail-Emergency) gets your money out.

## The keeper: from six exchanges to one price

The slowest part of an on-chain market is its price. On Base, Chainlink writes most of our coins after a move of 0.5% or once a day, so a daily race would stand still for hours.
So we built a keeper: a small program that listens to six large exchanges, works out one price per coin, and writes it on the chain just before it counts.

```
  six exchanges, each asked in its own time
   │     │     │     │     │     │
   ●     ●     ●     ○     ●     ✕        ○ answers, but stands still    ✕ no answer in time
   └─────┴─────┴──┬────────┘              both are left out, and come back by themselves
                  ▼
     dollars        prices in USDT are put right by what a USDT costs in dollars
                  ▼
     strays out     an order book with a wide gap, or a price far from the middle, does not count
                  ▼
     median         not the average: one exchange that is off cannot pull it along
                  ▼
     check          compared with Chainlink on Base mainnet; the fewer sources agree, the less room
                  ▼
     write          about 120, 25, 9 and 4 seconds before a start or an end, or nothing at all
```

| When this happens | the keeper does this |
|---|---|
| An exchange hangs | It holds up nobody. The others count until it answers again |
| An exchange repeats old prices | No price moved for 15 seconds: left out until it moves again |
| No majority of them agrees | They give no price. Chainlink's stands in if it is minutes old at most, otherwise nothing is written |
| None of them answers for minutes | Chainlink's newest price brings the open bets to their end, even if it is hours old: it writes when a price has moved by half a percent, so its silence means that little has. It is never the starting line of an up or down market, and the site takes no new stakes on a coin while nobody says what it costs |
| A transaction hangs | After six seconds it is sent again with a higher fee and the newest price. Only one of the two can count |
| A node hangs or falls behind | Each transaction goes to several nodes at once, and the slow one goes to the end of the line |
| A deciding moment is near | Results and payouts wait, so that nothing stands in a price's way |
| Nobody is playing | Hardly any writes: prices are written for races, markets and stakes, so a quiet day costs almost nothing |

Seen on the test network on 25 December 2026: last price 4 seconds before a market's end, result 1 second after it, winner paid after 13. [Status](https://foresail.xyz/status) shows how many sources are live,
each coin's distance to Chainlink, and how old the price behind each of the last results was.

**What you trust.** Foresail runs this keeper, and the steps above are in its code, not in the contract. A price on the chain can never be changed, and the contract proves which one decides, but that the price is honest and in time
depends on us. If none comes, a market or a round of Storm is refunded.

## Contracts on Base

| | |
|---|---|
| Markets | [`0x77e364c4EC58F8Fb7B0120F621d1A1cEef3da49b`](https://basescan.org/address/0x77e364c4EC58F8Fb7B0120F621d1A1cEef3da49b) · [source](https://repo.sourcify.dev/8453/0x77e364c4EC58F8Fb7B0120F621d1A1cEef3da49b) |
| Regatta | [`0xd2C2A253d35f610F787a4DB392db97c494bb87c3`](https://basescan.org/address/0xd2C2A253d35f610F787a4DB392db97c494bb87c3) · [source](https://repo.sourcify.dev/8453/0xd2C2A253d35f610F787a4DB392db97c494bb87c3) |
| Storm | [`0x101FF28492A45dee517746F2b8a393E30E64DcF1`](https://basescan.org/address/0x101FF28492A45dee517746F2b8a393E30E64DcF1) · [source](https://repo.sourcify.dev/8453/0x101FF28492A45dee517746F2b8a393E30E64DcF1) |
| Swap and stake | [`0x1193e74E63E1aaD3f0b23f3108Ba8d32d46d7746`](https://basescan.org/address/0x1193e74E63E1aaD3f0b23f3108Ba8d32d46d7746) · [source](https://repo.sourcify.dev/8453/0x1193e74E63E1aaD3f0b23f3108Ba8d32d46d7746) |
| Swap and stake, Storm | [`0x37024D8afAaFC029C470B4cf4e5d866f883beeDD`](https://basescan.org/address/0x37024D8afAaFC029C470B4cf4e5d866f883beeDD) · [source](https://repo.sourcify.dev/8453/0x37024D8afAaFC029C470B4cf4e5d866f883beeDD) |
| Price feeds, written by our keeper | [`0x7C6739410B9F1E64A2bc852efa607E009Cd863cc`](https://basescan.org/address/0x7C6739410B9F1E64A2bc852efa607E009Cd863cc) · [source](https://repo.sourcify.dev/8453/0x7C6739410B9F1E64A2bc852efa607E009Cd863cc) |

The source of all of them is verified on Sourcify against what runs on the chain. The contracts read any feed with Chainlink's interface, and here those feeds are ours.

Try it without a wallet:

```sh
curl -s https://foresail.xyz/api/race            # the race on the water, every boat
curl -s https://foresail.xyz/api/storm           # the storm of this hour, bell by bell
curl -s "https://foresail.xyz/api/markets?group=open"
curl -sN https://foresail.xyz/api/live           # stakes and results as they happen
curl -s https://foresail.xyz/llms-full.txt       # the whole manual as text
```

Function names, events and the public API are in the [manual for developers](https://foresail.xyz/docs/developers).

<div align="center"><sub>Stake only what you can afford to lose. © Foresail. All rights reserved.</sub></div>
