# How Are Models Trained, How Do They Remember Data, and Do They Know Future Questions?

Let's understand how a model is trained, what happens to the data it learns from, and whether it knows what questions people will ask.

## 1. How is a model trained?

Imagine we want to build a model that predicts house prices.

We first collect training examples containing:
- House size.
- Number of bedrooms.
- Property age.
- Actual house price.

A simplified training process looks like this:

### Step 1: Provide training data

The model receives input features and, in supervised learning, the expected answer (the target).

### Step 2: The model makes a prediction

The model processes the input and produces a predicted house price.

For example:

```text
Actual price:     ₹50 lakh
Predicted price:  ₹70 lakh
```

### Step 3: Calculate the loss

A **loss function** measures how far the prediction is from the expected answer.

The loss gives the training process a numerical measure of prediction error.

### Step 4: Backpropagation

Backpropagation calculates gradients that indicate how the model's parameters contributed to the loss.

### Step 5: Gradient descent / optimization

An optimizer uses those gradients to update the model's weights and biases so that the loss can be reduced.

### Step 6: Repeat the process

The model repeats this process across many examples and training iterations.

This repeated learning process helps the model discover patterns in the training data.

## 2. How does a model remember what it learned?

Does the model save every question and answer it has seen?

Usually, not in the way a traditional database stores records.

A trained neural network stores what it has learned mainly in its **parameters**, such as:
- Weights.
- Biases.

During training, these values are adjusted. After training, the learned parameters can be saved in a model checkpoint or model file.

When the model is loaded later, it uses those learned parameters to make predictions.

Think of it this way:

```text
Training examples
       ↓
Learning process
       ↓
Updated weights and biases
       ↓
Saved model parameters
       ↓
Model uses learned patterns
```

The model is not generally storing every training example as a separate row that it looks up whenever someone asks a question.

However, a model can sometimes memorize specific examples from its training data, especially if it overfits or the data and training process are not managed carefully.

## 3. Does the model know what questions people will ask?

No. A model does not know future questions in advance.

Its architecture, training objective, training data, and input format determine what it has learned to process.

For example:
- A house-price model is trained to accept house features and predict a price.
- A spam classifier is trained to classify messages.
- A language model is trained to process text and predict likely next tokens.

The model does not know the exact question a user will ask tomorrow. It receives an input when someone uses it and generates an output based on what it learned.

## 4. How is an LLM trained?

A Large Language Model (LLM) is trained on very large collections of text.

A simplified pretraining process:

1. Collect and prepare large text datasets.
2. Use a tokenizer to split text into tokens.
3. Convert tokens into numerical representations.
4. Train the model using an objective such as next-token prediction.
5. Calculate loss by comparing the predicted next token with the training target.
6. Update the model parameters.
7. Repeat over large amounts of text.

For example:

```text
Input context:  JavaScript is a programming
Expected next token: language
```

The model learns patterns that help it predict likely continuations from context.

## 5. Training, validation, and test data

Data is often separated into three sets:

- **Training data:** used to train the model and update its parameters.
- **Validation data:** used during development to compare models and tune training settings.
- **Test data:** held aside to evaluate how well the final model performs on unseen examples.

An illustrative split might be:
- 70% training.
- 15% validation.
- 15% testing.

These percentages are only an example; real splits depend on the dataset and problem.

## 6. What is overfitting?

Overfitting happens when a model learns the training examples too specifically and does not perform well on new, unseen examples.

For example, a house-price model may perform very well on the houses in its training dataset but make poor predictions for houses it has never encountered.

This is one reason validation and test data are important.

## Important distinction: Training vs. inference

- **Training:** the model learns from data and its parameters are updated.
- **Inference:** the already-trained model receives new input and produces an output.

A model does not necessarily update its parameters every time someone asks it a question.
