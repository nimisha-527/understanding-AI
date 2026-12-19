Yes—each token gets a vector with thousands of dimensions, and **Q, K, and V are three separate vectors** projected from that embedding rather than a single combined format.

### How a Single Token Moves Through Dimensions and QKV

1. **Token to Embedding Vector ($X$):** Before QKV is created, each token is converted into **one** dense vector of size $d_{\text{model}}$ (the model's hidden dimension). Depending on model size, this single vector typically has **768 to 8,192+ dimensions**.
2. **Three Separate Linear Projections ($Q$, $K$, $V$):** Inside an attention layer, the model multiplies that token's embedding vector $X$ by three distinct learned weight matrices ($W_Q$, $W_K$, and $W_V$). This produces **three separate vectors per token**, each carrying a distinct role:
   * **Query ($Q$):** Represents what contextual features this token is looking for in other tokens.
   * **Key ($K$):** Acts as a searchable index describing what this token contains so other queries can match against it.
   * **Value ($V$):** Carries the actual content payload passed forward once attention weights are calculated.
3. **Why Multi-Head Attention Splits Those Thousands of Dimensions:** Taken as a whole across the layer, a token's $Q$, $K$, and $V$ projections each span thousands of dimensions (typically matching $d_{\text{model}}$). Rather than running one massive comparison, **Multi-Head Attention** divides those dimensions across parallel heads (`d_head = d_model / num_heads`) so each head tracks different syntactic or semantic relationships before concatenating the results into the **Contextual Output ($Z$)**.

### Example Vector Shapes for One Token (`d_model = 4,096`, `32` Heads)

| Stage | Tensor | Dimensions per Token | What It Represents |
| :--- | :--- | :--- | :--- |
| **Input Embedding** | $X$ | `4,096` | Single static + positional vector for the token |
| **Full Q / K / V Projections** | $Q$, $K$, $V$ | `4,096` **each** (3 separate vectors) | Learned query, key, and value spaces (`12,288` numbers total) |
| **Per Attention Head (1 of 32)** | $Q_i$, $K_i$, $V_i$ | `128` **each** (`4,096 / 32`) | Subspace slice used in scaled dot-product attention |
| **Contextual Output** | $Z$ | `4,096` | Context-aware token vector passed to the next layer |

*(Note: In newer architectures using Grouped-Query Attention, $K$ and $V$ often use fewer total heads—and therefore fewer total dimensions—than $Q$ to shrink memory usage during inference.)*