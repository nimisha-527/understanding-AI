These four terms describe the exact pipeline a Transformer uses at the very end of generation—turning raw math into a chosen word, and controlling whether the AI sounds predictable or creative.

Continuing with our example sentence: **"The robot dropped the cup because it was heavy..."**

---

### 1. Logits (The Raw, Unfiltered Scores)
* **What it means:** The raw, uncalibrated numbers the model outputs for every word in its vocabulary *before* turning them into percentages.
* **In simple words:** Think of logits like raw test points from a strict judge. They can be positive, negative, or zero, and they don't add up to 100.
* **In our robot example:** Right after `"heavy"`, the model scores every word in its dictionary:
  * **`.` (period):** `9.2`
  * **`and`:** `8.5`
  * **`so`:** `7.1`
  * **`banana`:** `-4.8`

*(Softmax then converts those raw logits into clean percentages: **`.` = 52%**, **`and` = 26%**, **`so` = 7%**, **`banana` = 0.00001%**.)*

---

### 2. Greedy Decoding (Always Picking #1)
* **What it means:** Ignoring the percentages and blindly picking whichever word has the highest score every single time.
* **In simple words:** It's like ordering the #1 most popular dish on the menu every time you visit a restaurant.
* **In our robot example:**
  * Between `.` (52%) and `and` (26%), **Greedy Decoding** picks **`.`** every single time—zero exceptions.
* **Pros & Cons:**
  * **Good for:** Math, coding, and factual answers where you want deterministic, repeatable accuracy.
  * **Bad for:** Creative writing—it can sound robotic, predictable, or get stuck in repetitive loops.

---

### 3. Sampling (Rolling a Weighted Dice)
* **What it means:** Picking the next word randomly, where each word's chance of winning matches its Softmax percentage.
* **In simple words:** Imagine a giant prize wheel where `.` takes up 52% of the wheel, `and` takes up 26%, `so` takes up 7%, and `banana` gets a microscopic sliver. You spin the wheel to pick the word.
* **In our robot example:**
  * Most of the time, the wheel still lands on **`.`** (52%) or **`and`** (26%).
  * Occasionally, it lands on **`so`** (7%)—giving the story natural variety every time you hit "Regenerate."
  * *(To stop the wheel from ever landing on absurd words like `banana`, models pair sampling with **Top-K** or **Top-P**, which chop off the tiny tail of unlikely words before spinning).*

---

### 4. Temperature (The "Creativity Dial")
* **What it means:** A number (usually between `0.0` and `2.0`) that divides the **logits** *before* Softmax runs, stretching or flattening the percentages before the dice roll.
* **In simple words:** Temperature controls how bold or cautious the weighted dice roll is.

Here is how different temperature settings reshape the exact same logits (`9.2`, `8.5`, `7.1`) in our robot example:

| Temperature Setting | What It Does to the Math | New Percentages After Softmax | Behavior |
|---|---|---|---|
| **Temperature = 0** | Equivalent to **Greedy Decoding** (no randomness). | **`.` = 100%** (always wins)<br>`and` = 0%<br>`so` = 0% | **Strictly factual & repeatable.** Same prompt produces the exact same output. |
| **Low Temp (`0.2 – 0.4`)** | Sharpens the gap between top logits, pushing the #1 choice closer to 90%+. | **`.` = 86%**<br>`and` = 12%<br>`so` = 0.4% | **Focused & reliable.** Great for code generation, summaries, and Q&A. |
| **Balanced Temp (`0.7 – 1.0`)** | Leaves the original Softmax distribution mostly intact. | **`.` = 52%**<br>`and` = 26%<br>`so` = 7% | **Natural & conversational.** Default setting for most chatbots. |
| **High Temp (`1.5+`)** | Squashes all logits closer together, flattening the percentages so underdogs get a real shot. | **`.` = 31%**<br>`and` = 22%<br>`so` = 11%<br>*(weird words rise)* | **Wild & experimental.** Great for brainstorming, risky for facts (can start inventing nonsense). |

---


### How They Fit Together in Order
1. **Logits** $\rightarrow$ Model calculates raw scores (`9.2`, `8.5`, `7.1`).
2. **Temperature** $\rightarrow$ Scales those raw scores up or down (`logits / T`).
3. **Softmax** $\rightarrow$ Turns scaled scores into percentages (`52%`, `26%`, `7%`).
4. **Greedy vs. Sampling** $\rightarrow$ Either grabs the #1 winner (`Greedy`) or spins the weighted wheel (`Sampling`) to print the final word.


----

### Step-by-Step Numerical Walkthrough between logits and temperature from an example I understood

To illustrate how temperature changes the gap between candidate tokens, the instructor uses a prompt asking for a popular programming language, producing raw logits for five candidates: Python (5), Java (4), C++ (3), Rust (2), and Go (1).

| Temperature (T) | Division Math (Logit/T) | Resulting Scaled Logits | Effect on Token Gaps & Model Behavior |
|---|---|---|---|
| T=1 (Baseline) | 5/1, 4/1, 3/1, 2/1, 1/1 | 5, 4, 3, 2, 1 | No change. Leaves the original gaps (1.0 apart) intact before Softmax. |
| T=0.5 (Low Temp) | 5/0.5, 4/0.5, 3/0.5, 2/0.5, 1/0.5 | 10, 8, 6, 4, 2 | Widens the gaps (2.0 apart). Pushes the top choice (Python) much higher above the rest, making the model more focused, deterministic, and repetitive. |
| T=2 (High Temp) | 5/2, 4/2, 3/2, 2/2, 1/2 | 2.5, 2.0, 1.5, 1.0, 0.5 | Shrinks the gaps (0.5 apart). Pulls all candidates closer together in height, flattening the Softmax probabilities so lower-ranked options (like C++, Rust, or Go) have a much higher chance of being picked—making outputs more varied and creative. |