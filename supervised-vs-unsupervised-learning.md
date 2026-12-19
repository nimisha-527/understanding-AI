# Supervised vs. Unsupervised Learning

Machine learning has different approaches for teaching models to learn from data. Two important approaches are **Supervised Learning** and **Unsupervised Learning**.

## 1. Supervised Learning

In supervised learning, we provide the model with input data as well as the correct output, which is called a **label** or **target**.

The model learns by comparing its predictions with the expected answers.

### Example: House Price Prediction

Imagine we want to train a model to predict house prices.

We provide it with historical examples:

| House size | Bedrooms | Actual house price |
|---:|---:|---:|
| 1,000 sq ft | 2 | ₹50 lakh |
| 1,500 sq ft | 3 | ₹75 lakh |
| 2,000 sq ft | 3 | ₹1 crore |

Here:
- Input: house size and number of bedrooms.
- Label/target: actual house price.

The model learns the relationship between the input features and the target price. Later, when it receives details of a new house, it can predict the price.

### Types of supervised learning

**A. Regression**

Regression is used when the expected output is a numerical value.

Examples:
- Predicting house prices.
- Predicting temperature.
- Predicting monthly electricity consumption.

**B. Classification**

Classification is used when the expected output is a category or class.

Examples:
- Spam or not spam.
- Cat or dog.
- Approved or rejected.

## 2. Unsupervised Learning

In unsupervised learning, we provide input data without supplying the correct output labels.

The model tries to find patterns, similarities, or groups in the data on its own.

### Example: Customer Segmentation

Imagine an online shopping company has customer information such as:
- Purchase frequency.
- Average spending.
- Products viewed.

But the company has not assigned customers to groups.

An unsupervised-learning algorithm can analyze the data and discover clusters, such as:
- Customers who purchase frequently and spend more.
- Customers who purchase occasionally.
- Customers who spend very little.

The algorithm discovers these groups based on similarities in the data.

### Common unsupervised-learning tasks

**A. Clustering**

Groups similar data points together.

Example: grouping customers based on their shopping behaviour.

**B. Dimensionality Reduction**

Reduces the number of variables or dimensions while trying to retain useful information.

One well-known technique is PCA (Principal Component Analysis).

**C. Association**

Finds items or events that tend to occur together.

Example: customers who buy bread may also frequently buy butter.

## 3. Supervised vs. Unsupervised: Comparison

| Feature | Supervised Learning | Unsupervised Learning |
|---|---|---|
| Data | Inputs with labels/targets | Inputs without supplied labels |
| Goal | Predict expected outputs | Discover patterns or groups |
| Example | Predict house prices | Group customers |
| Common tasks | Regression, classification | Clustering, dimensionality reduction, association |

## 4. Are Neural Networks Supervised or Unsupervised?

This is an important distinction.

A **neural network** is a model architecture: it describes a type of model made from connected computational units.

**Supervised learning and unsupervised learning** describe learning approaches: they describe how a model learns from data.

Neural networks can be used in supervised learning and in various unsupervised or self-supervised approaches.

So, neural networks are not the opposite of supervised or unsupervised learning. These terms describe different things.

## Quick recap

- **Supervised learning:** the model learns from examples with expected answers.
- **Unsupervised learning:** the model looks for patterns without supplied answer labels.
- **Regression:** predicts a numerical value.
- **Classification:** predicts a category.
- **Clustering:** groups similar data points.
