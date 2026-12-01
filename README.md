# Evaluating Bias in Sports Analytics Models

**How AI learns from a tilted field**

Companion notebook to my talk at the USC Trojans Sports Research Lab.

Bias rarely starts in the algorithm. It starts with human decisions about who got scouted, who got minutes, who got a chance. A model trained on those outcomes learns those decisions too, and then calls them patterns.

[`bias_in_sports_models.ipynb`](bias_in_sports_models.ipynb) walks through the four places bias enters a sports analytics pipeline, using a simulated draft so every result can be checked against a known truth.

| Stage | What the simulation shows |
| --- | --- |
| Missing from the data | Small programs produce 30% of the talent but get 11% of draft picks. Scouts find 65% of big program stars and 26% of small program stars. |
| Embedded in the data | At the same draft pick, small program players get fewer minutes, so career stats partly measure opportunity, not talent. |
| Hidden by the metrics | Overall accuracy is about 98% either way. Split by group, scouts find 73% of big program stars and 15% of small program stars. |
| Amplified after deployment | Retrained on its own picks, the model's weight on "big program" more than doubles over 15 seasons, and small programs fall to about 12% of picks. |

Removing the school variable restores small programs to their 30% share in this simulation. In real data, proxies like conference or strength of schedule can carry the same signal, so the durable fix is to measure performance by group every time and ask where the labels came from.

## Run it

```bash
pip install numpy pandas scikit-learn matplotlib jupyter
jupyter notebook bias_in_sports_models.ipynb
```

All data is simulated with fixed seeds. No real player data is used.

## The question

**Who is missing from your data, and what decision kept them out?**
