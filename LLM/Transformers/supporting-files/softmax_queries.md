# Softmax is applied even during multi head attention and logits projection which happens at the end of step output projection?


The confusion comes from mixing up the two separate places where softmax appears in a transformer:

1. Inside Multi-Head Attention (Shown in your example): Softmax is applied to the $Q \cdot K^T$ dot-product scores between tokens (like "it" and "laptop"). This happens inside every single layer.
2. At the Very End of the Model (Vocabulary Logits): Softmax is applied across the entire vocabulary (e.g., 128,000 possible next words) to predict the next token.

Here is how your example maps directly to the two roles of softmax:

1. Softmax Inside Attention = Token-to-Token Routing
In your walkthrough:
- Step 2 & 3: "it" compares its Query against the Keys of "Nimisha", "placed", "laptop", and "it". Softmax turns those 4 relevance scores into attention weights (0.18, 0.15, 0.40, 0.27) that sum to 1.0.
- Step 4: Those weights blend the Value (V) vectors into [2.07, 1.77, 4.27].
- Where the "No Softmax" rule applies: Right after Step 4, when the model concatenates all attention heads and multiplies by the output projection matrix ($W^{O}$), no softmax is applied. The resulting vector [2.07, 1.77, 4.27] stays as raw numbers (an intermediate layer activation) and passes into the feed-forward network and the next transformer layer.

2. Softmax at the Final Output = Next-Word Prediction
After that updated "it" vector passes through all transformer layers (say, 32 layers of attention + feed-forward blocks without any softmax between layers):
- The final hidden state for "it" is multiplied by the vocabulary matrix ($W_{vocab}$).
- This produces final vocabulary logits—one raw score for every word in the dictionary (e.g., "on": 8.4, "down": 7.9, "banana": -2.1).
- Final Softmax is applied here so the model can pick the next word after "Nimisha placed laptop it..." (such as "down" or "on").

In short: Attention softmax decides which past words to copy information from ("it" $\rightarrow$ "laptop"), whereas final vocabulary softmax decides which new word to output next.