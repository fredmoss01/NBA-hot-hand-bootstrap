# Is the hot hand real? NBA shots and the bootstrap

Course project in Advanced Machine Learning (DABN14) at Lund University, by Frederik Nielsen and Martina Henning.

## About the project

Many players and fans believe in the "hot hand", the idea that a player who has just made a shot is more likely to make the next one. This project tests that idea on more than a million NBA shots from open play in the five regular seasons 2021-22 to 2025-26.

For each player we compare how often he scores right after k made shots in a row with how often he scores right after k missed shots in a row, for k = 1, 2 and 3. The difference is corrected for the streak selection bias described by Miller and Sanjurjo (2018), and its uncertainty is estimated with the bootstrap. A permutation test checks whether the order of the shots inside each game is random.

## Research questions

1. Does the estimated hot-hand effect change depending on the number of consecutive made or missed shots?
2. Are the observed shooting tendencies statistically significant, or can they be explained by random variation?
3. Is the estimated hot-hand effect consistent across individual NBA seasons?
4. What is the estimated hot-hand effect when only three-point shots are taken into account?
5. How are the estimated hot-hand effect and the conclusions influenced by the choice of method?

## Methods

- **Hot-hand number.** For each player, the share of makes after k makes in a row minus the share of makes after k misses in a row. Streaks do not continue from one game to the next.
- **Bias correction.** A parametric bootstrap makes 200 copies of each player with no hot hand and the same make rate. Their average hot-hand number estimates the bias, which is subtracted from the player's real number.
- **Bootstrap.** Players are resampled with replacement 1000 times. This gives the bootstrap standard error, the 95% basic bootstrap confidence interval and the standard normal bootstrap confidence interval.
- **Permutation test.** The makes and misses inside each game are shuffled 1000 times. The test is two-sided, with one p-value for each direction.
- **Multiple testing.** 21 permutation tests are run in total, and the Bonferroni method is applied.

## Results in short

- We found no sign of a hot hand. On average, players made 1 to 3 percentage points fewer shots right after makes than right after misses. This is clear for k = 1 and k = 3 and borderline for k = 2.
- Most seasons point the same way. 11 of 15 season intervals lie clearly below 0, and none lies above 0.
- For three-point shots alone there is no clear difference in either direction.
- The basic and the normal bootstrap interval give the same conclusions. After the Bonferroni correction, 2 of the 9 permutation test rejections remain.
- Game data mix shooting skill with shot choice and defense, so a real hot hand could still be hidden.

The full analysis and discussion are in the report.

## Data

The shot data comes from the public repository [shufinskiy/nba_data](https://github.com/shufinskiy/nba_data), which collects the NBA's official shot data from stats.nba.com. The notebook uses the files

```
shotdetail_2021.tar.xz
shotdetail_2022.tar.xz
shotdetail_2023.tar.xz
shotdetail_2024.tar.xz
shotdetail_2025.tar.xz
```

where `shotdetail_2021` is the 2021-22 season and `shotdetail_2025` is the 2025-26 season. The files are not included in this repository. Download them from shufinskiy/nba_data and put them in the same folder as the notebook.

## How to run the code

1. Install Python with the packages `numpy`, `pandas` and `matplotlib`.
2. Put the five data files in the same folder as the notebook.
3. Open `Hot hand project code 3.0.ipynb` and run the cells from top to bottom.

The random numbers start from a fixed seed, so the results can be repeated. The full run takes a while, because of the 200 copies per player, 1000 bootstrap draws and 1000 permutations in every analysis.

## Notebook contents

1. The functions
2. Analyses 1 to 3 (all shots, k = 1, 2 and 3)
3. Three-point shots only
4. Each season on its own
5. Shot distance after makes and after misses

## References

- Daks, A., Desai, N., & Goldberg, L. R. (2017). Do the Golden State Warriors have hot hands? arXiv preprint 1706.03442.
- Gilovich, T., Vallone, R., & Tversky, A. (1985). The hot hand in basketball. On the misperception of random sequences. *Cognitive Psychology, 17*, 295–314.
- James, G., Witten, D., Hastie, T., Tibshirani, R., & Taylor, J. (2023). *An introduction to statistical learning with applications in Python*. Springer.
- Miller, J. B., & Sanjurjo, A. (2018). Surprised by the hot hand fallacy? A truth in the law of small numbers. *Econometrica, 86*(6), 2019–2047.
