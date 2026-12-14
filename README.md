# MLcoursera.al

> **Archived Learning Repository:** Coursework from Andrew Ng's *Machine Learning* course on Coursera (2019), implemented in MATLAB / GNU Octave.

## Scope

This repository contains **Exercise 1: Linear Regression** (`ex1`), covering single-variable linear regression with gradient descent and starter templates for multi-variable linear regression.

## Repository Contents

### Implemented (Single-Variable Linear Regression)

- [`warmUpExercise.m`](warmUpExercise.m) — Returns a 5×5 identity matrix (`eye(5)`).
- [`plotData.m`](plotData.m) — Plots training data (`x` vs. `y`) with red crosses (`'rx'`) and labeled axes.
- [`computeCost.m`](computeCost.m) — Computes the linear regression cost function $J(\theta) = \frac{1}{2m} \sum (X\theta - y)^2$.
- [`gradientDescent.m`](gradientDescent.m) — Performs batch gradient descent updates on $\theta$ and records cost history.

### Starter Templates (Multi-Variable Linear Regression — Unimplemented)

- [`featureNormalize.m`](featureNormalize.m) — Starter stub for feature normalization.
- [`computeCostMulti.m`](computeCostMulti.m) — Starter stub for multi-variable cost calculation.
- [`gradientDescentMulti.m`](gradientDescentMulti.m) — Starter stub for multi-variable gradient descent.
- [`normalEqn.m`](normalEqn.m) — Starter stub for the closed-form normal equation.

### Driver Scripts & Datasets

- [`ex1.m`](ex1.m) — Main driver script for single-variable linear regression (warm-up, plotting, cost, gradient descent, and cost surface/contour visualization).
- [`ex1_multi.m`](ex1_multi.m) — Driver script for multi-variable linear regression and normal equations.
- [`ex1data1.txt`](ex1data1.txt) — Single-variable dataset (97 examples: city population in 10,000s vs. profit in $10,000s).
- [`ex1data2.txt`](ex1data2.txt) — Multi-variable dataset (47 examples: house size in sq-ft, bedrooms, and price).

### Submission Helpers & Third-Party Libraries

- [`submit.m`](submit.m), [`lib/submitWithConfiguration.m`](lib/submitWithConfiguration.m), [`lib/makeValidFieldName.m`](lib/makeValidFieldName.m) — Coursera assignment submission scripts.
- `lib/jsonlab/` — Bundled [JSONLab](lib/jsonlab/README.txt) library for JSON encoding/decoding (BSD-licensed; see [`lib/jsonlab/LICENSE_BSD.txt`](lib/jsonlab/LICENSE_BSD.txt)).

## Running Locally

Open MATLAB or GNU Octave in the repository root and run:

```matlab
ex1
```

## License

This repository is licensed under the [MIT License](LICENSE). Third-party files in `lib/jsonlab/` remain under their respective BSD license ([`lib/jsonlab/LICENSE_BSD.txt`](lib/jsonlab/LICENSE_BSD.txt)).
