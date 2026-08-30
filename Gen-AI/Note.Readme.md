
---------------------------------------------------------------------------------------------------------------------------------------------------------
## Generative AI (GenAI)

**Generative AI** is a type of AI that can **create new content** such as text, images, audio, video, or code based on the input/prompt provided by the user.

### Simple Example — Chatbot

```text
User Prompt
    ↓
"Write a JavaScript function to reverse a string"
    ↓
   GenAI Model
    ↓
Generated Response
    ↓
function reverse(str) {
  return str.split('').reverse().join('');
}
```

The model doesn't simply retrieve a stored answer—it **generates a new response** based on patterns learned during training.

### Real-World GenAI Examples

| Application             | Generates        |
| ----------------------- | ---------------- |
| ChatGPT                 | Text / answers   |
| GitHub Copilot          | Code             |
| Image generation models | Images           |
| AI voice models         | Speech/audio     |
| Video generation models | Videos           |
| LLM-based assistants    | Text + reasoning |

### GenAI Architecture

```text
              User
                │
              Prompt
                │
                ▼
        ┌────────────────┐
        │   Application  │
        │ Node.js /      │
        │ Python / API   │
        └───────┬────────┘
                │
                ▼
        ┌────────────────┐
        │   LLM Model    │
        │  Transformer   │
        └───────┬────────┘
                │
                ▼
        Generated Content
                │
                ▼
              User
```

### Example: GenAI + RAG

For an enterprise chatbot:

```text
User Question
     ↓
   RAG
     ↓
Search Company Documents
     ↓
Relevant Information
     ↓
     LLM
     ↓
Generated Answer
```

This allows the LLM to generate an answer using **company-specific and up-to-date information** rather than relying only on its training data.

### Interview Answer

> **"Generative AI is a branch of AI that uses models such as Large Language Models to generate new content including text, code, images, audio, and video. Modern GenAI applications commonly use Transformer-based models, and techniques such as RAG can connect these models to enterprise or domain-specific data."**

---------------------------------------------------------------------------------------------------------------------------------------------------------
NLP 
## NLP — Natural Language Processing

**NLP (Natural Language Processing)** is a field of AI that enables computers to **understand, process, analyze, and generate human language**.

### Simple Example

```text
User
  ↓
"I am not happy with my order"
  ↓
      NLP Model
  ↓
Sentiment Analysis
  ↓
Negative 😞
```

### Common NLP Tasks

1. **Text Classification** — Spam / Not Spam
2. **Sentiment Analysis** — Positive / Negative / Neutral
3. **Named Entity Recognition (NER)** — Identify people, places, organizations
4. **Machine Translation** — English → Hindi
5. **Text Summarization** — Long document → Short summary
6. **Question Answering** — Answer questions from text
7. **Text Generation** — Generate human-like text
8. **Speech-to-Text** — Convert speech into text

### NLP Pipeline

```text
Raw Text
   ↓
Tokenization
   ↓
Text Cleaning
   ↓
Embedding / Vectorization
   ↓
NLP Model
   ↓
Prediction / Generated Text
```

### Modern NLP

Traditional NLP used techniques such as **TF-IDF, Bag-of-Words, stemming, and word embeddings**.

Modern NLP commonly uses **Transformers**, including models such as **BERT and GPT**, which use attention mechanisms to understand context.

### Real-World Examples

* Chatbots and virtual assistants
* Google Translate
* Email spam detection
* Customer sentiment analysis
* Search engines
* Document summarization
* Generative AI applications

### Interview Answer

> **"NLP is a branch of AI that enables machines to understand, process, and generate human language. Common NLP tasks include sentiment analysis, text classification, NER, translation, summarization, and question answering. Modern NLP applications largely use Transformer-based models such as BERT and GPT."**

---------------------------------------------------------------------------------------------------------------------------------------------------------

## LLM — Large Language Model

An **LLM (Large Language Model)** is a deep-learning model trained on a **very large amount of text data** to understand and generate human-like language. Most modern LLMs are based on the **Transformer architecture**.

### Simple Example

```text
User Prompt
     ↓
"What is AWS Lambda?"
     ↓
     LLM
     ↓
Understands context
     ↓
Generates response
     ↓
"AWS Lambda is a serverless compute service..."
```

### How an LLM Works

```text
Text
 ↓
Tokenization
 ↓
Token Embeddings
 ↓
Transformer
 ↓
Self-Attention
 ↓
Feed Forward Network
 ↓
Next Token Prediction
 ↓
Generated Response
```

### Key Concepts

* **Tokens** → Text is broken into smaller units.
* **Embeddings** → Tokens are represented as numerical vectors.
* **Self-Attention** → Understands relationships between tokens.
* **Parameters** → Learned weights of the model.
* **Context Window** → Amount of information the model can consider in a request.
* **Inference** → Using the trained model to generate an answer.
* **Fine-tuning** → Further training a model for a specific task/domain.
* **Prompt Engineering** → Designing effective instructions for the model.

### Popular LLMs

* GPT
* Llama
* Claude
* Gemini
* Mistral

### LLM vs Traditional ML

| Traditional ML                     | LLM                                               |
| ---------------------------------- | ------------------------------------------------- |
| Usually task-specific              | General-purpose language capabilities             |
| Often requires feature engineering | Learns representations from large datasets        |
| Smaller datasets/models            | Very large models and datasets                    |
| Classification/regression common   | Text generation, reasoning, summarization, coding |

### LLM + RAG

A very common enterprise architecture:

```text
User Question
      ↓
   Embedding
      ↓
Vector Database
      ↓
Relevant Documents
      ↓
      LLM
      ↓
Generated Answer
```

**RAG (Retrieval-Augmented Generation)** gives the LLM relevant external information before generating the response.

### Interview Answer

> **"An LLM is a large neural network, typically based on the Transformer architecture, trained on massive text datasets to understand and generate natural language. During inference, it predicts tokens sequentially based on the prompt and context. LLMs are used for chatbots, code generation, summarization, translation, question answering, and Generative AI applications."**


---------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------------------------------------------------------------