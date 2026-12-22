# What the replay showed

The October 2026 review reconstructed 19 signals several days after the fact. Three won. Across all 19 signals, the model's average predicted chance of winning was 54.1%. There were no verified fills, and the experiment never reached its required coverage.

At one share per signal, the whole replay came out **$0.073 ahead** using the observed asking prices, modeled fees and a $0.02 buffer. One more cent of cost on each signal would have wiped out that return.

Four problems showed up in the review:

- The live feature files were missing 17 of the 39 inputs the model expected.
- Historical changes in US temperatures were expressed in Fahrenheit, while pretraining used Celsius.
- The training set covered 09:00, 12:00 and 15:00. Live scoring ran throughout the day.
- Some stale or invalid order books passed the quote checks.

Development stopped after that review. Those issues are still in the code, so the replay isn't evidence of a tradable edge.
