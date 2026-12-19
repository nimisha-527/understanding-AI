# Explain Neural Networks: Input Layer, Hidden Layer, and Output Layer

## What is a neural network?

A ***neural network*** is a machine-learning model inspired—at a very broad level—by how the human brain processes information.

The human brain contains neurons that communicate with one another. An artificial neural network contains computational units, often called **artificial neurons** or **nodes**, connected together.

These artificial neurons perform mathematical calculations. By learning from examples, the network adjusts its internal numerical values and becomes better at producing predictions.

In simple words:

A neural network learns from examples and uses what it has learned to make predictions or decisions.
Example: Predicting whether an image contains a cat
Imagine you give a computer 1,000 images of cats and dogs.

Initially, the computer doesn't know what a cat or dog looks like.

You train a neural network using these images:
- It learns patterns from the images.
- It identifies features such as ears, eyes, shapes and fur.
- It learns which combinations of features are commonly associated with cats or dogs.
- When you provide a new image, it predicts whether the image contains a cat or a dog.
This learning process is called ***Training***.

A simple neural network has three broad parts:

```text
Input Layer  →  Hidden Layer(s)  →  Output Layer
```

## 1. Input Layer

The input layer is where the model receives the information it needs to process.

Imagine we want to predict the price of a house.

We might provide these inputs:

- House size
- Number of bedrooms
- Age of the property

The input layer receives these features. A **feature** is simply an input value that may help the model make its prediction.

For example:

```text
House size:       1,500 sq ft
Bedrooms:         3
Property age:     5 years
```

## 2. Hidden Layer

The hidden layer processes the information received from the input layer.

It performs calculations using values called **weights** and **biases**, and applies **activation functions**.

A network can have:
- One hidden layer.
- Multiple hidden layers.
- Many computational units (neurons) in each layer.

The hidden layers help the model learn patterns and relationships between the input features.

For example, the model may learn that house size has a strong relationship with price, while property age may also affect the prediction.

The developer does not need to manually write every relationship. During training, the model learns useful parameter values from examples.

## 3. Output Layer

The output layer produces the final result of the model.

For our house-price example, the output might be:

```text
Predicted house price: ₹75 lakh
```

The output depends on the task. It could be:
- A numerical value, such as a house price.
- A category, such as spam or not spam.
- A probability or score for each possible class.

## Visualizing the complete example

```text
             INPUT LAYER
        ┌────────────────────┐
        │ House size         │
        │ Number of bedrooms│
        │ Property age       │
        └─────────┬──────────┘
                  ↓
             HIDDEN LAYER
        ┌────────────────────┐
        │ Neurons perform    │
        │ calculations and   │
        │ learn patterns     │
        └─────────┬──────────┘
                  ↓
             OUTPUT LAYER
        ┌────────────────────┐
        │ Predicted price    │
        │ ₹75 lakh           │
        └────────────────────┘
```

## What are weights and biases?

A neural network learns numerical values called weights and biases.

- **Weights:** determine how strongly an input contributes to a calculation.
- **Biases:** additional values that help adjust the result of a neuron's calculation.
- **Activation functions:** transform the result of a calculation and help the network learn non-linear patterns.

A simplified neuron calculation looks like this:

\[
z = w_1x_1 + w_2x_2 + b
\]

Here:
- \(x_1\) is an input.
- \(w_1\) is the weight associated with that input.
- \(b\) is the bias.

An activation function is then applied to the calculated value.

## How does a neural network learn?

The network learns through a repeated training process.

### Step 1: Forward propagation

Input data moves through the network:
- Input layer receives the features.
- Hidden layers perform calculations.
- Output layer produces a prediction.

input -> hidden > output

### Step 2: Calculate the loss

The model's prediction is compared with the expected answer.

For example:

```text
Actual house price:     ₹50 lakh
Predicted house price:  ₹70 lakh
```

The difference contributes to the **loss**, which measures how wrong the model's prediction is according to the chosen loss function.

### Step 3: Backpropagation

Backpropagation calculates how the model's parameters contributed to the loss. It determines gradients that indicate how the parameters should change to reduce the error.

output -> hidden -> input

### Step 4: Gradient descent / optimization

An optimizer uses those gradients to update the model's weights and biases.

### Step 5: Repeat

The process happens repeatedly across many training examples. Over time, the model can learn parameter values that produce better predictions.

## Quick recap

| Layer | Responsibility |
|---|---|
| Input layer | Receives input features |
| Hidden layer(s) | Processes information and learns patterns |
| Output layer | Produces the prediction or result |

Remember: this is a simplified view of a neural network. Real-world neural networks can contain many layers and additional components.
