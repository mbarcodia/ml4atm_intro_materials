# ml4atm_intro_materials
## Machine Learning for Atmospheric Science Introduction

Materials for an introductory workshop on machine learning for atmospheric science: a slide deck and the hands-on Jupyter notebooks that go with it. The workshop is intended for a 2–3 hour in-person interactive session. The slides adapt tutorials led at Colorado State University from 2020–2025.

## Slide deck

[**ml4atm_intro_slides.pdf**](ml4atm_intro_slides.pdf) is the presented deck (101 slides). It introduces machine learning in atmospheric science, types of machine learning, data preprocessing, when to use which architecture, artificial neural networks, fitting a line with a neural network, and deep learning frameworks, and references to some of the notebooks below. The notebook `fit_a_line_w_neuralnetwork.ipynb` reproduces the figures in sections 05–07 of the deck, and the remaining notebooks apply the same ideas to real atmospheric and oceanic data.

### Goals of the workshop slide deck

1. **ML is a tool in the climate scientist toolbox.** 
2. **Split your data carefully.** 
3. **Fit the model to the data.** 
4. **Neural networks learn by minimizing a loss.** 
5. **Frameworks streamline architectures, code, and processing.** 

## Notebooks

All notebooks open directly in Google Colab. A Google account is required to run them in Google Colab free of charge. Click a badge, then *Runtime → Run all*.

- **fit_a_line_w_neuralnetwork.ipynb** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mbarcodia/ml4atm_intro_materials/blob/main/fit_a_line_w_neuralnetwork.ipynb)
  Fit a line with a one-neuron neural network, step by step: standardize and split the data, define the MSE loss, see the loss landscape, take one gradient-descent step by hand in NumPy and then with `loss.backward()` in PyTorch, train over epochs, explore the learning rate, and finish with `nn.Linear` and an optimizer. Companion to lecture sections 05–07.

- **pytorch_weather_CC_tutorial.ipynb** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mbarcodia/ml4atm_intro_materials/blob/main/pytorch_weather_CC_tutorial.ipynb)
  Introduction to PyTorch tensors, autograd and small neural networks, framed around weather data: tensor basics, GPU operations, fitting the Clausius–Clapeyron relationship with linear regression and a small MLP, and a NumPy-to-PyTorch cheat sheet.

- **preprocessing_steps_CONUS_temp_prediction_NN.ipynb** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mbarcodia/ml4atm_intro_materials/blob/main/preprocessing_steps_CONUS_temp_prediction_NN.ipynb)
  Predict monthly temperature anomalies over the southwestern US from Berkeley Earth data with a neural network, and see how preprocessing choices (climatology period, detrending, data splitting) change the apparent skill. Case study from Furtado, Molina, Arcodia et al. (2026, BAMS), *Setting the Standard: Recommended Practices for Data Preprocessing in Data-Driven Climate Prediction*.

- **Predict_ENSO_regression_w_lead.ipynb** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mbarcodia/ml4atm_intro_materials/blob/main/Predict_ENSO_regression_w_lead.ipynb)
  Predict the Niño 3.4 index four months ahead from its recent history with a regression neural network trained on NOAA ERSSTv5 sea surface temperatures. Walks through computing the index, removing the climatology and trend using training data only, building lagged features, chronological train/validation/test splits, and evaluation. Adapted from the CSU / NC A&T ML tutorial.

- **Predict_ENSO_classification_w_lead_XAI.ipynb** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mbarcodia/ml4atm_intro_materials/blob/main/Predict_ENSO_classification_w_lead_XAI.ipynb)
  Classify the ENSO state (La Niña, Neutral, El Niño) one month ahead from the Niño 3.4 index with a classification neural network, evaluate it with confusion matrices and SST composites, then explain a map-based classifier's test predictions with integrated gradients (Captum), composited for each class. Adapted from the CSU / NC A&T ML tutorial.

The `figures/` folder holds the plots from `fit_a_line_w_neuralnetwork.ipynb` used on the slides, and `output/` holds saved results of the preprocessing experiments that the CONUS notebook compares against.

## Additional tutorials

Two earlier, more extensive tutorials developed in the Barnes Group at Colorado State University are available in this GitHub account:

- **Applied Machine Learning Tutorial for Earth Scientists (CSU, 2022)**: [github.com/mbarcodia/ml_tutorial_csu](https://github.com/mbarcodia/ml_tutorial_csu). 
- **Machine Learning Tutorial, CSU and NC A&T (2025)**: [github.com/mbarcodia/ml_tutorial_ncat](https://github.com/mbarcodia/ml_tutorial_ncat). 

## Prerequisites

- Python, NumPy, basic familiarity with linear regression
- A Google account, to run the notebooks in Google Colab; free

## License

MIT © 2026 Marybeth C. Arcodia. See [LICENSE](LICENSE).
