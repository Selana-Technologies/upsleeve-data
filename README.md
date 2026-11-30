# Upsleeve card data

Card catalog used by the Upsleeve iOS app: earn rates by purchase type, annual fees, foreign transaction fees, benefits, and terms for about 110 US credit cards.

The app downloads `card-catalog.json` on launch and uses it when its `version` is newer than the copy built into the app. Changes here reach the app without a new build.

## Updating

1. Edit `card-catalog.json`.
2. Set `version` to today's date (`yyyy-MM-dd`). The app ignores a file whose version is not newer than what it has.
3. For each card you checked, set `verified` to today's date and keep `sourceURL` pointing at the issuer's card page.
4. Commit to `main`. The app picks it up on its next launch (GitHub can take a few minutes to serve the new file).

## Fields

- `currencies`: reward currencies with a default value in cents per point
- `cards[].base`: points (or percent, for cash back) per dollar on everything else
- `cards[].bonus`: rates by purchase type, such as `dining`, `grocery`, `flights_direct`, `portal_hotels`
- `cards[].brands`: rates at a specific airline, hotel group, or store
- `cards[].rotations`: quarterly rotating bonuses with dates
- `cards[].benefits`, `cards[].terms`: plain-language notes shown in the app
- `cards[].verified`: the day the entry was checked against the issuer's page; missing means not checked

## Disclaimer

Rates and benefits change. This data is checked against issuer websites on the dates shown but may be out of date or wrong. Confirm with the issuer before relying on it. Not financial advice.
