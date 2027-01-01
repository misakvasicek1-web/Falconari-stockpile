# Falconari Stockpile Monitor

Independent copy of the Settlers III public Market monitor. It tracks the ten shops configured in `shops.json` and posts an English report to a dedicated Discord channel every four hours. No game login, permanent PC or Discord bot token is required.

## Installation

1. Create a new **private** GitHub repository, for example `falconari-stockpile`. Do not reuse the original North Star repository.
2. Extract this ZIP. Upload `monitor.py`, `scan.js`, `shops.json`, `requirements.txt`, `test_monitor.py`, `test_scan.py`, `.gitignore` and `README.md` to the root (Add file → Upload files).
3. Add file → Create new file. Type the full path `.github/workflows/stockpile.yml`. Copy the contents from the included workflow file and commit to the default branch. The workflow path must be exact.
4. In the intended Discord text channel, choose Edit Channel → Integrations → Webhooks → New Webhook. Copy its new URL. Whoever creates the webhook needs appropriate access to the channel.
5. In the **new** GitHub repository, open Settings → Secrets and variables → Actions → New repository secret. Name it `DISCORD_WEBHOOK_URL` and paste the new webhook URL there. Never put this URL into code, chat or screenshots.
6. In the Actions tab, select Falconari Stockpile Report → Run workflow. Verify the report arrives in the correct Discord channel.

After the first successful report, the schedule runs every four hours at minute 17 (UTC). Times in the report are displayed in Prague time. GitHub may delay scheduled runs. The runner is capped at eight minutes per run. Six runs per day for a 31-day month can consume at most 1,488 runner minutes (plus manual runs and other account workloads); check the free quota and spending settings on the repository owner's account.

## Watched shops

- FalconariIronNR
- FalconariIronFE
- FalconariIronHC
- FalconariIronNTC
- FalconariIronNT2
- FalconariIronTot
- FishermansIronTM
- FalconariSupply
- FalconariSupply2
- FalconariSupply3

## Report

- Current goods, public stock and trading status for all ten shops.
- Low stock below 64 units and sold-out shops.
- Net quantity changes since the last successful observation.
- Changed goods and trading mode.
- Recorded sales during roughly the last four hours, separately from net stock changes. The market publishes only up to the ten most recent trades per item, so reported sales are a minimum, not a complete ledger. Manual runs can overlap.
- Missing or ambiguous shops are flagged; missing stock is not assumed to be zero.

The first run discovers actual goods by exact shop name (case-insensitive). A starting product is not assumed. No region is preferred because these shops may be spread across different regions; ambiguous matches are flagged. If a watched shop is absent on the first scan, recorded sales cannot be attributed without a verified region. Once known, regions are retained for sales attribution.

## Configure and test

Edit `shops.json` to add or remove names, set the stock threshold, or supply an optional starting product. For example:

```json
{"name":"NewShop123","initial_good":null}
```

Local test commands:

```sh
python -m pip install -r requirements.txt
python -m playwright install chromium
python -m unittest -v
python monitor.py --dry-run
```

The dry run prints without sending messages or saving state. A live end-to-end run needs access to the public Settlers market and Discord; verify it in the new GitHub repository. The monitor only reads the public site and does not edit anything in the game.
