# ml4atm_intro_materials
## Machine Learning for Atmospheric Science Introduction — coding materials

Hands-on notebooks for learning and practicing machine learning coding through practical atmospheric science applications. They accompany the lecture *Machine Learning for Atmospheric Science Introduction* (Charles University, 2026), which adapts tutorials led at Colorado State University from 2020–2025.

All notebooks open directly in Google Colab (free, needs a Google account, no GPU required). Click a badge, then *Runtime → Run all*.

## Notebooks

- **fit_a_line_w_neuralnetwork.ipynb** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mbarcodia/ml4atm_intro_materials/blob/main/fit_a_line_w_neuralnetwork.ipynb)
  **Fitting a line with a neural network, step by step.** Companion to lecture sections 05–07 (Artificial Neural Networks, Fitting a Line Using a Neural Network, Deep Learning Frameworks). Predict ocean temperature from depth with a one-neuron network: look at the data, standardize and split it, start from random weights, define the MSE loss, see the loss landscape, take one gradient-descent step **by hand in NumPy** and then **with `loss.backward()` in PyTorch**, train for many epochs, explore the learning rate, switch to `nn.Linear` + `optimizer.step()`, and finally add a second input. Every step has a plot; the PNGs in `figures/` are the ones used on the lecture slides.

- **pytorch_weather_CC_tutorial.ipynb** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mbarcodia/ml4atm_intro_materials/blob/main/pytorch_weather_CC_tutorial.ipynb)
  Introduction to PyTorch tensors, autograd, and neural networks, framed around weather data. Covers tensor basics, GPU operations, fitting the Clausius–Clapeyron relationship with linear regression and a small MLP, and a NumPy-to-PyTorch cheatsheet.

Other course materials in this repository: `anova_msc204.ipynb` and `spearman_rank.ipynb` (statistics examples for MSC 204).

## Prerequisites

- Python, NumPy, basic familiarity with linear regression
- Notebooks are designed to run on Google Colab (PyTorch ≥ 2.0; a GPU is optional)

## Goals

These notebooks are for learning and practicing ML coding in a practical context, not production code. The focus is on building intuition for how PyTorch works and how it applies to real scientific problems.
