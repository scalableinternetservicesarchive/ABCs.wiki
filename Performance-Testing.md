# Aspects Tested
- [ ] User querying stocks (**due Nov. 6th**)
- [ ] User favoriting stocks (**due Nov. 6th**)
- [ ] Critical path (**due Nov. 13th**)
    - [ ] See how vertical scaling helps
    - [ ] Test on medium-large DB (~10,000 records)

# Aspects to Test
## User querying stocks
* Should hit current price, historical prices, and sentiment data (graph)
* Need to test with cache hits and cache misses

## User favoriting stocks
* Favorite stocks
* Unfavorite stocks

## Critical path
* User logs in
* User queries a stock
* User favorites that stock
* User queries a favorited stock
* User unfavorites that stock
* User logs out