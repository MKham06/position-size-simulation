# How Much Should I Put in One Stock?

**A Monte Carlo simulation of position sizing before a clinical trial result**

I owned EyePoint (EYPT), a biotech stock that fell 67% in one day after a failed drug trial. This project asks the question I should have asked first: how much of my money could I put in this stock without losing more than I'm comfortable with?

I set my limit at 20%. With $1,000 in total, that means never losing more than $200 on this one stock.

## The answer

**Up to about 22% of my money**, or $220 out of $1,000. Past that point, the risk climbs fast.

That number assumes the worst possible crash is 90%. A stock can go all the way to zero, so if I want a limit that holds no matter what, it's **20%**, or $200.

## Why normal days weren't enough

First I simulated only normal days, using EyePoint's typical daily move of 4.4% before the crash. Across 10,000 fake years, the worst single day was about -22%. None of them came close to the real 67% crash.

Normal days don't account for one-time events like a trial result, so I had to add the trial myself.

## Adding the trial

![500 possible futures for EyePoint](futures.png)

Each line is one possible future. On day 100 the trial result comes out:

- **It passes (green):** the stock jumps about 55%
- **It fails (red):** the stock drops a random amount between 40% and 90%

Everything is grey before day 100 because the price couldn't tell you which way it would go.

## How much is too much

![Chance of losing more than 20% by position size](position_size.png)

I ran the trial 10,000 times for each amount and counted how often I would lose more than 20% of my money.

| Share of my money in the stock | 45% chance of failing | 55% chance of failing |
|---|---|---|
| 10% | 0% | 0% |
| 20% | 0% | 0% |
| 22% | 0% | 0% |
| 23% | 2.5% | 3.1% |
| 25% | 8.9% | 10.8% |
| 30% | 20.8% | 25.3% |
| 40% | 36.2% | 43.9% |
| 50% | 45.4% | 55.3% |

Both lines start rising at the same spot. How far the stock can fall decides the safe amount. How often the trial fails only decides how quickly the risk grows after that.

**Checking it by hand:** 20% ÷ 90% = 22.2%, which matches where the lines leave zero. For a 25% position, I worked out a 9% chance on paper and the simulation gave 8.9%.

## My assumptions

| Assumption | Value | Why |
|---|---|---|
| Chance the trial fails | 45% | About 55% of Phase 3 programs advanced from 2014 to 2023 |
| Higher chance, as a test | 55% | An older study found only about 45% of eye drugs in Phase 3 went on to be approved |
| Drop if it fails | 40% to 90% | My own range, chosen to cover EyePoint's two real crashes of 67% and 85% |
| Jump if it passes | 54.82% | The jump that makes it an even bet at a 45% chance of failing and a 67% drop |

## Limitations

- The results depend on my assumptions. A different crash range would give a different limit.
- I chose the crash range after seeing what really happened, so I had information I wouldn't have had at the time.
- The rest of the money is treated as cash that doesn't move.
- The position size results only look at the day of the trial result, not the normal days around it.

## Tools

Python, NumPy, matplotlib, Google Colab

## Sources

- [Umbrex: Phase 3 success rates, citing Citeline (2024)](https://umbrex.com/benchmarks/pharmaceutical-industry/probability-of-success/)
- [Retinal Physician: Phase 3 results for eye drugs, citing BIO (2016)](https://www.retinalphysician.com/issues/2017/novdev/subspecialty-news/)
- [FinScans: EyePoint's August and October 2026 crashes](https://finscans.com/news/2026/12/03/eyepoint-faces-securities-class-action-following-failed)
- [My EyePoint risk analysis](https://github.com/MKham06/Eyepoint-risk-analysis), where the 4.4% comes from

*This is a personal learning project, not investment advice.*
