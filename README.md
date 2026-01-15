# Hash Mahjong — Onchain Hash-to-Tiles Mini Game (Arbitrum APAC Mini Hackathon)

Hash Mahjong is a verifiable, onchain-native mini game where **your Arbitrum transaction hash becomes your “hand.”**  
You trigger a tiny transaction on **Arbitrum One**, take the **last 10 hex characters** of the tx hash (`seed10`), map each hex nibble to a Mahjong tile, and evaluate **18 win rules** (pairs, triples, straights, palindrome patterns, etc.).

---

## Links (fill in)
- Demo: <YOUR_DEMO_LINK>
- Repo: <YOUR_REPO_LINK>

---

## What’s Onchain (and verifiable)
- **Network:** Arbitrum One (`chainId: 42161`, `0xa4b1`)
- **Play action:** Sends a small **native ETH transfer** on Arbitrum One
- **Game address:** `0x6cd6592b7d2a9b1e59aa60a6138434d2fe4cd062`
- **Play cost:** `0.000001 ETH` per play
- **Explorer:** Arbiscan (`https://arbiscan.io/tx/<TX_HASH>`)

**Core idea:** the outcome is **deterministic** and **reproducible by anyone** from the tx hash.

```txt
seed10 = lower(txHash without "0x").slice(-10)
```

---

## How to Play (Judge-friendly)
1. Open the app and click **CONNECT**.
2. Click **SWITCH NET** if you’re not on Arbitrum One.
3. Click **PLAY** → your wallet sends `0.000001 ETH` to the game address.
4. After confirmation, the UI shows:
   - tx hash (clickable to Arbiscan)
   - `SEED10` (last 10 hex chars)
   - 10 Mahjong tiles derived from `seed10`
   - WIN / NO WIN + the matched rule

> Tip: You can validate any play by copying the tx hash from Arbiscan and recomputing `seed10` locally.

---

## Tile Mapping (Hex → Mahjong)
Each hex character maps to a Mahjong tile:

| Hex | Tile | Name |
|---:|:---:|---|
| 0 | 🀆 | White Dragon |
| 1–9 | 🀇–🀏 | 1–9 of Characters |
| a–d | 🀐–🀓 | 1–4 of Bamboos |
| e | 🀄 | Red Dragon |
| f | 🀅 | Green Dragon |

---

## Winning Rules (18)
Rules are evaluated in order; the **first match** is the result.  
“Multiplier” values are **UI-only rarity hints** (no financial promise).

| # | Rule | UI Multiplier | Description |
|---:|---|---:|---|
| 1 | Tenfold Harmony | 10000x | All 10 tiles are identical. |
| 2 | Ninefold Harmony | 2000x | 9 tiles are identical. |
| 3 | Eightfold Harmony | 500x | 8 tiles are identical. |
| 4 | Sevenfold Harmony | 200x | 7 tiles are identical. |
| 5 | Sixfold Harmony | 80x | 6 tiles are identical. |
| 6 | Fivefold Harmony | 30x | 5 tiles are identical. |
| 7 | Double Quads | 200x | Two separate 4-of-a-kind sets (4+4+2). |
| 8 | Quad + Triple | 120x | A 4-of-a-kind plus a 3-of-a-kind. |
| 9 | Three Triples | 90x | At least three 3-of-a-kind sets (3+3+3+1). |
|10| Two Triples | 35x | At least two 3-of-a-kind sets. |
|11| Five Pairs | 25x | Exactly five pairs (2+2+2+2+2). |
|12| Four Pairs | 10x | Exactly four pairs (2+2+2+2+1+1). |
|13| Full House | 20x | At least one triple and at least one pair. |
|14| Any Triple | 5x | At least one 3-of-a-kind. |
|15| Straight-5 | 15x | Any 5 consecutive tiles increasing or decreasing (adjacent positions). |
|16| Double Straight-4 | 30x | Two non-overlapping 4-tile straights (adjacent positions). |
|17| Palindrome | 50x | The 10-hex seed reads the same forwards and backwards. |
|18| Alternating AB | 40x | ABABABABAB pattern (A ≠ B). |

---

## UX Features
- **Hash visualization:** Renders the full tx hash and highlights the last 10 hex characters used as `seed10`.
- **History & progression:** Stores up to **50 recent plays** in `localStorage` (tx hash, seed10, rule, timestamp).
- **EXP / Level system:** Lightweight progression with levels **1–100** (local-only).

---

## Tech Stack
- **Single-file frontend:** `Hash Mahjong.html` (HTML/CSS/JS)
- **Web3 library:** `ethers.js v6` via CDN
- **Wallet:** MetaMask / EIP-1193 provider
- **Network:** Arbitrum One

---

## Run Locally
No build step.

Option A — open directly:
- Double-click `Hash Mahjong.html`

Option B — serve locally (recommended):
```bash
python3 -m http.server 8080
# open http://localhost:8080
```

---

## Project Structure
```txt
.
└── Hash Mahjong.html
```

---

## Notes
- This app sends a real transaction on Arbitrum One. Always verify the network and destination address before confirming.
- UI “multipliers” are for game feedback only.

---

## License
MIT (or replace with your preferred license)
