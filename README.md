# Gas Price Prediction Using Learning with Experts

[View on GitHub](https://github.com/DeclanHealy/gas-price-prediction)

## Overview

This project applies **online learning and the Learning with Experts framework** to weekly gasoline price prediction.

The goal is to predict the next week's gas price by combining the predictions of multiple experts, each using a different strategy to identify price movements and trends. Rather than relying on a single prediction method, the project implements and compares several online learning algorithms that adaptively assign weights to experts based on their historical performance.

The project also investigates how different learning rates, unknown time horizons, and the ability to switch between experts affect prediction accuracy.

## Prediction Experts

The model uses eight experts, each generating a prediction based on historical gasoline prices:

1. **Previous Week's Price:** Predicts that next week's price will equal the most recent observed price.
2. **Past-Week Trend:** Uses the recent weekly price movement to predict the next price.
3. **Past-Month Trend:** Uses the price trend over the past month.
4. **Three-Month Average:** Adjusts the most recent price slightly toward the average price over the previous three months.
5. **One-Year Average:** Adjusts the most recent price slightly toward the average price over the previous year.
6. **Year-Over-Year Change:** Uses the proportional change between the current price and the price from the same period one year earlier.
7. **Three-Month Regression:** Uses a linear regression model fitted to the previous three months of prices.
8. **One-Year Regression:** Uses a linear regression model fitted to the previous year of prices.

Each expert produces an independent prediction. The learning algorithms determine how much weight to assign to each expert based on its performance over time.

## Learning Algorithms

The project implements and compares several algorithms for combining expert predictions.

| Algorithm | Description |
|---|---|
| Follow the Regularized Leader (FTRL) | Selects weights based on cumulative historical loss and regularization. |
| Regret Matching (RM) | Adjusts the probability assigned to each expert based on positive regret. |
| Regret Matching Plus (RM+) | Uses a nonnegative cumulative regret update to improve upon standard regret matching. |
| Multiplicative Weights Update (MWU) | Updates expert weights multiplicatively based on their observed losses. |
| Online Projected Gradient Ascent (OPGA) | Updates weights through gradient-based optimization while maintaining a valid probability distribution. |

The algorithms use historical prediction errors to adapt their weights, allowing better-performing experts to receive greater influence on future predictions.

## Learning Rate Experiments

The project examines how different approaches to selecting the learning rate affect algorithm performance.

Three approaches are compared:

- **Known Time Horizon:** Selects a learning rate using the total number of prediction rounds in advance.
- **Doubling Trick:** Handles an unknown time horizon by dividing the prediction process into progressively larger phases and restarting the algorithm at each phase.
- **Decreasing Learning Rate:** Uses a learning rate that decreases over time while retaining cumulative historical information.

These experiments compare the practical performance of different learning rate strategies when the total number of prediction rounds is either known or unknown.

## Switching Experts

In addition to combining experts through weighted predictions, the project investigates algorithms that can adapt to changes in which expert performs best.

The switching experiments include:

- **Basic Follow the Leader (FTL):** Selects the expert or strategy with the lowest cumulative historical loss.
- **Linear FTL:** Uses a linear switching penalty to control how frequently the selected expert changes.
- **Logarithmic FTL:** Uses a logarithmic switching penalty.
- **Fixed Share:** Allows the algorithm to distribute some probability among alternative experts, making it possible to adapt when the best-performing expert changes.
- **Optimal k-Switching:** Uses dynamic programming to find the best sequence of experts subject to a limit on the number of switches.

The optimal k-switching algorithm provides a hindsight benchmark: it identifies the lowest-loss sequence of experts possible when the entire sequence of actual prices is known.

This makes it possible to compare online algorithms against the performance of an idealized strategy that has access to future information.

## Experiments and Visualizations

The program runs a series of experiments and generates eight visualizations.

| Output File | Description |
|---|---|
| `showcase_1_experts.png` | Compares the prediction accuracy of the eight individual experts. |
| `showcase_2_methods.png` | Compares the prediction performance of the implemented learning algorithms. |
| `showcase_3_cumulative_loss.png` | Displays cumulative loss over time. |
| `showcase_4_weights.png` | Shows how the algorithms adjust the weights assigned to individual experts. |
| `showcase_5_known_vs_unknown_T.png` | Compares learning rate strategies for known and unknown time horizons. |
| `showcase_6_learning_rates.png` | Examines the effect of different learning rate choices. |
| `showcase_7_k_switching.png` | Compares online switching algorithms with optimal k-switching benchmarks. |
| `showcase_8_switching_timeline.png` | Displays how the selected experts change over the prediction period. |

## Technologies

- **Python** — Main programming language
- **NumPy** — Numerical computations and array operations
- **SciPy** — Numerical optimization
- **Matplotlib** — Data visualization and experimental results

## Installation and Setup

Clone the repository:

```bash
git clone https://github.com/DeclanHealy/gas-price-prediction.git
cd gas-price-prediction
```

Install the required dependencies:

```bash
pip install numpy scipy matplotlib
```

## Data

The program reads historical gasoline price data from a CSV file named `gasData.csv`.

The expected CSV format contains two columns:

| Column | Description |
|---|---|
| Date | Date associated with the observed gasoline price |
| Price | Recorded gasoline price |

The observations should be arranged chronologically, with the earliest observation first.

The model uses historical observations to generate predictions for subsequent weeks. It requires an initial history period before beginning its predictions so that the experts have enough data to operate.

## Running the Project

After installing the dependencies and placing `gasData.csv` in the project directory, run:

```bash
python gasPrediction.py
```

The program loads the historical data, runs the prediction experiments, compares the algorithms, and generates the visualization files in the project directory.

## Evaluation

Prediction performance is evaluated using **Mean Absolute Error (MAE)**.

For a sequence of \(T\) predictions, MAE is calculated as:

\[
MAE = \frac{1}{T}\sum_{t=1}^{T}|p_t-\hat{p}_t|
\]

Where:

- \(p_t\) is the actual gasoline price at time \(t\).
- \(\hat{p}_t\) is the predicted gasoline price at time \(t\).
- \(T\) is the total number of prediction rounds.

A lower MAE indicates more accurate predictions.

Using MAE allows the project to compare individual experts, weighted prediction algorithms, and switching strategies using the same evaluation metric.

## Project Focus

This project explores the practical application of online learning algorithms to time-series prediction. Its primary focus is not simply predicting gasoline prices, but understanding how different methods for combining experts perform when the underlying data changes over time.

In particular, it investigates:

- How effectively online learning algorithms identify and prioritize strong prediction experts.
- How different learning rate strategies affect cumulative prediction error.
- How algorithms perform when the total prediction horizon is unknown.
- Whether allowing an algorithm to switch between experts improves prediction accuracy.
- How closely online algorithms approach the performance of hindsight-optimal switching strategies.
