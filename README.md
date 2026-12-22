# Polymarket Weather Alpha Tester

For New York, the temperature in this project comes from LaGuardia. The recorder saves that station's observations alongside forecasts and prices for Polymarket's daily high. It does the same for [Schiphol, London City and Los Angeles International](config/stations.yaml).

I stopped the experiment in October 2026. Of the 19 signals reconstructed after the fact, three won. At one share per signal the whole replay came out $0.073 ahead; another cent of cost per signal would have put it in the red. No real orders were placed. The [results](docs/RESULTS.md) have the assumptions and the problems with the data.

The original recordings and fitted models aren't in the repo. You can still run the CLI and tests. On Windows, with Python 3.11 or newer:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[all,dev]"
weather-alpha --help
python -m pytest -q
```

If you want fresh readings, copy [.env.example](.env.example) to `.env` and fill in the settings for the providers you plan to use. For the Weather Underground collector, you'll also need `python -m playwright install chromium`.

[MIT license](LICENSE).
