# 3. Transformer Architecture and Self-Attention

## 1. Introduction

In the previous topics, we learned:

- What an LLM is.
- How next-token prediction works.
- How tokenization converts text into tokens.
- How token IDs are mapped to embeddings.
- Why positional information is important.

Now the next question is:

**How does an LLM understand the relationship between different tokens in a sentence?**

The answer is the **Transformer architecture**, particularly its self-attention mechanism.

Transformers are the foundation of most modern LLM architectures.

Examples include GPT, Claude, Gemini and Llama.

---

# 2. What is Transformer Architecture?

A Transformer is a neural network architecture designed to process sequences using attention mechanisms.

It was introduced in the 2017 research paper:

**"Attention Is All You Need"**

The Transformer architecture introduced an attention-based approach that allows models to capture relationships between different positions in a sequence.

Before Transformers, sequence-processing models commonly used architectures such as:

- RNN (Recurrent Neural Network)
- LSTM (Long Short-Term Memory)
- GRU (Gated Recurrent Unit)

These architectures processed sequences recurrently, whereas Transformers use attention mechanisms to process relationships across sequence positions.

## 2.1 Why Were Transformers Needed?

Consider this sentence:

```text
The animal didn't cross the road because it was tired.
```

What does the word "it" refer to?

It refers to "the animal".

Now consider:

```text
The animal didn't cross the road because it was busy.
```

Depending on the context, understanding relationships between words is important for interpreting the sentence.

A Transformer uses attention to calculate how much different tokens should influence the representation of another token.

This helps the model capture contextual relationships.

## 2.2 High-Level Transformer Architecture

A Transformer contains several important components:

1. Input embeddings.
2. Positional information.
3. Self-attention.
4. Feed-forward neural networks.
5. Residual connections and normalization.

A simplified Transformer block looks like this:

```text
       Input Embeddings
               |
               v
     Positional Information
               |
               v
        Self-Attention
               |
               v
      Add & Layer Normalization
               |
               v
      Feed-Forward Network
               |
               v
      Add & Layer Normalization
               |
               v
        Output Representations
```

These blocks are typically stacked multiple times.

**Note:** This is a simplified representation. Actual architectures have additional implementation details.

---

# 3. What is Self-Attention?

Self-attention is a mechanism that allows each token to calculate how much attention it should pay to other tokens in the same input sequence.

Let's understand this with an example.

```text
Java is a popular programming language.
```

When processing the token "programming", the model can calculate attention weights for other tokens, such as:

- Java
- is
- a
- popular
- language

These weights determine how strongly the other token representations contribute to the contextual representation of "programming".

The model learns useful attention patterns during training.

## 3.1 Simple Example

Consider:

```text
The developer fixed the bug because he understood the code.
```

To interpret "he", the model needs information about the surrounding words.

Self-attention allows the representation of "he" to incorporate information from other relevant tokens, including "developer".

This is one way Transformers build contextual representations.

---

# 4. Understanding Query, Key and Value (QKV)

This is the most important part of understanding self-attention.

Every input embedding is transformed into three different vectors:

1. Query (Q)
2. Key (K)
3. Value (V)

Let's understand them using a simple analogy.

Imagine you are searching for a document in an enterprise knowledge base.

- **Query:** What information am I looking for?
- **Key:** What information does each document represent?
- **Value:** What actual information does each document contain?

The attention mechanism compares queries with keys to determine how much information to take from each value.

## 4.1 Query (Q)

Query represents what a token is looking for from other tokens.

Think of it as a search request.

For example:

When processing "he", the model may need information that helps identify the person being discussed.

## 4.2 Key (K)

Key represents the features that other tokens expose for matching.

Think of it as searchable metadata.

The Query is compared against Keys to calculate relevance scores.

## 4.3 Value (V)

Value represents the information that can be contributed by a token.

After calculating attention weights, the model combines Value vectors to generate a contextual representation.

### QKV Summary

| Component | Meaning | Analogy |
|---|---|---|
| Query | What am I looking for? | Search query |
| Key | How can I be matched? | Searchable metadata |
| Value | What information do I provide? | Actual document content |

---

# 5. How Does Self-Attention Work?

Let's break the process into steps.

Consider three tokens:

```text
Java is powerful
```

Assume each token has an embedding vector.

### Step 1: Generate Q, K and V

The input embeddings are multiplied by three learned weight matrices.

```text
Input Embeddings
       |
       +------------------+
       |         |        |
       v         v        v
     Query      Key     Value
       Q         K        V
```

Mathematically:

Q = X × WQ

K = X × WK

V = X × WV

Where:

- X = Input embedding matrix.
- WQ = Query weight matrix.
- WK = Key weight matrix.
- WV = Value weight matrix.

These weight matrices are learned during model training.

### Step 2: Calculate Attention Scores

The model compares each Query with the Keys.

The similarity scores are calculated using dot products.

```text
Attention Scores = Q × KT
```

Here, KT represents the transposed Key matrix.

A higher score generally means stronger relevance before normalization.

### Step 3: Scale the Scores

The scores are divided by the square root of the key dimension.

```text
Scaled Scores = Q × KT / √dk
```

Where:

- dk = Dimension of the Key vectors.

Scaling helps control the magnitude of dot-product scores.

### Step 4: Apply Softmax

The scaled scores are passed through the Softmax function.

Softmax converts them into normalized weights.

For example:

| Token | Illustrative Attention Weight |
|---|---:|
| Java | 0.70 |
| is | 0.10 |
| powerful | 0.20 |

These weights sum to 1.

They represent the relative contribution of each Value vector for a particular Query.

### Step 5: Calculate Weighted Values

The attention weights are multiplied by the corresponding Value vectors.

```text
Attention Output = Softmax(Q × KT / √dk) × V
```

The result is a contextual representation.

This is the core self-attention formula.

---

# 6. Visualizing the Complete Self-Attention Process

```text
         Input Embeddings
                 |
        +--------+--------+
        |        |        |
        v        v        v
      Query     Key     Value
        |        |        |
        +--------+        |
             |            |
             v            |
       Q × Transpose(K)   |
             |            |
             v            |
          Scaling         |
             |            |
             v            |
           Softmax        |
             |            |
             +------------+
                    |
                    v
             Weighted Sum
                    |
                    v
           Attention Output
```

Remember this formula:

```text
Attention(Q, K, V) =
Softmax(Q × KT / √dk) × V
```

If you understand this formula and what Q, K and V represent, you understand the fundamental mechanism of self-attention.

---

# 7. What is Multi-Head Attention?

So far, we have discussed one attention operation.

But a Transformer generally uses multiple attention heads.

This is called **Multi-Head Attention**.

Why?

Because different attention heads can learn different relationships between tokens.

For example, consider:

```text
The Java developer deployed the application
because he completed the testing.
```

Different attention heads might learn to capture different patterns:

- Relationships between developer and he.
- Relationships between deployed and application.
- Relationships between testing and completed.

These are illustrative patterns, not fixed rules assigned to individual heads.

## 7.1 How Multi-Head Attention Works

Each attention head has its own learned Query, Key and Value projections.

```text
                 Input
                   |
        +----------+----------+
        |          |          |
        v          v          v
     Head 1     Head 2     Head 3
        |          |          |
        v          v          v
    Attention  Attention  Attention
        |          |          |
        +----------+----------+
                   |
                   v
               Concatenate
                   |
                   v
            Output Projection
                   |
                   v
              Final Output
```

The outputs of the attention heads are concatenated and passed through an output projection.

### Why Is This Useful?

Multi-head attention allows the model to learn different types of relationships in parallel.

It provides a richer representation than relying on a single attention operation.

---

# 8. What is Feed-Forward Neural Network?

After the attention operation, Transformer blocks generally contain a feed-forward neural network.

Its purpose is to further transform the contextual representations.

A simplified representation:

```text
Attention Output
       |
       v
   Linear Layer
       |
       v
   Activation
       |
       v
   Linear Layer
       |
       v
  Transformed Output
```

The feed-forward network operates on each sequence position independently, using shared parameters across positions.

Attention mixes information across token positions, while the feed-forward network applies learned transformations to the resulting representations.

---

# 9. What are Residual Connections and Layer Normalization?

Transformer architectures also use residual connections and normalization.

## 9.1 Residual Connections

Residual connections add the input of a sub-layer to its output.

Simplified:

```text
Input --------+
   |          |
   v          |
Transformer   |
Operation     |
   |          |
   v          |
 Output       |
   |          |
   +----------+
        |
        v
   Combined Output
```

Mathematically:

```text
Output = Input + Transformation(Input)
```

This helps information and gradients flow through deeper networks.

## 9.2 Layer Normalization

Layer normalization normalizes activations within a layer's representation.

It helps improve training stability.

Transformer implementations differ in the exact placement of normalization and residual connections.

---

# 10. Encoder vs Decoder Architecture

The original Transformer paper introduced two major components:

## 10.1 Encoder

The encoder processes input sequences and creates contextual representations.

It uses bidirectional self-attention, allowing each position to attend to other positions in the input.

It is useful for tasks such as language understanding.

## 10.2 Decoder

The decoder generates output sequences.

It uses causal (masked) self-attention so that a position cannot attend to future tokens.

This preserves the autoregressive generation process.

## 10.3 Common Transformer Architecture Types

| Architecture | Description | Example |
|---|---|---|
| Encoder-only | Focuses on understanding input | BERT |
| Decoder-only | Focuses on autoregressive generation | GPT, Llama |
| Encoder-decoder | Uses an encoder and decoder | T5 |

For our LLM application development journey, decoder-only architecture is particularly important because many popular generative LLMs use it.

---

# 11. Java Developer Perspective

Let's connect Transformer architecture to enterprise application development.

Imagine building a Java-based customer-support assistant.

User request:

```text
I paid twice for order 12345.
Please refund one payment.
```

The processing flow might look like this:

```text
          Java Application
                  |
                  v
             User Input
                  |
                  v
              Tokenizer
                  |
                  v
          Token Embeddings
                  |
                  v
          Transformer Layers
                  |
          +-------+-------+
          |               |
          v               v
      Attention       Feed Forward
          |               |
          +-------+-------+
                  |
                  v
           LLM Generation
                  |
                  v
          Structured Output
                  |
                  v
          Java Backend Logic
                  |
                  v
       Authorization & Validation
                  |
                  v
          Refund Service API
```

The LLM interprets the user's request and can propose a refund action.

The Java backend validates:

- Does order 12345 exist?
- Does it belong to the authenticated user?
- Was the payment actually duplicated?
- Is the refund permitted?
- Has the refund already been processed?

Only after validation should the backend execute the transaction.

**Architectural principle:** Let the LLM interpret and assist. Let Java enforce business rules and control execution.

---

# 12. Key Takeaways

1. Transformers are neural network architectures based on attention mechanisms.
2. Self-attention helps tokens incorporate information from other tokens.
3. Query represents what a token is looking for.
4. Key represents what a token exposes for matching.
5. Value represents the information contributed by a token.
6. Attention scores are calculated using Query-Key dot products.
7. Softmax converts scores into normalized attention weights.
8. Weighted Values produce contextual representations.
9. Multi-Head Attention allows different attention patterns to be learned in parallel.
10. Feed-forward networks further transform token representations.
11. Residual connections and layer normalization support stable deep-network training.
12. Decoder-only Transformers use causal attention for autoregressive generation.

---

# 13. Knowledge Check

Try answering these questions without looking at the notes.

1. What is Transformer architecture?
2. Why were Transformers important compared with traditional recurrent architectures?
3. What is self-attention?
4. What do Query, Key and Value represent?
5. Why do we calculate Query multiplied by the transpose of Key?
6. Why do we divide attention scores by the square root of the key dimension?
7. What is the role of Softmax?
8. Why do Transformers use Multi-Head Attention?
9. What is the role of a feed-forward neural network?
10. What are residual connections?
11. What is the difference between encoder-only and decoder-only architectures?
12. Why does a decoder-only LLM use causal masking?

---

# 14. Practical Assignment

You are designing an AI-powered enterprise customer-support assistant.

A user enters:

```text
I ordered a laptop last week.
The delivery is delayed.
Can you tell me when it will arrive?
```

Your assignment:

1. Explain how the sentence is tokenized.
2. Explain how tokens become embeddings.
3. Explain how Query, Key and Value are generated.
4. Explain how self-attention helps the model understand relationships between words.
5. Explain why multiple attention heads are useful.
6. Explain how the LLM generates a response.
7. Explain how a Java backend can retrieve the actual delivery status.

**Bonus exercise:**

Implement a small Java program that calculates the dot product between two vectors.

Example:

```java
public class VectorExample {

    public static void main(String[] args) {

        double[] query = {0.2, 0.5, 0.8};
        double[] key = {0.3, 0.4, 0.7};

        double dotProduct = 0;

        for (int i = 0; i < query.length; i++) {
            dotProduct += query[i] * key[i];
        }

        System.out.println("Dot Product: " + dotProduct);
    }
}
```

This is not a complete attention implementation, but it demonstrates the basic mathematical operation used when calculating attention scores.

---

# 15. Next Topic

## Context Window, Inference and Decoding Strategies

In the next topic, we will explore:

1. What is a context window?
2. How do LLMs manage long conversations?
3. What happens when the context limit is reached?
4. What is inference?
5. What are temperature and Top-K sampling?
6. What is Top-P sampling?
7. What is greedy decoding?
8. Why can the same prompt produce different responses?

These concepts will help us understand how LLMs behave in real-world applications.
