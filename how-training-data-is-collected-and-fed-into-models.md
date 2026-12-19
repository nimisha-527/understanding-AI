# How Is a Model Fed with Data? Do Developers Write It Manually? What If the Data Is Wrong?

## Do developers manually write all the training data?

Usually, no.

Developers generally do not manually type every training example. Instead, data is collected from different sources, cleaned, prepared, and then supplied to the model through a training pipeline.

The sources depend on what the model is being trained to do.

## 1. Where does training data come from?

For a house-price prediction model, training data might come from:
- Existing company databases.
- Public datasets.
- Data collected through applications or websites.
- APIs and other permitted data sources.
- Manually entered or human-reviewed records, when necessary.

For a language model, the data may include large collections of text, such as books, articles, websites, code, and other data that can be used under applicable permissions and policies.

Developers and data engineers build systems to collect and prepare the data. They do not necessarily type every row themselves.

## 2. How is data actually fed into the model?

Think of it as a pipeline:

```text
1. Data collection
       ↓
2. Data cleaning
       ↓
3. Data preparation
       ↓
4. Model training
       ↓
5. Model evaluation
```

### Step 1: Data collection

Collect relevant examples.

For a house-price model, a record might contain:
- House size.
- Number of bedrooms.
- Property age.
- Actual sale price.

### Step 2: Data cleaning

Check the collected data for:
- Duplicate records.
- Missing values.
- Incorrect values.
- Inconsistent formats or units.
- Incorrect labels or target values.

### Step 3: Data preparation

Convert the collected data into a format the model can process.

Many machine-learning models work with numerical data, so text categories and other values may need to be encoded or transformed.

### Step 4: Model training

The prepared examples are supplied to the model's training process, often in batches.

The model makes predictions, the training code calculates loss, and an optimizer updates the model's parameters.

### Step 5: Model evaluation

The model is evaluated to check how well it performs, including on data that was not used to update its parameters.

## 3. What if the data is wrong?

Suppose the correct record is:

| House size | Correct price |
|---:|---:|
| 1,000 sq ft | ₹50 lakh |

But someone accidentally enters ₹5 crore instead of ₹50 lakh.

The model does not automatically know that the record is wrong. It may learn from the incorrect example.

This is why developers and data teams validate data.

Common approaches include:
- Removing duplicate records.
- Checking whether values are within reasonable ranges.
- Identifying missing values.
- Comparing records against reliable sources.
- Reviewing suspicious or incorrectly labelled examples.

An unusual value is not always an error. A very expensive house may be a genuine example, so context matters.

## 4. If the model gives a wrong prediction, do developers rewrite the data manually?

Not necessarily.

Let's say the model predicts:

```text
Actual house price:     ₹50 lakh
Model prediction:       ₹70 lakh
Prediction difference: ₹20 lakh
```

During training, the loss function calculates how wrong the prediction is.

Then:
- Backpropagation calculates how the model's parameters contributed to the error.
- An optimizer updates the model's weights and biases to try to reduce the loss.

So developers do not manually rewrite every model weight one by one.

There are two different situations:

- **If the training data is wrong:** the data may need to be corrected, filtered, or removed.
- **If the model's prediction is wrong:** the training algorithm can adjust model parameters based on the loss.

If the model consistently performs poorly, developers may need to improve the data, model architecture, training settings, or all three.

## 5. What about ChatGPT and other LLMs?

The same broad idea applies, but the scale is much bigger.

LLMs are trained using enormous collections of text.

A simplified process looks like this:

```text
Large text datasets
       ↓
Data filtering and preparation
       ↓
Tokenization
       ↓
Numerical representations
       ↓
LLM training
       ↓
Evaluation and refinement
```

For example, during next-token prediction training:

```text
Input:    JavaScript is a programming
Expected next token: language
```

The model predicts a next token, compares it with the expected token, calculates loss, and updates its weights.

This process is repeated across huge amounts of training text.

## 6. Does a model automatically retrain whenever it gives a wrong answer?

No.

A model's incorrect answer during everyday use does not automatically mean its training data is edited or its parameters are updated.

In many deployed systems, inference is separate from training. Feedback may be collected and reviewed, and developers may later use suitable data in a new training or fine-tuning process.

The exact process depends on the system.

## The most important distinction

| Situation | What happens |
|---|---|
| Training data contains incorrect information | Data is corrected, filtered, or replaced |
| Model makes incorrect predictions during training | Loss is calculated and model parameters are adjusted |
| Model consistently performs poorly | Data, model design, or training process may need improvement |
| A deployed model gives a wrong answer | It does not necessarily retrain itself automatically |

**Remember:** Developers build the data pipeline; they do not usually handwrite every training example. Models learn from the data they are given, so data quality is extremely important.
