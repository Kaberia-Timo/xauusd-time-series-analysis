# Data provenance

Source: Dukascopy historical XAUUSD BID candles, exported with `dukascopy-node@1.52.0`. The request used D1 and H1 timeframes, UTC offset zero, and provider volume where available. Source timestamps are Unix epoch milliseconds. Cleaned timestamps are UTC candle starts. Prices are in USD per troy ounce. Provider volume is feed-specific.

Eight-hour bars require all eight hourly starts inside a UTC block. Each retained candle uses the first open, maximum high, minimum low and last close. The coverage and reconciliation tables document exclusions and verify the aggregation against the hourly records.

Provider documentation: https://www.dukascopy-node.app/output-formats

The included data are third-party source exports and derived coursework datasets.
