# Bid Landscape Simulator

Most programmatic bidders pay the advertiser's bid, or the floor, to try to win impressions. This demo shows why you should only bid what it takes to win *enough* auctions, and how a bidder can learn that price safely when the market keeps moving.

Open `index.html` in a browser. It is one self-contained file with no build step.

## What you can do

- **Explore the win-rate curve.** Pick a supply type (CTV, open-web display, mobile app), drag the max bid and the target win rate, and see the lowest bid that still hits the target and the savings versus bidding the max.
- **Run 24 hours.** Clearing prices drift every hour, with a demand jump at 14:00. The bidder can't see the true curve. It learns it from its own wins and losses with a one-parameter extended Kalman filter, adds a safety margin that grows with uncertainty, and falls back to the max bid until it is confident.

## How it works

1. **Predict the price.** Win probability is modeled as `p = sigmoid((ln(bid) - x) / s)`, where `x` is the log median clearing price of the segment and `s` its spread.
2. **Invert it.** The bid that reaches target win rate `t` is `exp(x + s * logit(t))`, capped at the advertiser's max bid.
3. **Learn it online.** Each hour the filter updates its estimate of `x` from wins over bids, with process noise for drift. When the estimate's standard deviation is above a gate, the bidder bids the max.

## Notes

All data is synthetic and for illustration. Auctions are first-price, so the winner pays its bid.
