# Cash Yields

A self-updating page that shows, every weekday morning, where cash should sit: three columns
(**Same day**, **Next day, no date**, and **By your date** with a date picker), each
ranked by net yield after the selected tab's taxes (Individual, SC trust, FL trust, Foundation),
with today's order cutoff and the date the cash is available on every row.

Same shape as the tripwires repo: `cash_yields.py` (engine) + `template.html` → `docs/index.html`,
`docs/data.json`, `history.json`, `changelog.json`, `state.json`.

## Run it

    pip install requests          # plus pdftotext (poppler-utils)
    python3 cash_yields.py
    open docs/index.html

GitHub Actions (`.github/workflows/cash-yields.yml`) runs it each weekday morning (three scheduled
starts, about 6:17, 7:17 and 9:17 a.m. Eastern in winter) and commits the output; GitHub Pages serves `docs/`.

## How it ranks

- Yields are compared at the two decimals they are published to. On a tie a fund ranks ahead of a bill, a
  deposit, then an ETF; then the safer tier, then the later cutoff.
- **Same day**: once a fund's cutoff has passed, the page moves the recommendation to the best fund still open.
- **By your date**: pick the date the cash is needed. Only bills maturing on or before it qualify. Ranking is
  on net dollars per $1M from the next business day to that date; after a bill matures the cash is assumed to
  sit in the Same-day pick. The card also shows the reinvestment rate at which rolling a shorter bill would
  match the recommended one.
- **Bill yields are indicative** (Treasury's closing bid-side rates), not purchase quotes.
- **Merrill's cutoffs and settlement days override the funds' own.** They come from the MyMerrill "Cash Management
  Solutions" page (behind the login, so they are entered by hand): per instrument, `merrill_cutoff` ("11:45"),
  `merrill_settlement` ("same" or "next") and `merrill_cutoff_verified` (ISO date). `merrill_settlement` decides whether a
  fund or deposit can appear in Same day. The page tags these "Merrill cutoff" and turns the tag amber once the verified
  date is more than 90 days old (`MERRILL_RECHECK_DAYS` in the engine, the only place that number is set). `merrill_account_types`
  and `merrill_advisory_only` are shown in a row's details; an instrument flagged advisory-only is excluded like an "IAP only" one. Instruments without them show the fund's own deadline, marked not verified. To re-check:
  save that page from the portal and update the three fields; do not commit the saved page (this repo is public).
- SC-taxable shares for the BlackRock and Fidelity funds come from the sponsors' 2025 tax letters (a prior-year
  proxy). Federated funds, ETFs and deposits use unverified estimates; each row says which.
- The change log compares each day with the previous day's run, so a second run on the same day rebuilds the
  day's entry rather than clearing it. It tracks the Same-day and Next-day picks and the dated pick 13 and 52
  weeks out.

## The Individual tab

The Individual tab has a tax settings panel: state of residence (SC or FL), filing status, federal bracket, SC bracket,
the 3.8% NIIT, and whether federal AGI is inside South Carolina's income-adjusted deduction phase-out range. Every change
recomputes net yields, dollars per $1M, all three rankings, the muni break-even and the bill comparison in the browser.
Selections are kept in the browser's local storage and are not sent anywhere; no income figure is entered.

    net = gross × (1 − fed share × (bracket + NIIT if ticked) − SC rate × (SC share + phase-out × fed share))

- These are marginal rates. The standard deduction only sets the "income before the standard deduction" ranges shown
  beside each bracket; it is never subtracted from a yield.
- The SC terms drop out for Florida. In the SC deduction's phase-out range each extra dollar of federal AGI removes
  maximum ÷ (end − start) dollars of the deduction, so that fraction of federally taxable income is taxed at the SC rate
  too, Treasury income included.
- The SC bracket is chosen by hand until SCDOR confirms the year's income threshold.
- The engine computes the same tab with `individual_defaults` from `config/tax.json`; that default profile is what the
  change log and alerts follow ("Individual (default settings)"). `individual_factor()` in the engine and `indFactor()`
  in the page must stay the same formula.

**Tax tables** live in `config/individual/<year>.json`, one file per tax year, and a year is offered only when it is listed
in `individual_active_years`. Old years stay on disk. Once a week the engine re-reads the official pages each file names
(IRS revenue procedure, IRS NIIT page, SCDOR rates), confirms the figures in use still appear there, and looks for a newer
tax year. It reports the result in the settings panel and raises a banner on a mismatch or a newer year. It never edits or
activates a table: to move to a new year, add its file, check it against the sources, then list the year.

## Where the numbers come from

| Data | Source |
|---|---|
| Money-fund 7-day yields, Preferred Deposit tiers, sweep rates | Merrill "Yields at a Glance" PDF |
| Daily sponsor yields | BlackRock cash product screener (TTTXX, TSTXX, TFDXX, TMCXX, MCSXX); Federated Hermes product API (UTIXX, FFTXX, UTPXX, FTFXX) |
| ETF yields | iShares SGOV page; State Street BIL page (30-day SEC yield, yield to maturity) |
| Bill yields | Treasury daily bill rates XML (coupon-equivalent) |
| Bill auctions | TreasuryDirect upcoming-auctions JSON |
| Holidays, early closes | SIFMA holiday schedule, cached weekly in `config/calendar.json` |
| Fund cutoffs | Federated Hermes fund pages (daily); BlackRock fact sheets (monthly); Fidelity from config |

A fund is ranked on whichever of the Merrill-sheet yield and the sponsor yield is newer (Merrill on
a tie). Fidelity has no public daily feed, so Fidelity funds use the Merrill sheet only. USFR has no
feed and shows "no data". **No yield is ever estimated**: an instrument with no fetched yield is
greyed and left out of the ranking, and when a feed fails the last good values are kept and a banner
says so.

## Config

- `config/instruments.json` — instruments, risk tiers, taxable shares, cutoffs, settlement notes.
- `config/tax.json` — trust and foundation rates, `max_risk_tier_recommended`, `iap_accounts`, and the Individual tab's
  default profile and active tax years. Shown in the page footer.
- `config/individual/<year>.json` — federal brackets, standard deductions, NIIT thresholds and state rules for individuals.
- `config/sources.json` — feed URLs.
- `manual/ICCRateSheet.pdf` — optional hand-saved Merrill sheet, used if the download fails.

## Alerts

Same module and secret names as tripwires (`SMTP_USER`, `SMTP_PASS`, `ALERT_EMAIL`, `PUSHOVER_USER`,
`PUSHOVER_TOKEN`, `SITE_URL`). An alert goes out when a Recommended pick changes or the muni test
flips. With no secrets set, nothing is sent.

## Testing switches

    CY_BREAK=merrill,federated python3 cash_yields.py     # force feeds to fail
    CY_NOW=2026-11-13T09:00 python3 cash_yields.py        # pretend it is this Eastern time

`CY_BREAK` accepts: merrill, treasury, auctions, sifma, blackrock, federated, ishares, ssga, tax.
`CY_TAXCHECK=1` forces the weekly tax-source check to run now.
