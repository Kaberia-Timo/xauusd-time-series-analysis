# XAUUSD time-series analysis

An MSc Time Series Analysis practical comparing daily and complete eight-hour gold/USD BID candles from Dukascopy. The study window is 15 December 2021 through 15 December 2026 inclusive, in UTC.

## Findings

- The cleaned sample contains 1,556 daily candles and 2,582 complete eight-hour candles.
- The 00:00 and 08:00 UTC intervals each have 1,291 complete candles. The 16:00 UTC interval has no complete candles under the eight-hour rule.
- ADF and KPSS give evidence against level stationarity for both closing-price series and are consistent with level stationarity for log returns.

## Files

| Path | Contents |
|---|---|
| [Notebook](notebooks/XAUUSD_Time_Series_Practical_Completed.ipynb) | Executed Python notebook with tables and plots |
| [Word report](report/XAUUSD_Practical_Report.docx) | Methods, findings and comparative discussion |
| [Cleaned data](data/cleaned/) | Daily and eight-hour OHLC and the audited hourly inputs |
| [Source exports](data/raw/) | Dukascopy BID exports used for this run |
| [Figures](results/figures/) | Ten labelled analysis figures |
| [Tables](results/tables/) | Quality audit, UTC coverage, candle reconciliation and statistical results |

## Reproduce the analysis

1. Upload the notebook to Google Colab.
2. In Setup, set the optional student details. Keep `SOURCE_MODE = "download"` to acquire data through Node.js and `dukascopy-node@1.52.0`, or set it to `"upload"` and select both CSVs from `data/raw/` when prompted.
3. Run all cells. The notebook writes its CSVs, figures and report to `xauusd_submission/` and offers a ZIP of the outputs.

For local Jupyter, install `requirements.txt`, create `xauusd_source/` beside the notebook and copy both raw CSVs into it. Select upload mode in Setup and run from the first cell. The notebook uses the local files when both are already present.

The provider metadata, price side, timestamp conventions and data-use notes are in [Data provenance](data/README.md).
