walk through a concrete numerical example of how $Q$, $K$, and $V$ dot products calculate relevance between two words
Let's use a 4-word sentence

"Nimisha placed laptop it"

To keep the math readable, imagine our model has 3 dimensions ($d_{\text{head}} = 3$) instead of 128 or 4,096, and we want to figure out what the word "it" refers to.

### Step 1: Every Word Gets a $Q$, $K$, and $V$ Vector
After multiplying each token's embedding by the learned weight matrices ($W_Q, W_K, W_V$), the model generates 3-dimensional vectors for each word. We focus on the Query ($Q$) of "it" (what "it" is looking for) and the Keys ($K$) and Values ($V$) of all words (what each word advertises and carries):

Query for "it" ($Q_{\text{it}}$): $[1.0, 0.8, 0.0]$ (Looking for: a physical object / singular noun)

| Token | Key Vector ($K$) — "What I advertise" | Value Vector ($V$) — "My actual meaning" |
| :--- | :--- | :--- |
| "Nimisha" | $[0.2, 0.1, 0.9]$ (Person / proper noun) | $[10, 0, 0]$ |
| "placed" | $[0.0, 0.0, 0.2]$ (Past-tense action verb) | $[0, 10, 0]$ |
| "laptop" | $[0.9, 0.9, 0.1]$ (Physical object / singular noun) | $[0, 0, 10]$ |
| "it" | $[0.5, 0.5, 0.0]$ (Pronoun) | $[1, 1, 1]$ |

### Step 2: Calculate Relevance Using Dot Products ($Q_{\text{it}} \cdot K$)
To measure how well "it" matches each word, the model computes the dot product—multiplying matching positions and adding them up. When two vectors point in the same direction (high alignment), the dot product is large.

"it" $\cdot$ "Nimisha":
$(1.0 \times 0.2) + (0.8 \times 0.1) + (0.0 \times 0.9) = 0.20 + 0.08 + 0 = 0.28$

"it" $\cdot$ "placed":
$(1.0 \times 0.0) + (0.8 \times 0.0) + (0.0 \times 0.2) = 0 + 0 + 0 = 0.00$

"it" $\cdot$ "laptop":
$(1.0 \times 0.9) + (0.8 \times 0.9) + (0.0 \times 0.1) = 0.90 + 0.72 + 0 = 1.62$

"it" $\cdot$ "it":
$(1.0 \times 0.5) + (0.8 \times 0.5) + (0.0 \times 0.0) = 0.50 + 0.40 + 0 = 0.90$

### Step 3: Scale and Convert to Attention Weights (Softmax)
In a real Transformer, those raw dot products are divided by $\sqrt{d_{\text{head}}}$ (here $\sqrt{3} \approx 1.732$) to keep numbers stable before applying Softmax, which converts the scores into percentages that add up to 1.0 (100%):

Scaled scores:

"Nimisha": $0.28 / 1.732 \approx 0.16$

"placed": $0.00 / 1.732 = 0.00$

"laptop": $1.62 / 1.732 \approx 0.94$

"it": $0.90 / 1.732 \approx 0.52$

After Softmax ($\frac{e^{\text{score}}}{\sum e^{\text{scores}}}$):

"Nimisha": ~18% ($0.18$)

"placed": ~15% ($0.15$)

"laptop": ~40% ($0.40$) $\leftarrow$ Highest relevance!

"it": ~27% ($0.27$)

(Note: With 128 dimensions and sharper weights in a trained model, "laptop" typically gets closer to 85%–95% of the attention weight.)

### Step 4: Blend the Value Vectors ($V$) to Update "it"
Finally, the model multiplies each word's Value ($V$) by its attention percentage and adds them together to create a brand-new, context-aware vector for "it":

$$\text{New } V_{\text{it}} = 0.18 \cdot [10, 0, 0] + 0.15 \cdot [0, 10, 0] + 0.40 \cdot [0, 0, 10] + 0.27 \cdot [1, 1, 1]$$

$$\text{New } V_{\text{it}} = [1.80, 0, 0] + [0, 1.50, 0] + [0, 0, 4.00] + [0.27, 0.27, 0.27] = [2.07, 1.77, 4.27]$$

The third slot (which originally held "laptop"'s meaning of 10) now dominates the vector for "it" (4.27). As this vector moves up to the next layer of the neural network, "it" no longer acts like a generic pronoun—it carries the mathematical identity of a laptop.