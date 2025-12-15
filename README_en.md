# BER Prediction Notebooks — 2025-02-26 Release

Last updated: 2025-02-26

This repository contains three Jupyter notebooks (.ipynb) that implement and compare machine learning models for predicting rates related to BER experiments (the provided notebooks use targets in the dataset: flowering, fruiting_rate, disease_rate). All notebooks are prepared to be run on Google Colab.

The notebooks expect a dataset file named `250226_Parameter_list.tsv`. Before running, upload it to Colab or place it in Google Drive and mount the drive.

---

## Files included
- 250226_ML_NN.ipynb — Algorithm: Neural Network (scikit-learn MLPRegressor)
- 250226_ML_RF.ipynb — Algorithm: Random Forest (RandomForestRegressor)
- 250226_ML_SVM.ipynb — Algorithm: Support Vector Regression (SVR)
- 250226_Parameter_list.tsv — input dataset (required)
- README_ja.md — Japanese README (this file)
- README_en.md — English README (this file)

Notebooks also produce result text files, for example:
- 250226_optimization_results_with_GridCV_NN.txt
- 250226_optimization_results_with_GridCV_RF.txt
- 250226_optimization_results_with_GridCV_SVM.txt

---

## Purpose (summary)
Each notebook implements the following workflow:
- Load dataset (`250226_Parameter_list.tsv`)
- Preprocess features (one-hot encode `brand`, MinMax-scale numeric features)
- Train models (NN / RF / SVM)
- Hyperparameter search with GridSearchCV (5-fold cross-validation)
- Input-parameter search via Bayesian optimization (scikit-optimize gp_minimize) to find input combinations that maximize a model's predicted output
- Evaluate models (5-fold CV R², MAE; full-data R² and MAE; permutation importance)
- Save results to text files

---

## Implementation notes (based on the attached notebooks)
Common preprocessing:
- Categorical: `brand` → OneHotEncoder (expected categories: "Amatoubijin", "Kyomidori")
- Numeric features: `Calcium_concentration`, `Potassium_concentration`, `week`, `cumulative_temperature`, `cumulative_light` → MinMaxScaler (0–1)
- Targets: `flowering` (count), `fruiting_rate`, `disease_rate`

MLP (250226_ML_NN.ipynb)
- Model: sklearn.neural_network.MLPRegressor
- Example GridSearchCV grid: hidden_layer_sizes = [(32,), (64,), (128,), (64,32), (32,32)]; alpha = [1e-4,1e-3,1e-2]; learning_rate_init = [1e-3,1e-4]
- max_iter = 500 in the notebook; convergence warnings may appear — consider increasing max_iter or tuning optimizer parameters
- Bayesian optimization: scikit-optimize gp_minimize is used to search the input space (week, cumulative_temperature, cumulative_light, Ca, K, brand) maximizing predicted outputs

Random Forest (250226_ML_RF.ipynb)
- Model: sklearn.ensemble.RandomForestRegressor
- Example GridSearchCV grid: n_estimators = [50,100,200], max_depth = [None,5,10,20], min_samples_split = [2,5,10]
- Bayesian optimization performed similarly over input parameters

SVM (250226_ML_SVM.ipynb)
- Model: sklearn.svm.SVR (RBF kernel)
- GridSearchCV explores C, gamma, epsilon candidates
- Bayesian optimization applied for input search as above

Permutation importance
- For each trained model, permutation_importance is computed (n_repeats set in the notebooks) and normalized to a percentage summing to 100% for reporting.

---

## Expected environment / dependencies
- Run on Google Colab (notebooks contain pip install cells)
- Key Python packages (notebook headers install or require):
  - numpy, pandas
  - scikit-learn
  - scikit-optimize (skopt)
  - matplotlib / seaborn (visualization)
- The notebooks are arranged to be run cell-by-cell (top to bottom).

Note: the MLP implementation uses scikit-learn's MLPRegressor (CPU). A GPU is not required for the shipped notebooks. If you move to deep learning frameworks (TensorFlow, PyTorch) for larger networks, consider using Colab GPU runtime.

---

## How to run (Colab)
1. Open desired notebook (e.g., `250226_ML_NN.ipynb`) on GitHub and click "Open in Colab", or open Colab → File → Open notebook → GitHub and paste the repo URL.  
2. Run the first cells to install dependencies (e.g., scikit-optimize).  
3. Upload `250226_Parameter_list.tsv` to Colab or mount your Google Drive and update the data path in the notebook if necessary.  
4. Execute cells from top to bottom. Note that GridSearchCV and Bayesian optimization steps can be time-consuming.

---

## Example results (from one run in the notebooks)
- NN final full-data evaluation (example): R² = 0.7956 (flowering), 0.7116 (fruiting_rate), 0.5998 (disease_rate)
- RF final full-data evaluation (example): R² = 0.8742 (flowering), 0.7657 (fruiting_rate), 0.6300 (disease_rate)
- SVM final full-data evaluation (example): R² = 0.8071 (flowering), 0.7730 (fruiting_rate), 0.5359 (disease_rate)

These are example outputs recorded in the notebooks — actual numbers depend on data and runtime choices.

---

## Reproducibility & caveats
- Preprocessing choices (missing values, scaling, features) strongly affect performance — review notebook preprocessing cells before running.  
- MLP may issue convergence warnings (max_iter). If that happens, either increase max_iter, change solver/learning rate, or try alternative models.  
- SVM can be computationally heavy for large datasets; consider feature selection or dimensionality reduction (PCA) if needed.  
- Bayesian optimization results depend on the number of calls (n_calls) and the random seed; tune these for stability/time trade-offs.

---

## License & contact
- No license file is currently included. Add a LICENSE (e.g., MIT) if you want to permit reuse.  
- For questions or bug reports, please open an Issue in this repository. Author: kojimat1

```