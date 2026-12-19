Let’s trace how that exact scoring and Softmax step works on our sentence:
**"The robot dropped the cup because it was heavy"** (right before the period, or right after `"heavy."`).

Suppose we pause the model right after it finishes reading the word **`heavy`**. Even though the model read the whole sentence, it **only uses the final updated number list of the very last word (`heavy`)** to guess what comes next—because through Self-Attention (Step 3), **`heavy`** has already absorbed the meaning of `"robot"`, `"dropped"`, `"cup"`, and `"it"`.

Here is what happens step-by-step at that exact moment:

### 1. The Final Vector for `"heavy"` Holds the Whole Story
By the time `"heavy"` exits the last Transformer block, its list of numbers doesn't just mean *"weighs a lot."* Because of attention, that vector now encodes:
> *"An action happened (dropped) $\rightarrow$ object (cup) $\rightarrow$ reason given (because it was heavy) $\rightarrow$ clause is grammatically complete."*

### 2. Output Projection: Comparing `"heavy"` Against All 50,000+ Words
The model multiplies `"heavy"`'s final vector against a giant table containing every word in its vocabulary (50,000+ rows). This produces a raw score (called a **logit**) for every single candidate word:
* **`.` (period):** `9.2` *(High score—the thought is complete!)*
* **`and`:** `8.5` *(High score—could continue with "...and it shattered.")*
* **`so`:** `7.1` *(Good score—could continue with "...so it slipped.")*
* **`,` (comma):** `6.8` *(Good score—could add a follow-up clause)*
* **`to`:** `4.2` *(Medium score—could say "...heavy to hold.")*
* **`banana`:** `-4.8` *(Terrible score—makes zero grammatical or logical sense)*

### 3. Softmax: Turning Raw Scores into Clean Percentages
Raw numbers like `9.2` and `-4.8` are hard to sample from, so **Softmax** squashes all 50,000+ scores into probabilities between `0%` and `100%` that add up to exactly `100%`:
* **`.` (period)** $\rightarrow$ **52%**
* **`and`** $\rightarrow$ **26%**
* **`so`** $\rightarrow$ **7%**
* **`,` (comma)** $\rightarrow$ **5%**
* **`to`** $\rightarrow$ **0.4%**
* **`banana`** $\rightarrow$ **0.00001%**
* *(All other 49,994 words share the remaining ~9.6%)*

### 4. Picking the Winner & Repeating the Loop
* **If the model picks `.` (52%):** The sentence becomes *"The robot dropped the cup because it was heavy."*, and on the very next pass through the 6 steps, the model will likely predict a space or the start of a brand-new sentence (like **`It`** or **`The`**).
* **If the model picks `and` (26%):** The sentence becomes *"The robot dropped the cup because it was heavy and"*. That new word **`and`** is glued onto the end of the input, and all 6 steps run again from scratch—this time using **`and`**'s final vector to predict **`shattered`**, **`broke`**, or **`spilled`**.