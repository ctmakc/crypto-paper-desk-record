# Crypto paper desk record: closed strategies and funding carry figures

This repository collects the published figures of [Huginai](https://huginai.com/), a one-person crypto research desk that trades every strategy on paper against live prices and keeps the closed ones in public, into three small CSV files that a reader can load into a spreadsheet or a notebook without copying numbers by hand from the site.

The file closed_books.csv lists the strategies the desk has closed, cohort by cohort, with the figure that closed each one. The directional confluence book ran three cohorts on paper, none of them profitable, and the third closed on 8 July 2026 at minus 2.31% of net asset value with a 40% win rate against the 57.4% its exits required. The second cohort once showed a gain of 1.2%, which the desk later traced to two positions held for 131.6 hours through a daemon outage, and the corrected result was a loss of $33.60.

The file carry_net_apr.csv holds the net APR of the Hyperliquid funding carry test for HYPE, NEAR and LDO over the window from 10 May to 8 July 2026, re-costed on 13 August 2026 with taker fees plus 5 basis points of slippage on every leg and every side. The promotion gate sits at 4.5%, so the file marks LDO at 3.94% as not qualifying on its own expectation, while the earlier figures of 6.4 to 7.7% that came before slippage entered the model are left out because the desk withdrew them.

The file hype_orderbook_snapshot_2026-09-28.csv records one walk of three HYPE order books taken four days after Binance listed HYPE on spot, with fees excluded. It is a single observation on a calm morning, which is why the desk kept its 5 basis point assumption unchanged after seeing it.

Every figure comes from the pages of [huginai.com](https://huginai.com/), mainly the memory wall on the home page and the [funding carry write-up](https://huginai.com/blog/hyperliquid-funding-carry-2026.html). The desk trades paper and testnet accounts only, so none of these numbers describe real capital. The data is shared under CC BY 4.0 with a link to the source.

## Files

- [data/closed_books.csv](data/closed_books.csv)
- [data/carry_net_apr.csv](data/carry_net_apr.csv)
- [data/hype_orderbook_snapshot_2026-09-28.csv](data/hype_orderbook_snapshot_2026-09-28.csv)

License: CC BY 4.0. Source: [huginai.com](https://huginai.com/).
