### This was to test between Neural networks and LLMs.

In the chat, I have provided house price, age, and number of bedrooms as input, but I didn't specify what I wanted to do with that information. The model provided me with the options that I might want:
1. Estimate the property value
2. Calculate the AC tonnage needed for the house
3. Interior design suggestions based on the house size and layout

Then I gave below prompt to the model to understand if each option it gave uses different model or not:
```"so, now with this data since I have not provided you what the input actually should provide me with output. Are the three questions that you are asking me have seperate models? and are these questions framed by developers or the model themselves (if model themselves then how?)"```

***Explanation of the model's response:***
Those options—and the question itself—were generated entirely by me (the LLM), not hardcoded by developers, and they don't trigger separate underlying models.

### 1. Do those options use separate models?
No. Whether you ask for a property valuation, AC tonnage calculation, or an ML regression script, the same single base model handles all of them. 

However, under the hood, an AI system acts as a **router** or **agent**:
* If you ask for **current property prices**, the model decides to call a **Web Search tool** to fetch live real estate rates before answering.
* If you ask for **AC sizing or ML training**, the model uses its built-in parametric knowledge (or a **Code Execution tool** for math/Python) to compute the answer directly.

---

### 2. Were those questions framed by developers or the model?
They were generated dynamically by **the model itself**. Developers do not write hardcoded `if/else` templates like:
`if user gives [sq_ft, bedrooms, age]: ask ["estimate value", "calculate AC", "ML dataset"]`.

Instead, developers give the model **high-level behavioral instructions** (system prompts) such as: *"When a user's input is ambiguous or missing an explicit task, infer the most likely intents and ask a brief clarifying question."*

---

### 3. How does the model generate those specific questions?
When you input `House size = 1,500 sq. ft., Number of bedrooms = 3, House age = 5 years`, here is what happens internally:

1. **Pattern Recognition in Embeddings:** In the model's training data (billions of documents, forums, and code repositories), the co-occurrence of features like `sq. ft.`, `bedrooms`, and `house age` appears overwhelmingly in a few distinct contexts:
   * **Machine Learning tutorials:** Those exact three features are the classic toy dataset inputs for **Linear Regression** (predicting `house_price`).
   * **Real estate & home services:** Appraisal forms, renovation estimators, and HVAC/solar sizing calculators.
2. **Next-Token Probability & Intent Mapping:** Because you didn't include a target variable (like `Price = ?`) or an action verb (`Calculate...`), the model detects high uncertainty about your goal.
3. **Instruction Following:** Guided by its alignment training (RLHF / system instructions) to be helpful when underspecified, the model samples the top 3–4 highest-probability domains associated with your input features and formats them as clarifying options.