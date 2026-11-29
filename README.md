# Graph Neural Networks for Implied Volatility Surfaces

Code and manuscript for a graph-based approach to reducing arbitrage violations in implied volatility surfaces (IVS). Each daily option chain is converted into a graph whose nodes are contracts and whose edges encode moneyness (smile) and calendar (maturity) relations. A GATv2 network is trained with an arbitrage-regularised objective.

Status: research code under revision for submission to *Engineering Applications of Artificial Intelligence*.

## Repository layout

```
volatility_gnn_v15.ipynb   Original research notebook (full pipeline, AAPL and SPY)
paper/
  main.tex                 Manuscript (Springer sn-jnl class)
  REVISION_CHECKLIST.md    Reviewer and co-author feedback and status
LICENSE
```

Planned: move the notebook logic into a `volatility_gnn/` Python package with `data`, `graphs`, `models`, `baselines`, `metrics` modules and scripts for each table. Not done yet.

## Data

Both datasets are public Kaggle releases by K. Graupe. They are not redistributed here.

- AAPL option chains, Q1 2016 to Q1 2023
- SPY option chains, Q1 2020 to Q4 2022

## Environment

Tested against the library versions pinned in the notebook. A pinned `requirements.txt` will be added with the package refactor.

Main dependencies: PyTorch, PyTorch Geometric, SciPy, scikit-learn, NumPy, pandas.

## Reproducing the paper

Not yet reproducible from scripts; the results currently come from the notebook. The manuscript states the seeds (42) and the chronological split used.

## Citation

Citation details will be added on publication.

## License

See [LICENSE](LICENSE).
