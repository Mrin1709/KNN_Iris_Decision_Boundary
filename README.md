🧠 KNN on Iris Dataset – Decision Boundary & Distance Metrics

This project explores how k-Nearest Neighbors (KNN) behaves with different values of k and distance metrics, using the Iris dataset. It also visualizes decision boundaries using selected feature pairs.

📌 Objectives

Train KNN classifiers with different k values

Analyze how predictions change when k increases

Plot decision boundaries for visual comparison

Compare distance metrics:

Euclidean

Manhattan

Minkowski

Chebyshev

Evaluate model performance using:

Predictions

Accuracy scores

🔍 Key Insights
Effect of Increasing k

Predictions use more neighbors

Model becomes:

smoother

less sensitive to noise

simpler decision boundaries

Very large k → risk of underfitting

Summary:

small k → flexible, complex

large k → stable, simple

| Metric      | Property                  | Effect                             |
| ----------- | ------------------------- | ---------------------------------- |
| Euclidean   | straight-line distance    | circular neighborhoods             |
| Manhattan   | grid/axis distance        | diamond-shaped, sensitive to scale |
| Chebyshev   | max coordinate difference | square boundaries                  |
| Minkowski p | generalized form          | boundary changes smoothly          |


📊 Decision Boundary Visualization

The notebook plots boundaries using two normalized Iris features.
Decision boundaries illustrate how k affects classification complexity.

k = 1 → most complex boundary (overfits)

k = 5 → balanced

k ≥ 9 → very smooth boundaries

⚙️ Recommended Configuration

Based on experiments:

k between 5–9

Distance metric: Euclidean

Scaled/normalized features

Provides:

good generalization

smooth boundaries

balanced bias–variance trade-off

| File                               | Description                                               |
| ---------------------------------- | --------------------------------------------------------- |
| `KNN_Iris_Decision_Boundary.ipynb` | Notebook implementing KNN, scaling, plotting & evaluation |
| `README.md`                        | Explanation of concepts, results, and recommendations     |


✨ Future Improvements

Test more distance weights

Use cross-validation to choose optimal k

Add feature selection comparisons
