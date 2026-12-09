# Justice for Liang Jie Cai ($梁杰才) – website

This is a static site with every file flat in this folder. To publish it, drag all the files into a GitHub repo through the web upload dialog. GitHub Pages or Vercel can serve it as is, with no build step.

## Set the chain and the contract address
Open `index.html` and find `const CONFIG` at the top of the `<script>` block.

```js
const CONFIG = {
  chain: "bsc",            // "bsc" | "solana" | "ethereum" | "base" | "tron"
  ca: "0xcomingsoon",      // paste the official contract address here
  ...
};
```

- While `ca` contains "comingsoon":
  - The site shows `0xcomingsoon`.
  - Copy shakes and shows a warning.
  - Buy, DexScreener, GMGN and BscScan show "Coming soon".
- With a real CA and `chain: "bsc"`, the site fills these in automatically:
  - PancakeSwap: `pancakeswap.finance/swap?chain=bsc&outputCurrency=<CA>`
  - DexScreener: `dexscreener.com/bsc/<CA>`. A live chart embed also appears.
  - GMGN: `gmgn.ai/bsc/token/<CA>`
  - BscScan: `bscscan.com/token/<CA>`
  - The how-to-buy steps, the stats and the page title.
- To change chain, change `chain`. Each preset lives in `CHAINS`, and you add a chain by adding one entry there.
- `overrides` lets you replace any single link.
- `extraStats` holds extra numbers shown in the Token section. Only list real, checked figures.

## Content notes
- The donation amounts are **as posted by @Key_798**, with his screenshots. They are not verified by this site. He says he is not involved with any token.
- CZ's and Elon's posts are about Liang and his family. They do not endorse this token.
- The gallery images are original AI illustrations and do not show real events.
