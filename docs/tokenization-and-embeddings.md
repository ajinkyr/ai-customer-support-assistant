# 2. Tokenization and Embeddings

## 1. Introduction

An LLM cannot directly process text the same way humans read it.

Before processing text, an LLM converts it into numerical representations.

Two fundamental concepts make this possible:

1. **Tokenization:** Converts text into smaller units called tokens.
2. **Embeddings:** Converts tokens into numerical vectors that represent their meaning and context.

Let's understand both concepts step by step.

---

# 2. What is Tokenization?

Tokenization is the process of breaking input text into smaller units called **tokens**.

A token can represent:

- A complete word.
- Part of a word.
- A punctuation mark.
- A number or other text unit.

Consider this sentence:

```text
Java is a popular programming language.
```

A simplified tokenizer might produce:

```text
["Java", " is", " a", " popular", " programming", " language", "."]
```

**Important:** This is an illustrative tokenization. Actual tokens depend on the tokenizer and vocabulary used by the model.

## 2.1 Why Do We Need Tokenization?

Computers work with numerical data.

LLMs therefore need a way to convert human-readable text into a representation that neural networks can process.

Tokenization provides the first step.

The typical flow looks like this:

```text
Human-readable text
        |
        v
    Tokenizer
        |
        v
   List of Tokens
        |
        v
   Token IDs
        |
        v
 Numerical Processing
```

## 2.2 What are Token IDs?

A tokenizer maintains a vocabulary that maps tokens to unique integer IDs.

For example:

| Token | Illustrative Token ID |
|---|---:|
| Java | 1523 |
| is | 318 |
| popular | 8421 |
| programming | 7621 |
| language | 3290 |

These IDs are illustrative and are not actual IDs from a particular model tokenizer.

The sentence:

```text
Java is popular
```

Might become:

```text
[1523, 318, 8421]
```

The model processes these token IDs through its embedding layer.

## 2.3 Word-Level vs Subword Tokenization

There are different approaches to tokenization.

### A. Word-Level Tokenization

Each complete word is treated as a separate token.

Example:

```text
Java is powerful
```

Output:

```text
["Java", "is", "powerful"]
```

**Problem:**

- Vocabulary becomes very large.
- New or uncommon words are difficult to handle.
- Different word forms may require separate vocabulary entries.

### B. Character-Level Tokenization

Each character becomes an individual token.

Example:

```text
Java
```

Output:

```text
["J", "a", "v", "a"]
```

**Problem:**

- Sequences become much longer.
- The model needs to process more tokens.
- Capturing meaningful word-level patterns becomes more difficult.

### C. Subword Tokenization

Subword tokenization breaks words into smaller meaningful or frequently occurring pieces.

Example (illustrative):

```text
unhappiness
```

Could be represented as:

```text
["un", "happi", "ness"]
```

Advantages:

- Handles uncommon words.
- Supports different word forms.
- Balances vocabulary size and sequence length.
- Can represent words that were not seen as complete words during training.

Modern LLMs commonly use subword-oriented tokenization approaches.

---

# 3. What Happens After Tokenization?

Once text is converted into token IDs, the model needs to convert those IDs into numerical vectors.

This is where **embeddings** come into the picture.

## 3.1 What is an Embedding?

An embedding is a numerical vector representing a token or other piece of information.

For example, a token ID might be mapped to a vector:

```text
Token:
Java

Token ID:
1523

Embedding (illustrative):
[0.21, -0.45, 0.87, 0.12, ...]
```

An actual embedding can contain hundreds or thousands of numerical dimensions, depending on the model.

These vectors are learned during model training.

The important idea is that embeddings allow neural networks to work with numerical representations of language.

## 3.2 Why Do We Need Embeddings?

Consider these words:

```text
Java
Python
Programming
Developer
```

They have relationships based on their meanings and usage.

A good embedding model can learn representations that capture useful semantic relationships.

For example:

- Java and Python are both programming languages.
- Developer is related to programming.
- Database is related to application development.

Words or concepts used in similar contexts can develop related vector representations.

**Important:** Similar meaning does not always guarantee identical or even extremely close embeddings. The relationship depends on the model and its training objective.

---

# 4. Token IDs vs Embeddings

These are two different concepts.

| Token ID | Embedding |
|---|---|
| Integer identifier | Numerical vector |
| Identifies a token in a vocabulary | Represents learned features of a token |
| Usually one integer | Contains multiple floating-point values |
| Used to look up an embedding | Used as input to neural network computations |

Example:

```text
Input:
Java

       |
       v

Tokenization:
Java

       |
       v

Token ID:
1523

       |
       v

Embedding Lookup:
[0.21, -0.45, 0.87, 0.12, ...]
```

Think of a token ID as a database key and an embedding as the numerical data retrieved using that key.

---

# 5. How Does an LLM Use Embeddings?

Let's consider the complete flow.

User input:

```text
Explain Java garbage collection.
```

### Step 1: Tokenization

```text
["Explain", " Java", " garbage", " collection", "."]
```

### Step 2: Convert Tokens into IDs

```text
[ID_1, ID_2, ID_3, ID_4, ID_5]
```

### Step 3: Embedding Lookup

Each token ID is mapped to a learned vector.

```text
ID_1 -> [0.12, 0.45, 0.78, ...]
ID_2 -> [0.32, 0.11, 0.91, ...]
ID_3 -> [0.67, 0.23, 0.54, ...]
```

### Step 4: Add Positional Information

The model also incorporates information about token positions.

This helps it distinguish sequences where word order changes the meaning.

For example:

```text
Java calls Python
```

and

```text
Python calls Java
```

Contain similar tokens but express different relationships.

### Step 5: Transformer Processing

The resulting representations are processed through Transformer layers, including self-attention and feed-forward computations.

The model builds contextual representations that help it understand the input and generate an appropriate response.

---

# 6. Static Embeddings vs Contextual Embeddings

This is another important distinction.

## 6.1 Static Embeddings

In traditional embedding approaches, a word generally has the same vector regardless of the sentence in which it appears.

For example:

```text
I deposited money in the bank.
```

```text
I sat near the river bank.
```

A static word embedding generally represents the word "bank" with the same vector in both sentences.

## 6.2 Contextual Embeddings

Transformer-based models build representations based on surrounding context.

Consider:

```text
I deposited money in the bank.
```

Here, bank refers to a financial institution.

```text
I sat near the river bank.
```

Here, bank refers to the side of a river.

The contextual representations can capture this difference.

**Key takeaway:** Modern Transformer-based LLMs generate contextual representations rather than relying only on one fixed representation per word.

---

# 7. Java Developer Perspective

Let's connect these concepts to Java development.

Imagine you are building a customer-support application.

Users can ask questions in different ways:

```text
Where is my order?
```

```text
Can you track my shipment?
```

```text
When will my package arrive?
```

Traditional Java applications might require multiple rules and keyword checks to recognize these variations.

An embedding-based approach can represent text as vectors and compare semantic similarity.

For example:

```text
"Where is my order?"
          |
          v
      Embedding
          |
          v
    [0.21, 0.45, ...]
```

```text
"Can you track my shipment?"
          |
          v
      Embedding
          |
          v
    [0.23, 0.43, ...]
```

These vectors may be close in vector space because the sentences express similar meanings.

This concept is especially useful in:

- Semantic search.
- Recommendation systems.
- Retrieval-Augmented Generation (RAG).
- Document search.
- Knowledge-base applications.
- Customer-support assistants.

## 7.1 Where Does This Fit in a Java AI Application?

A typical enterprise architecture could look like this:

```text
          Java Application
                 |
                 v
           User Question
                 |
                 v
          Embedding Model
                 |
                 v
          Query Vector
                 |
                 v
          Vector Database
                 |
                 v
       Relevant Documents
                 |
                 v
              LLM
                 |
                 v
         Generated Answer
```

Here, Java orchestrates the application, the embedding model converts text into vectors, the vector database retrieves relevant information, and the LLM generates the response.

This is one of the foundational patterns behind RAG applications.

---

# 8. Important Concepts to Remember

| Concept | Meaning |
|---|---|
| Tokenization | Breaking text into tokens |
| Token | A unit of text processed by a tokenizer |
| Vocabulary | Collection of tokens known to a tokenizer |
| Token ID | Integer representing a token |
| Embedding | Numerical vector representing learned features |
| Embedding Dimension | Number of values in an embedding vector |
| Semantic Similarity | Measure of how similar two representations are |
| Contextual Embedding | Representation influenced by surrounding context |
| Vector Database | Database designed to store and search vector representations |

---

# 9. Knowledge Check

Try answering these questions before moving to the next topic.

1. What is tokenization?
2. What is the difference between a token and a token ID?
3. Why do modern LLMs use subword tokenization?
4. What is an embedding?
5. What is the difference between a token ID and an embedding vector?
6. Why do LLMs need positional information?
7. What is the difference between static and contextual embeddings?
8. How can embeddings help identify two sentences with similar meanings?
9. Why are embeddings important in RAG applications?
10. What is the role of a vector database?

---

# 10. Practical Exercise

Imagine you are building an enterprise customer-support assistant.

You receive these three questions:

```text
1. Where is my order?

2. Can you track my shipment?

3. When will my package arrive?
```

Your assignment:

1. Explain how a tokenizer processes these sentences.
2. Explain how token IDs are generated.
3. Explain how an embedding model converts these sentences into vectors.
4. Explain why their embeddings might be semantically similar.
5. Explain how a Java application could use these vectors to retrieve relevant documents.

**Bonus:** Explore how cosine similarity can be used to compare two embedding vectors.

---

# 11. What Should We Learn Next?

The next topic is:

## Transformer Architecture and Self-Attention

We will cover:

1. Why Transformer architecture was introduced.
2. What self-attention actually does.
3. Query, Key and Value (QKV).
4. How attention scores are calculated.
5. Multi-Head Attention.
6. How Transformers understand relationships between tokens.

This will help connect tokenization and embeddings to the actual internal working of an LLM.
