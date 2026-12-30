# Venue & Catering Yield Analyst

A one-page analyst for a Gauteng event venue and catering business. It reads three CSV exports — ad spend, the inquiry and quote log, and the event profit sheets — and answers four questions from those files only:

1. How much work did we lose by replying later than a day?
2. Which halls and event types make the most profit after food waste, staffing and maintenance?
3. Which lead sources bring in booked work, and what does each one cost us?
4. Where are food waste and maintenance quietly eating our margin?

Built from the "Industry 4: Event Venues, Boutique Conferencing & Corporate Catering" spec in the Gauteng Outreach Pack.

## Running it

Open `index.html`. One self-contained file: no build step, no dependencies, no network calls, no sign-in. The built-in sample (120 days, five halls and kitchens, fictional and clearly labelled) loads first; "Load your own exports" reads your three CSVs in the browser and never uploads them.

## Expected columns

`marketing_spend.csv`: date, division, channel, campaign, spend_zar
`inquiries_quotes.csv`: quote_id, date, channel, event_type, suburb_or_hall, guest_count, quoted_value_zar, status, response_time_hrs
`events_pnl.csv`: event_id, quote_id, event_date, event_type, suburb_or_hall, revenue_zar, food_bev_cost_zar, waste_cost_zar, staffing_logistics_zar, maintenance_deduction_zar, net_profit_zar

Column names are matched loosely (case, spaces and underscores ignored, a few aliases accepted). A file missing a required column is rejected with the column named.

## Rules the page follows

- Net profit per event = revenue − food and beverage − waste − staffing and logistics − maintenance. Rent and owner drawings are not in these exports.
- Quoted value is pipeline and is never counted as revenue; a booked quote is booked value until its event sheet exists.
- An event sheet missing a waste or maintenance figure is excluded from margin and counted in Data checks.
- Reply speed comes from the inquiry's response time; lost value is what those inquiries were quoted.
- Lead sources are counted as bookings, not repeat clients, because the inquiry export has no client name.
- Where a figure cannot be computed, the page names the missing field instead of estimating one.

## Note on the spec

The spec asks which channels convert into repeat corporate clients or bundled hotel and bar upsells. Its `inquiries_quotes.csv` carries no client or company name and no upsell field, so neither half of that question can be answered: the same corporate account booking three times counts as three bookings. The page reports bookings, booked value and cost per booking, and says plainly that repeat business cannot be counted from these exports.
