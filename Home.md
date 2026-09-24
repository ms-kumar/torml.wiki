# torml Wiki

`torml` is a scikit-learn-style machine learning library implemented from
scratch with [PyTorch](https://pytorch.org/) (`torch.Tensor`, `torch.linalg`)
as its numerical backend, instead of NumPy/SciPy.

- Repository: https://github.com/ms-kumar/torml
- License: MIT
- Release notes: [`RELEASES.md`](../blob/main/RELEASES.md)
- Contributing: [`CONTRIBUTING.md`](../blob/main/CONTRIBUTING.md)

## Install

```bash
pip install -e .
pip install -e ".[test]"   # pytest
pip install -e ".[doc]"    # sphinx docs
```

With [uv](https://docs.astral.sh/uv/):

```bash
uv sync --extra dev --extra test
uv run pytest
uv run pre-commit run --all-files
```

## Quickstart

```python
import torch
from torml.linear_model import LinearRegression

X = torch.randn(50, 3)
y = X @ torch.tensor([1.0, 2.0, -1.0]) + 0.1

model = LinearRegression().fit(X, y)
model.predict(X[:5])
```

## Modules

| Module | Status | Contents |
| --- | --- | --- |
| `torml.base` | done (Phase 1) | `BaseEstimator`, `clone`, mixins, `check_estimator` |
| `torml.utils` | done (Phase 1) | validation, random state, tags, masks |
| `torml.metrics` | done (Phase 2) | `accuracy_score`, `mean_squared_error`, `r2_score` |
| `torml.linear_model` | done (Phase 2) | `LinearRegression`, `LogisticRegression` |
| `torml.model_selection` | done (Phase 2) | `train_test_split`, `KFold`, `cross_val_score` |
| `torml.preprocessing` | done (Phase 2) | `StandardScaler`, `MinMaxScaler`, `LabelEncoder`, `OneHotEncoder` |
| `torml.neighbors` | done (Phase 3) | `KNeighborsClassifier`, `KNeighborsRegressor` |
| `torml.naive_bayes` | next | `GaussianNB` (planned) |

## Branches

- `main` — integration (CI green).
- `Phase0` — repo scaffold milestone (frozen).
- `Phase1` — `base` + `utils` milestone (frozen).
- `Phase2` — first vertical slice milestone.
- `Phase3` — active development.

Each phase builds on the previous one: `Phase0 ⊂ Phase1 ⊂ Phase2 ⊂ Phase3`.

## Pages

- [[Estimator conventions]] — `fit`/`predict`/`transform`/`score`, hyperparameters vs learned attributes.
- [[Validation utilities]] — `check_array`, `check_X_y`, `check_is_fitted`, `check_random_state`.
