# 🌱 Sugarcane Cultivation Analysis and Agricultural Land Resource Optimization System

## 📌 Project Overview

The **Sugarcane Cultivation Analysis and Agricultural Land Resource Optimization System** is an AI-powered agricultural data analytics project designed to analyze district-wise and seasonal sugarcane cultivation patterns across Karnataka, India.

The system integrates Machine Learning, Deep Learning, Artificial Immune System (AIS), and Particle Swarm Optimization (PSO) to estimate corrected sugarcane cultivation areas, analyze agricultural land utilization, and evaluate nature-inspired optimization techniques.

The project compares multiple predictive approaches against a transparent statistical baseline to assess their effectiveness in agricultural data analysis.

---

## 📊 Model Performance Visualization

![Sugarcane Cultivation Model Accuracy Comparison](accuracy_graph.png)

The accuracy graph represents the tolerance-based regression accuracy of the evaluated machine learning models.

A prediction is considered accurate when its absolute error is within the maximum of 1 hectare or 2% of the actual corrected cultivation area. Zero-area observations are excluded from this accuracy calculation.

---

## 🎯 Project Objectives

- Analyze district-wise sugarcane cultivation patterns.
- Evaluate Kharif, Rabi, and Summer cultivation areas.
- Analyze agricultural land utilization.
- Examine the impact of bund correction on cultivation area.
- Estimate corrected cultivation area using machine learning.
- Implement Artificial Neural Networks for agricultural data modeling.
- Apply Artificial Immune System for model parameter optimization.
- Apply Particle Swarm Optimization for predictive model optimization.
- Compare conventional and nature-inspired computational algorithms.
- Generate performance metrics and graphical visualizations.
- Support future agricultural resource management research.

---

## 🚀 Key Features

- Automated agricultural dataset preprocessing.
- District-wise cultivation analysis.
- Seasonal agricultural analysis.
- Agricultural feature engineering.
- Artificial Neural Network regression.
- Random Forest regression.
- Artificial Immune System optimization.
- Particle Swarm Optimization.
- Regression-based performance evaluation.
- Correlation heatmap generation.
- Actual versus predicted area comparison.
- Automated model serialization.
- CSV-based prediction reports.
- YAML-based configuration management.
- JSON-based model metadata.
- Optimization convergence visualization.

---

## 📁 Dataset Information

**Dataset Name:**

`Crop_SUGARCANE_PLANTED_Area_in_Hectares_Production_in_Tonnes_Yield_in_Kgs_Hectare.csv`

| Attribute | Description |
|---|---|
| Dataset Type | Agricultural Dataset |
| Crop | Sugarcane |
| Geographic Coverage | Karnataka, India |
| Original Records | 31 |
| Districts | 30 |
| Original Columns | 18 |
| Processed Observations | 90 |
| Agricultural Seasons | Kharif, Rabi, Summer |
| Area Measurement | Hectares |
| Prediction Target | Area After Bund Correction |

### Dataset Features

- District Name
- Kharif Area Before Bund Correction
- Kharif Area After Bund Correction
- Kharif Yield
- Kharif Production
- Rabi Area Before Bund Correction
- Rabi Area After Bund Correction
- Rabi Yield
- Rabi Production
- Summer Area Before Bund Correction
- Summer Area After Bund Correction
- Summer Yield
- Summer Production
- All Seasons Area Before Bund Correction
- All Seasons Area After Bund Correction
- All Seasons Yield
- All Seasons Production

**Note:** All yield and production values in the supplied dataset are zero. Therefore, the implemented models focus on corrected cultivation area estimation instead of crop yield or production forecasting.

The state-level summary is excluded during model training to avoid duplicate aggregate information.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core Programming |
| NumPy | Numerical Computation |
| Pandas | Data Processing |
| Scikit-learn | Machine Learning |
| TensorFlow | Deep Learning |
| Keras | Neural Network Development |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Joblib | Model Serialization |
| H5Py | H5 Model Storage |
| PyYAML | Configuration Management |
| JSON | Model Metadata |
| Jupyter Notebook | Development Environment |

---

## 🧠 Algorithms Implemented

### 1. Artificial Neural Network (ANN)

An Artificial Neural Network is implemented to learn
relationships between seasonal cultivation features and
the bund-corrected agricultural area.

#### ANN Architecture

- Input Layer
- Normalization Layer
- Dense Hidden Layer with 16 Neurons
- Dense Hidden Layer with 8 Neurons
- Sigmoid Output Layer
- Adam Optimizer
- Mean Squared Error Loss Function

#### Applications

- Cultivation area estimation.
- Nonlinear agricultural data modeling.
- Seasonal pattern analysis.
- Correction fraction estimation.

---

### 2. Random Forest Regressor

Random Forest is an ensemble machine learning algorithm
that combines multiple decision trees to generate
regression predictions.

#### Features

- Multiple decision tree estimators.
- Agricultural regression modeling.
- Robust feature-based prediction.
- Randomized ensemble learning.
- Model serialization using PKL.

---

### 3. Artificial Immune System (AIS)

Artificial Immune System is a nature-inspired
optimization algorithm based on the adaptive behavior
of the biological immune system.

The project implements the Clonal Selection Algorithm
to optimize agricultural prediction model parameters.

#### AIS Optimization Process

1. Initialize antibody population.
2. Evaluate antibody affinity.
3. Select high-affinity antibodies.
4. Perform clonal selection.
5. Apply adaptive hypermutation.
6. Introduce diverse antibody candidates.
7. Perform survivor selection.
8. Update the best antibody.
9. Repeat until the maximum number of iterations.
10. Generate optimized predictions.

#### AIS Configuration

| Parameter | Value |
|---|---:|
| Population Size | 50 |
| Maximum Iterations | 120 |
| Elite Antibodies | 10 |
| Clones Per Elite | 8 |
| Lower Bound | -4.0 |
| Upper Bound | 4.0 |
| Fitness Function | Training MAE Minimization |

#### Advantages

- Adaptive search mechanism.
- Population-based optimization.
- Exploration of multiple candidate solutions.
- Adaptive mutation.
- Optimization convergence tracking.

---

### 4. Particle Swarm Optimization (PSO)

Particle Swarm Optimization is a population-based
optimization technique inspired by the collective
behavior of birds and fish.

The algorithm iteratively updates particle positions
and velocities to search for model parameters that
minimize prediction error.

#### PSO Optimization Process

1. Initialize particle population.
2. Initialize particle positions and velocities.
3. Evaluate particle fitness.
4. Initialize personal best positions.
5. Initialize global best position.
6. Calculate adaptive inertia weight.
7. Update cognitive and social components.
8. Update particle velocities.
9. Update particle positions.
10. Apply search boundaries.
11. Update personal and global best solutions.
12. Repeat until convergence or the iteration limit.

#### PSO Mathematical Equation

Velocity update:

$$
v_i^{t+1}
=
wv_i^t
+
c_1r_1(pbest_i-x_i^t)
+
c_2r_2(gbest-x_i^t)
$$

Position update:

$$
x_i^{t+1}=x_i^t+v_i^{t+1}
$$

Where:

- `w` represents the inertia weight.
- `c1` represents the cognitive coefficient.
- `c2` represents the social coefficient.
- `r1` and `r2` represent random values.
- `Pbest` represents the personal best position.
- `Gbest` represents the global best position.

#### PSO Configuration

| Parameter | Value |
|---|---:|
| Number of Particles | 50 |
| Maximum Iterations | 120 |
| Initial Inertia Weight | 0.9 |
| Final Inertia Weight | 0.4 |
| Cognitive Coefficient | 1.6 |
| Social Coefficient | 1.6 |
| Minimum Velocity | -0.3 |
| Maximum Velocity | 0.3 |
| Lower Bound | -4.0 |
| Upper Bound | 4.0 |
| Fitness Function | Training MAE Minimization |

---

### 5. Baseline Correction Model

A simple statistical baseline is implemented using
a 98% correction factor.

The corrected cultivation area is calculated as:

$$
A_{corrected}=0.98 \times A_{original}
$$

The baseline provides an interpretable reference
against which ANN, Random Forest, AIS, and PSO
performance can be evaluated.

---

## ⚙️ System Architecture

```mermaid
flowchart TD

    A[Sugarcane Dataset] --> B[Data Preprocessing]

    B --> C[Exploratory Data Analysis]

    B --> D[Feature Engineering]

    D --> E[District-Based Train-Test Split]

    E --> F[Artificial Neural Network]

    E --> G[Random Forest]

    E --> H[Artificial Immune System]

    E --> I[Particle Swarm Optimization]

    E --> J[98% Correction Baseline]

    F --> K[Model Evaluation]

    G --> K

    H --> K

    I --> K

    J --> K

    K --> L[Performance Comparison]

    L --> M[Data Visualization]

    L --> N[Prediction CSV Files]

    L --> O[Model Serialization]

    L --> P[Configuration and Metadata]
```

---

## 🔄 Project Methodology

### Phase 1: Data Collection

The agricultural dataset containing district-wise
sugarcane cultivation information is loaded into
the system.

### Phase 2: Data Preprocessing

- Remove state-level aggregate records.
- Normalize column names.
- Convert agricultural measurements into numerical values.
- Handle missing observations.
- Remove inconsistent measurements.
- Restructure seasonal data into long format.

### Phase 3: Feature Engineering

- Apply logarithmic transformation.
- Encode agricultural seasons.
- Calculate corrected cultivation area.
- Construct machine learning input features.

### Phase 4: Train-Test Splitting

- Apply district-grouped train-test splitting.
- Allocate approximately 80% of districts for training.
- Allocate approximately 20% of districts for testing.
- Prevent district-level data leakage.
- Reuse the same split for AIS and PSO.

### Phase 5: Model Training

Train ANN and Random Forest models using the
preprocessed agricultural training dataset.

### Phase 6: Optimization

Apply Artificial Immune System and Particle Swarm
Optimization to calibrate the correction model's
parameters.

### Phase 7: Model Evaluation

Evaluate predictive performance using regression
metrics and tolerance-based accuracy.

### Phase 8: Visualization

Generate accuracy graphs, correlation heatmaps,
comparison graphs, prediction graphs, and
optimization convergence plots.

### Phase 9: Model Export

Save trained model representations, configuration,
metadata, evaluation metrics, and prediction results.

---

## 📐 Model Evaluation Metrics

### Mean Absolute Error (MAE)

Measures the average absolute difference between
actual and predicted cultivation area.

$$
MAE=\frac{1}{n}\sum_{i=1}^{n}|y_i-\hat{y}_i|
$$

### Mean Squared Error (MSE)

Measures the average squared prediction error.

$$
MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
$$

### Root Mean Squared Error (RMSE)

Represents prediction error in the original
measurement unit.

$$
RMSE=\sqrt{MSE}
$$

### R-Squared Score

Evaluates the goodness of fit of the regression model.

$$
R^2=1-\frac{\sum(y_i-\hat{y}_i)^2}
{\sum(y_i-\bar{y})^2}
$$

### Regression Tolerance Accuracy

Measures the percentage of eligible predictions
within a predefined error tolerance.

$$
Accuracy=\frac{Correct\ Predictions}
{Eligible\ Predictions}\times100
$$

A prediction is considered correct when:

$$
|y_i-\hat{y}_i|\leq\max(1,0.02y_i)
$$

---

## 📈 Experimental Performance Comparison

The following results were observed during an
exploratory optimization test on 18 held-out
seasonal records, including seven positive-area
observations eligible for tolerance accuracy.

| Model | MAE (ha) | RMSE (ha) | Tolerance Accuracy |
|---|---:|---:|---:|
| 98% Baseline | 0.081111 | 0.162412 | 100% |
| Artificial Immune System | 0.083057 | 0.166080 | 100% |
| Particle Swarm Optimization | 0.084689 | 0.171001 | 100% |

The baseline achieved slightly lower prediction
errors in this experiment. These results demonstrate
the importance of comparing complex optimization
algorithms against simple reference models.

ANN and Random Forest evaluation results are generated
when the corresponding training and evaluation scripts
are executed locally.

AIS and PSO share the same prediction target, district
split, and objective function. However, their iteration
counts do not represent identical computational budgets.

---

## 📂 Project Directory Structure

```text
Sugarcane Cultivation Analysis and Agricultural Land Resource Optimization System/
│
├── Crop_SUGARCANE_PLANTED_Area_in_Hectares_Production_in_Tonnes_Yield_in_Kgs_Hectare.csv
│
├── sugarcane_training.py
├── sugarcane_evaluation_fixed.py
├── ais_sugarcane.py
├── pso_sugarcane.py
│
├── model.h5
├── model.pkl
├── config.yaml
├── model_metadata.json
│
├── accuracy_graph.png
├── heatmap.png
├── comparison_graph.png
├── results.csv
├── results_graph.png
├── predictions.csv
├── prediction_graph.png
│
├── ais_model.h5
├── ais_model.pkl
├── ais_config.yaml
├── ais_model_metadata.json
├── ais_accuracy_graph.png
├── ais_heatmap.png
├── ais_comparison_graph.png
├── ais_results.csv
├── ais_results_graph.png
├── ais_predictions.csv
├── ais_prediction_graph.png
├── ais_convergence.csv
├── ais_convergence_graph.png
│
├── pso_model.h5
├── pso_model.pkl
├── pso_config.yaml
├── pso_model_metadata.json
├── pso_accuracy_graph.png
├── pso_heatmap.png
├── pso_comparison_graph.png
├── pso_results.csv
├── pso_results_graph.png
├── pso_predictions.csv
├── pso_prediction_graph.png
├── pso_convergence.csv
├── pso_convergence_graph.png
│
└── README.md
```

---

## 💻 Installation and Setup

### Step 1: Install Python

Install a Python version compatible with your
TensorFlow installation.

### Step 2: Install Dependencies

```bash
pip install numpy pandas
pip install scikit-learn
pip install tensorflow keras h5py
pip install matplotlib seaborn
pip install joblib pyyaml
```

Alternatively:

```bash
pip install numpy pandas scikit-learn tensorflow h5py matplotlib seaborn joblib pyyaml
```

### Step 3: Prepare Project Directory

Place the agricultural dataset and Python files
inside the project directory.

Update the dataset and output directory paths
inside the Python scripts if required.

### Step 4: Train Conventional Models

```bash
python sugarcane_training.py
```

### Step 5: Generate Model Evaluation Results

```bash
python sugarcane_evaluation_fixed.py
```

### Step 6: Execute AIS Optimization

```bash
python ais_sugarcane.py
```

### Step 7: Execute PSO Optimization

```bash
python pso_sugarcane.py
```

The scripts can also be executed using the `%run`
command inside Jupyter Notebook.

---

## 📦 Generated Model Files

| File | Description |
|---|---|
| model.h5 | Trained ANN Model |
| model.pkl | Random Forest Model Package |
| config.yaml | Conventional Model Configuration |
| model_metadata.json | Model Evaluation Metadata |
| ais_model.h5 | AIS-Optimized Keras Model |
| ais_model.pkl | Optimized AIS Parameters |
| ais_config.yaml | AIS Hyperparameters |
| ais_model_metadata.json | AIS Model Metadata |
| pso_model.h5 | PSO-Optimized Keras Model |
| pso_model.pkl | Optimized PSO Parameters |
| pso_config.yaml | PSO Hyperparameters |
| pso_model_metadata.json | PSO Model Metadata |

---

## 📊 Generated Visualizations

### Conventional Model Visualizations

- `accuracy_graph.png`
- `heatmap.png`
- `comparison_graph.png`
- `results_graph.png`
- `prediction_graph.png`

### AIS Visualizations

- `ais_accuracy_graph.png`
- `ais_heatmap.png`
- `ais_comparison_graph.png`
- `ais_results_graph.png`
- `ais_prediction_graph.png`
- `ais_convergence_graph.png`

### PSO Visualizations

- `pso_accuracy_graph.png`
- `pso_heatmap.png`
- `pso_comparison_graph.png`
- `pso_results_graph.png`
- `pso_prediction_graph.png`
- `pso_convergence_graph.png`

---

## 📄 Generated CSV Reports

### Conventional Model Reports

| File | Description |
|---|---|
| results.csv | Model Performance Metrics |
| predictions.csv | Test Dataset Predictions |

### AIS Reports

| File | Description |
|---|---|
| ais_results.csv | AIS Performance Metrics |
| ais_predictions.csv | AIS Prediction Results |
| ais_convergence.csv | Iteration-Wise AIS Fitness |

### PSO Reports

| File | Description |
|---|---|
| pso_results.csv | PSO Performance Metrics |
| pso_predictions.csv | PSO Prediction Results |
| pso_convergence.csv | Iteration-Wise PSO Fitness |

---

## 🌾 Real-World Applications

- Agricultural data analytics.
- District-wise cultivation monitoring.
- Seasonal agricultural assessment.
- Sugarcane cultivation area estimation.
- Agricultural land measurement correction.
- Agricultural reporting systems.
- Comparative machine learning research.
- Nature-inspired optimization research.
- Agricultural decision-support system development.
- Smart agriculture research and development.

---

## ⚠️ Project Limitations

- The dataset contains only 30 district-level records
  after excluding the state summary.
- No historical time-series information is available.
- Production and yield fields contain zero values.
- The models estimate corrected cultivation area rather
  than future production or yield.
- The correction factor is close to a deterministic
  98% rule, which limits the potential benefits of
  complex optimization algorithms.
- High tolerance accuracy does not necessarily indicate
  superior regression performance.
- Actual agricultural resource allocation requires
  additional information on soil quality, irrigation,
  available land, climate, costs, and crop demand.

---

## 🔮 Future Enhancements

- Integration of historical agricultural datasets.
- Real-time weather data integration.
- Soil quality analysis.
- Rainfall and irrigation monitoring.
- Crop production and yield forecasting.
- Integration with agricultural IoT sensors.
- Satellite imagery-based cultivation monitoring.
- Geographic Information System integration.
- Multi-objective agricultural optimization.
- Hybrid AIS-PSO optimization algorithms.
- Repeated district-grouped cross-validation.
- Interactive Streamlit analytics dashboard.
- Cloud-based agricultural decision-support system.
- Explainable Artificial Intelligence integration.

---

## 🏁 Conclusion

The Sugarcane Cultivation Analysis and Agricultural
Land Resource Optimization System demonstrates the
application of Artificial Intelligence, Machine Learning,
Deep Learning, and nature-inspired optimization
algorithms in agricultural data analytics.

By integrating Artificial Neural Networks, Random Forest,
Artificial Immune System, and Particle Swarm Optimization,
the project provides a structured framework for
analyzing seasonal cultivation patterns, estimating
corrected agricultural land areas, and comparing
predictive optimization techniques.

The system provides a foundation for future research in
smart agriculture, sustainable resource management,
agricultural analytics, and intelligent decision-support
systems.

---

## 🏷️ Keywords

`Artificial Intelligence` `Machine Learning` `Deep Learning`
`Artificial Immune System` `Particle Swarm Optimization`
`Random Forest` `Artificial Neural Network` `Sugarcane`
`Agricultural Analytics` `Smart Agriculture`
`Resource Optimization` `Regression` `Python`
`Nature-Inspired Computing` `Data Science`

---

⭐ If you find this project useful, consider giving the repository a star!
