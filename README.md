# Polymarket Weather Alpha Tester

Could airport weather observations tell you anything useful about the price of a daily high on Polymarket? This repo records forecasts, station readings and market prices for Amsterdam, London, Los Angeles and New York.

The project stopped in October 2026. No real orders were placed. Replaying the recorded signals didn't establish a tradable edge. The [results](docs/RESULTS.md) explain how little it took to wipe out the paper return and which inputs were missing.

To try the CLI and run the tests on Windows, use Python 3.11 or newer:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[all,dev]"
weather-alpha --help
python -m pytest -q
```

The checkout doesn't include the original data or fitted models. If you want to collect fresh observations, copy [.env.example](.env.example) to `.env` and fill in the settings for the providers you use. The Weather Underground collector also needs Chromium: `python -m playwright install chromium`.

[MIT license](LICENSE).
