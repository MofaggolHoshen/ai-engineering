# Chapter 1: Introduction to AI Engineering

## Learning Outcomes

এই chapter পড়ার শেষে পাঠক:

- AI Engineering কী, এবং এটি কীভাবে ML Engineering ও traditional software engineering-এর সঙ্গে সম্পর্কিত তা বুঝবে।
- AI, Machine Learning, Deep Learning এবং Generative AI-এর অন্তর্ভুক্তি বুঝবে।
- LLM-এর training এবং inference-এর মৌলিক পার্থক্য বুঝবে।
- Token, tokenizer, context window এবং next-token prediction কীভাবে কাজ করে তা ব্যাখ্যা করতে পারবে।
- Temperature এবং top-p-এর engineering trade-offs বুঝবে।
- একটি LLM response generation request-এর উচ্চস্তরের lifecycle বর্ণনা করতে পারবে।

## 1.1 AI Engineering কী?

**AI Engineering** হলো AI models-কে dependable software systems-এ পরিণত করার discipline। এতে model selection, application integration, data pipeline, prompting, retrieval, evaluation, security, observability, deployment এবং ongoing operations অন্তর্ভুক্ত।

একটি traditional application নির্দিষ্ট rules এবং data ব্যবহার করে output তৈরি করে। উদাহরণ:

```csharp
if (amount > dailyLimit)
{
    return "Transfer denied";
}
```

একটি AI application probability-based model ব্যবহার করে content বা decisions generate করে। একই input-এর জন্য model-এর reasoning বা answer-এর variation থাকতে পারে। এই variationকে controlled এবং measurable করতে হলে application-এ validation, context management, guardrails এবং evaluation প্রয়োজন।

AI Engineering-এর মূল প্রশ্ন হচ্ছে:

- কোন সমস্যার জন্য AI appropriate?
- কোন model বা provider ব্যবহার করা হবে?
- Application কী context বা tools প্রদান করবে?
- Model-এর output কীভাবে validate ও safely execute করা হবে?
- Cost, latency এবং quality trade-offs কী?
- Production-এ behavior কীভাবে monitor ও improve করা হবে?

## 1.2 AI-এর বিভিন্ন স্তর

### Artificial Intelligence

Artificial Intelligence হলো broad discipline। এটি এমন systems তৈরি করে যা perception, reasoning, learning বা problem-solving-এর behavior প্রদর্শন করতে পারে।

### Machine Learning

Machine Learning হলো AI-এর একটি অংশ। এতে system data থেকে patterns শেখে। Training examples থেকে learned parameters তৈরি হয়।

Machine learning-এর সাধারণ categories:

- **Supervised learning:** Labeled examples থেকে prediction শেখা।
- **Unsupervised learning:** Data-তে pattern বা cluster খোঁজা।
- **Reinforcement learning:** Actions ও rewards-এর ভিত্তিতে policy শেখা।

### Deep Learning

Deep Learning হলো machine learning-এর একটি subset, যেখানে multi-layer neural networks ব্যবহার করা হয়। Image recognition, speech processing এবং language modeling-এর জন্য এটি widely used।

### Generative AI

Generative AI এমন AI যা নতুন text, image, audio, code বা video generate করতে পারে। Large Language Models হলো Generative AI-এর এক গুরুত্বপূর্ণ type।

একটি সাধারণ hierarchy হলো:

```text
Artificial Intelligence
└── Machine Learning
    └── Deep Learning
        └── Generative AI
            └── Large Language Models
```

## 1.3 AI Engineer, ML Engineer এবং Data Scientist

### AI Engineer

AI Engineer AI models-কে application, API, workflow এবং infrastructure-র সঙ্গে integrate করে। মূল কাজ:

- LLM বা other model API integrate করা
- RAG এবং tool calling implement করা
- prompts এবং structured outputs design করা
- evaluation এবং guardrails তৈরি করা
- deployment, cost এবং observability manage করা

### ML Engineer

ML Engineer data pipelines, training, model serving এবং machine learning infrastructure নিয়ে কাজ করে। ML Engineer-এর responsibilities-এর মধ্যে:

- Dataset preparation
- Model training ও tuning
- Experiment tracking
- Model deployment
- Serving performance এবং reliability

### Data Scientist

Data Scientist data analysis, experimentation এবং statistical modeling করে। তারা feature, hypothesis, metric এবং business outcome নিয়ে কাজ করে।

এই roles-এর মধ্যে আলাদা boundaries সবসময় থাকে না। একটি small team-এ একই engineer modeling, application integration এবং operations-এর সবকিছু করতে পারে।

## 1.4 Traditional Software Engineering বনাম AI Engineering

| ক্ষেত্র | Traditional Software | AI-Enabled Software |
| --- | --- | --- |
| Core behavior | Explicit rules এবং deterministic logic | Probabilistic prediction এবং generation |
| Data | Database, files এবং API payload | Model context, retrieval data এবং training knowledge |
| Testing | Known inputs এবং exact outputs | Scenarios, statistical quality এবং reference evaluations |
| Error handling | Exceptions এবং validation rules | Hallucination, ambiguity, unsafe or malformed outputs |
| State | Application state এবং database | Conversation, memory, retrieved context এবং model state |
| Change | Code or configuration deploy | Model, prompt, retrieval index বা data update |

Traditional এবং AI engineering পরস্পর-বিরোধী নয়। একটি production system-এ:

- Business rules-কে deterministic code-তে রাখা হয়।
- AI-কে language understanding বা generation-এর জন্য ব্যবহার করা হয়।
- Output-কে schema এবং authorization rules দিয়ে validate করা হয়।
- Final decisions-এ human approval বা fallback logic থাকতে পারে।

## 1.5 একটি C# Developer AI Engineering-তে কীভাবে এগোবে

.NET-এর existing concepts AI systems design করতে সরাসরি ব্যবহার করা যায়।

| C# / .NET Concept | AI Engineering Use |
| --- | --- |
| Dependency Injection | AI providers, embedders এবং vector stores swap করা |
| Interface abstraction | `IChatClient` বা repository-like abstraction দিয়ে provider change করা |
| REST API | AI-enabled endpoints এবং streaming responses expose করা |
| BackgroundService | Ingestion, evaluation এবং scheduled agent jobs run করা |
| Options pattern | Model, temperature এবং token limits configure করা |
| Middleware | Security, logging, tracing এবং policy enforce করা |
| Distributed system patterns | Queue, retry, circuit breaker এবং idempotency implement করা |

উদাহরণ হিসেবে একটি minimal chat service:

```csharp
public sealed class ChatService
{
    private readonly IChatClient chatClient;

    public ChatService(IChatClient chatClient)
    {
        this.chatClient = chatClient;
    }

    public async Task<string> AnswerAsync(
        string prompt,
        CancellationToken cancellationToken)
    {
        var response = await chatClient.CompleteAsync(
            prompt,
            cancellationToken: cancellationToken);

        return response.Text ?? string.Empty;
    }
}
```

এখানে `IChatClient` implementation provider-specific details encapsulate করে। Application tokenization বা model internals সরাসরি implement করে না।

## 1.6 Model Parameters ও Training

### Model Parameters

**Model parameters** বা **weights** হলো numerical values যা model training-এর সময় শেখে। এগুলো model-এর ভেতরে stored থাকে এবং কোনো user prompt-এর কারণে পরিবর্তিত হয় না।

একটি simplified example:

```text
w1 = 0.75
w2 = 0.32
w3 = -0.18
w4 = 0.91
```

বাস্তব LLM-তে parameters billions বা trillion-scale হতে পারে। Parameters language patterns এবং learned representations encode করে।

### Training

Training-এর সময় model:

1. একটি prediction তৈরি করে।
2. Prediction-এর error বা loss হিসাব করে।
3. Parameters adjust করে।
4. হাজার বা কোটি iterations-এর পর learned model তৈরি করে।

Training data external knowledge-এর একটি source হলেও model সব data একটি searchable database হিসেবে রাখে না। Training-এর পর model-এর knowledge fixed, stale বা incomplete হতে পারে।

### Inference

Inference হলো trained model ব্যবহার করে নতুন input-এ prediction বা generation। সাধারণ inference-এর সময় parameters পরিবর্তিত হয় না।

Prompt processing-এর সময় তৈরি হতে পারে:

- **Token IDs:** Prompt-এর numerical representation।
- **Embeddings:** Token বা text-এর contextual representations।
- **Activations:** Model-এর intermediate computation values।

Prompt, token IDs এবং model parameters তিনটি পৃথক ধারণা।

## 1.7 Token এবং Tokenization

**Token** হলো model processing-এর একটি unit। একটি token হতে পারে:

- একটি complete word
- Word-এর একটি অংশ
- punctuation
- whitespace বা character sequence

`programming` একটি word হলেও কোনো tokenizer এটিকে একাধিক token হিসেবে ভাগ করতে পারে।

**Tokenizer** text-কে model vocabulary অনুযায়ী tokens এবং তারপর token IDs-তে রূপান্তর করে।

```text
Text:
Explain Dependency Injection in C#

Example token IDs:
1234 567 890 234 45
```

Token IDs-এর বাস্তব value tokenizer এবং model অনুযায়ী পরিবর্তিত হয়।

## 1.8 Input এবং Output Tokens

Model API সাধারণত request-এর খরচ দুই ভাগে হিসাব করে:

| Type | Meaning |
| --- | --- |
| Input tokens | System instructions, prompt, retrieval context এবং conversation history |
| Output tokens | Model-generated response |

যদি 500 input token এবং 300 output token থাকে:

```text
Total = 500 + 300 = 800 tokens
```

Input ও output token-এর unit cost provider অনুযায়ী আলাদা হতে পারে। Long context latency এবং infrastructure cost বাড়াতেও পারে।

## 1.9 Context Window

**Context window** হলো একটি model এক request-এ কত input এবং output token process করতে পারে তার limit।

ধরো একটি model-এর limit 16,000 tokens:

| Component | Tokens |
| --- | --- |
| System instructions | 1,000 |
| User prompt | 500 |
| Retrieved documents | 12,000 |
| Conversation history | 3,000 |
| **Total input** | **16,500** |

এই request context window-এর বাইরে। Application request reject হওয়ার আগে context সামলানোর strategy ব্যবহার করতে পারে।

Common strategies:

- Top-K retrieval
- Token budget
- Conversation summarization
- Context compression
- Reserved output capacity

C#-এর একটি simplified budget class:

```csharp
public sealed class TokenBudget
{
    public required int MaxContextTokens { get; init; }
    public required int ReservedOutputTokens { get; init; }

    public int AvailableInputTokens =>
        MaxContextTokens - ReservedOutputTokens;
}
```

এটি model-specific token counting নয়। Provider-এর tokenizer ও API metadata ব্যবহার করে actual counts হিসাব করতে হবে।

## 1.10 Next-Token Prediction

LLM সাধারণত একটি complete response একসঙ্গে তৈরি করে না। এটি step-by-step next token predict করে।

Prompt:

```text
The capital of France is
```

একটি simplified probability distribution:

| Candidate | Probability |
| --- | --- |
| Paris | 85% |
| London | 8% |
| Berlin | 4% |
| Rome | 3% |

Model প্রথমে `Paris` নির্বাচন করতে পারে। এরপর generated text context-এর অংশ হয়:

```text
The capital of France is Paris
```

পরবর্তী token prediction চলতে থাকে যতক্ষণ:

- stop sequence পাওয়া যায়,
- length limit পৌঁছায়, বা
- model end-of-response signal তৈরি করে।

এই process-কে **autoregressive generation** বলা হয়।

## 1.11 Temperature

**Temperature** next-token probability distribution কতটা concentrated বা diverse হবে তা নিয়ন্ত্রণ করে।

| Temperature | সাধারণ ব্যবহার |
| --- | --- |
| 0 to 0.2 | Extraction, classification এবং deterministic transformations |
| 0.3 to 0.7 | Technical explanation এবং general conversation |
| 0.8 to 1.0+ | Creative writing এবং diverse generation |

Temperature low হলেও provider-independent determinism guaranteed নয়। Model, provider এবং API configuration অনুযায়ী response variation থাকতে পারে।

Banking transaction classification-এর উদাহরণ:

```csharp
public enum TransactionCategory
{
    Food,
    Transport,
    Shopping,
    Healthcare
}
```

Classification-এর জন্য low temperature ব্যবহার করা যেতে পারে, কিন্তু low temperature alone reliability নিশ্চিত করে না। Structured output, allowed-value validation এবং fallback logic-ও প্রয়োজন।

## 1.12 Top-P

**Top-p**, বা nucleus sampling, cumulative probability-এর ভিত্তিতে candidate token pool নির্ধারণ করে।

উদাহরণ:

| Token | Probability |
| --- | --- |
| Food | 70% |
| Shopping | 20% |
| Transport | 8% |
| Other | 2% |

Top-p 0.90 হলে প্রথম দুটি candidate pool-এ থাকতে পারে কারণ তাদের cumulative probability 90%।

Temperature এবং top-p উভয়ই sampling behavior নিয়ন্ত্রণ করে। Two parameters একসঙ্গে পরিবর্তন না করে, একটি parameter ধরে অন্যটি test করা debugging ও evaluation সহজ করে।

## 1.13 Complete LLM Response Generation Lifecycle

### Chapter 01 — Lesson 03

এখন পর্যন্ত আমরা শিখেছি Model Parameters, Tokenization, Inference, Context Window, Next-token Prediction, Temperature এবং Top-P।

এবার দেখব, একজন User প্রশ্ন করলে LLM-এর ভেতরে শুরু থেকে শেষ পর্যন্ত কী ঘটে।

### Complete Architecture

ধরো, তোমার ASP.NET Core AI Chat Application-এ User প্রশ্ন করল:

```text
Explain Dependency Injection in C# with an example.
```

সম্পূর্ণ flow:

```text
1. User Prompt
   Natural language input
       ↓
2. Tokenization
   Text → Tokens → Token IDs
       ↓
3. Model Processing
   Token embeddings + Transformer computation + existing weights
       ↓
4. Next-token Prediction
   Candidate token scores এবং probabilities
       ↓
5. Sampling
   Temperature এবং Top-P influence token selection
       ↓
6. Autoregressive Generation
   Selected token next input context-এ যুক্ত হয়; repeat
       ↓
7. Final Response
   Generated tokens → decoded text
```

এটি একটি simplified conceptual lifecycle। বাস্তব Transformer model-এ আরও অনেক internal operation থাকে।

### প্রতিটি ধাপ একটু বিস্তারিত বুঝি

**Step 1 — User Prompt**

ASP.NET Core API User-এর input গ্রহণ করে এবং AI Provider-কে পাঠায়।

**Step 2 — Tokenization**

Tokenizer Text-কে Tokens এবং Token IDs-তে রূপান্তর করে।

**Step 3 — Model Processing**

Model Token IDs থেকে embeddings তৈরি করে এবং Transformer architecture-এর মাধ্যমে input process করে।

এখানে Model-এর learned Parameters বা Weights ব্যবহার হয়।

**Step 4 — Next-token Prediction**

Model পরবর্তী Token-এর জন্য scores বা logits তৈরি করে। এগুলো থেকে probability distribution পাওয়া যায়।

**Step 5 — Sampling**

Temperature এবং Top-P-এর মতো configuration পরবর্তী Token নির্বাচনকে প্রভাবিত করে।

**Step 6 — Autoregressive Generation**

নির্বাচিত Token পরবর্তী prediction-এর context-এ যুক্ত হয়। তারপর আবার prediction হয়।

**Step 7 — Final Response**

Generation শেষ হলে Token IDs-কে Text-এ decode করে User-কে response দেওয়া হয়।

### C#/.NET Developer হিসেবে পুরো বিষয়টি

ধরো, তোমার application-এ একটি service আছে:

```csharp
public sealed class AiChatService(
    IChatClient chatClient)
{
    public async Task<string> AskAsync(
        string prompt,
        CancellationToken cancellationToken)
    {
        var response = await chatClient.GetResponseAsync(
            prompt,
            cancellationToken: cancellationToken);

        return response.Text ?? string.Empty;
    }
}
```

এখানে:

- `IChatClient` AI Provider-এর সঙ্গে communication সহজ করে।
- `GetResponseAsync()` inference request সম্পন্ন করে।
- Tokenization, Transformer processing, prediction এবং generation সাধারণত Provider-এর infrastructure-এ ঘটে।
- তোমার application final response গ্রহণ করে।

তোমাকে নিজে Transformer বা Tokenizer implement করতে হচ্ছে না।

এটাই AI Application Engineering-এর একটি গুরুত্বপূর্ণ ধারণা: **AI Model-এর internal mechanics বোঝা, কিন্তু প্রয়োজন ছাড়া সেগুলো নিজে implement না করা।**

### RAG application context

RAG application-এ generation-এর আগে relevant external context retrieve এবং assemble হতে পারে:

```text
Question
    ↓
Embedding and Search
    ↓
Relevant Documents
    ↓
Context Assembly
    ↓
LLM Generation
    ↓
Answer with Source Citations
```

RAG hallucination পুরোপুরি eliminate করে না। Document freshness, access control, source validation এবং answer validation production system-এ প্রয়োজন।

### একটি গুরুত্বপূর্ণ Engineering Trade-off

ধরো, তোমার Banking AI application-এর response তৈরি করতে 5 সেকেন্ড লাগছে।

সম্ভাব্য কারণ:

- Input Token অনেক বেশি।
- RAG থেকে অপ্রয়োজনীয় documents এসেছে।
- Model processing ধীর।
- Output Token limit অনেক বেশি।
- Provider-এর latency বেশি।

একজন AI Engineer হিসেবে শুধু Model পরিবর্তন করলেই হবে না। পুরো request lifecycle বিশ্লেষণ করতে হবে।

## 1.14 AI Engineering Scenario

একটি banking application customer support query এবং transaction classification দুটো কাজ করবে।

### Requirements

- Unstructured customer questions-এর জন্য grounded answer
- Structured transaction category
- User account data-এ authorization
- Recent policy data-এর জন্য retrieval
- Sensitive action-এর জন্য human approval

### Recommended Architecture

```text
ASP.NET Core API
    ├── Authentication and Authorization
    ├── Retrieval Service
    ├── Chat / Generation Service
    ├── Tool Execution Service
    ├── Validation and Guardrails
    └── Logging and Evaluation
```

এই scenario-তে:

- Business rules-এ deterministic C# code ব্যবহার করা হবে।
- Transaction classification-এ low temperature এবং structured output ব্যবহার করা হবে।
- Policy questions-এ RAG ব্যবহার করা হবে।
- Answer-এর sources validation করা হবে।
- Account data read/write-এর জন্য authorization প্রয়োগ করা হবে।
- High-impact action-এর জন্য approval requirement রাখা হবে।

## 1.15 Hands-on Exercises

### Exercise 1: Design a Chat Abstraction

একটি `IChatService` interface তৈরি করুন যা:

- Prompt এবং cancellation token নেয়।
- Response text এবং usage data return করে।
- Provider-specific details application থেকে hide করে।

### Exercise 2: Build a Token Budget

একটি C# class তৈরি করুন যা:

- Max context tokens
- Reserved output tokens
- System prompt tokens
- Retrieved context tokens
- Conversation history tokens

নির্ধারণ করে available input budget এবং rejected context-এর হিসাব বের করে।

### Exercise 3: Compare Generation Settings

একই prompt-এ low এবং high temperature ব্যবহার করে তিনটি run করুন। প্রতিটি run-এর জন্য:

- Consistency
- Relevance
- Length
- Unsafe or unsupported claims

record করুন এবং task-এর জন্য appropriate range নির্ধারণ করুন।

## 1.16 Knowledge Check

1. AI Engineering-কে ML Engineering থেকে কীভাবে আলাদা করা যায়?
2. Model parameters এবং activation values-এর পার্থক্য কী?
3. একই word সবসময় এক token কেন নয়?
4. Input এবং output token কীভাবে cost ও context capacity-কে প্রভাবিত করে?
5. Next-token prediction কীভাবে response generate করে?
6. Transaction classification-এর জন্য high বা low temperature কোনটি বেশি উপযুক্ত এবং কেন?
7. RAG কেন model-এর knowledge stale হওয়ার সমস্যার সম্পূর্ণ সমাধান করে না?

### Lesson 03 — Final Assessment

8. একটি Banking AI application-এ trained Model ব্যবহার করে RAG retrieved contextসহ User-এর transaction-related প্রশ্ন process করছে। কোন বক্তব্যটি সঠিক?

   A. User-এর Prompt Model-এর Parameters পরিবর্তন করে এবং Model আবার training শুরু করে।

   B. Model existing Parameters ব্যবহার করে input process করে, next token predict করে এবং autoregressive generation-এর মাধ্যমে response তৈরি করে।

   C. RAG সরাসরি Model-এর Parameters পরিবর্তন করে।

   D. Model সম্পূর্ণ response একটি database থেকে retrieve করে, Token prediction প্রয়োজন হয় না।

### Answer Guide

1. AI Engineering application integration, evaluation, deployment এবং operations-সহ full system build করে; ML Engineering primarily model এবং ML infrastructure নিয়ে কাজ করে।
2. Parameters training-এর সময় শেখা weights; activations inference-এর সময় তৈরি হওয়া intermediate values।
3. Tokenization model vocabulary এবং tokenizer rules-এর ওপর নির্ভর করে।
4. দুটিই context limit এবং provider cost-এ হিসাব হয়; output generation-এর জন্য capacity reserve করা প্রয়োজন।
5. Model প্রতি step candidate token-এর probability হিসাব করে এবং sampling অনুযায়ী sequentially next token নির্বাচন করে।
6. Classification-এর জন্য সাধারণত low temperature বেশি appropriate, কারণ consistency এবং predictable output priority।
7. RAG retrieval quality, source freshness, access control এবং answer validation-এর উপর নির্ভরশীল। Retrieval ছাড়াও model unsupported বা incorrect information তৈরি করতে পারে।
8. **B.** Inference-এর সময় RAG context prompt-এ যুক্ত হতে পারে, কিন্তু এটি trained parameters পরিবর্তন করে না। Model existing parameters দিয়ে next-token prediction এবং autoregressive generation চালায়।

## 1.17 Lesson 04 — Part 01: Machine Learning (ML) কী?

সহজ ভাষায়:

**Machine Learning হলো AI-এর এমন একটি পদ্ধতি, যেখানে Computer-কে প্রতিটি পরিস্থিতির জন্য আলাদা আলাদা Rule লিখে না দিয়ে Data থেকে Pattern শিখতে দেওয়া হয়।**

### Traditional Programming বনাম Machine Learning

ধরো, তুমি একটি Banking Application তৈরি করছ। তোমার কাজ হলো Transaction দেখে Fraud শনাক্ত করা।

**Traditional Programming**

Input data:

- Transaction amount
- Location
- Time

Programmed rules:

```text
Amount > €5,000 হলে Flag করো
```

Output:

```text
Fraud / Not Fraud
```

**Machine Learning**

Historical transaction data:

- আগের Fraud এবং Legitimate Transactions

ML training algorithm:

- Data থেকে Pattern শেখে

Trained ML model:

- নতুন Transaction Fraud হওয়ার সম্ভাবনা Predict করে

### একটি বাস্তব উদাহরণ

ধরো, Bank-এর কাছে কয়েক বছরের Transaction History আছে:

| Amount | Location | Time | Actual Result |
| --- | --- | --- | --- |
| €50 | Germany | 10 AM | Legitimate |
| €100 | Germany | 11 AM | Legitimate |
| €8,000 | Unknown country | 3 AM | Fraud |
| €20 | Germany | 2 PM | Legitimate |
| €6,000 | Unknown country | 4 AM | Fraud |

ML Algorithm এই Data থেকে বিভিন্ন Pattern শিখতে পারে।

তারপর নতুন Transaction এলে:

- Amount: €7,500
- Location: Unknown country
- Time: 3 AM

Model Predict করতে পারে:

```text
Fraud probability: 92%
```

এটি একটি illustrative probability, বাস্তব কোনো trained model-এর output নয়।

**গুরুত্বপূর্ণ:** ML Model কোনো নির্দিষ্ট Rule মুখস্থ করে না। Training Data থেকে এমন Mathematical Patterns শেখে, যা দিয়ে নতুন Data সম্পর্কে Prediction করতে পারে।

### C#/.NET Developer হিসেবে পার্থক্য

Traditional C#:

```csharp
public bool IsFraud(Transaction transaction)
{
    return transaction.Amount > 5000;
}
```

এখানে Developer Rule লিখেছে।

ML-based approach:

```csharp
public FraudPrediction Predict(Transaction transaction)
{
    return fraudModel.Predict(transaction);
}
```

এখানে Model আগে থেকেই historical data দিয়ে train করা। Application শুধু নতুন Transaction পাঠিয়ে Prediction নিচ্ছে।

বাস্তবে `fraudModel` কোনো ML.NET model, external ML API বা অন্য inference service হতে পারে।

### Knowledge Check — Question 1

একটি Bank নতুন Fraud Detection System তৈরি করছে।

তাদের কাছে ১০ লাখ Historical Transaction আছে, যার মধ্যে কোনগুলো Fraud এবং কোনগুলো Legitimate তা জানা আছে।

তারা চায় System যেন এই Data থেকে Pattern শিখে নতুন Transaction-এর Fraud হওয়ার সম্ভাবনা Predict করতে পারে।

কোন Approach সবচেয়ে উপযুক্ত?

**A.** প্রতিটি সম্ভাব্য Fraud Scenario-এর জন্য C#-এ আলাদা Rule লিখব।

**B.** Historical Data দিয়ে ML Model Train করব, তারপর নতুন Transaction Predict করব।

**C.** সব Transaction সরাসরি LLM-এ পাঠিয়ে Fraud শনাক্ত করব।

**D.** Database-এ সব Transaction Store করলেই Fraud Detection হয়ে যাবে।

**Answer Guide**

**B.** Historical data-তে Fraud এবং Legitimate-এর label আছে, তাই supervised ML training ব্যবহার করে pattern শেখানো এবং নতুন transaction predict করা এই Scenario-এর সবচেয়ে উপযুক্ত approach।

## 1.18 Lesson 04 — Part 02: Supervised Learning

প্রথমে একটি সহজ ধারণা বুঝি।

**Supervised Learning হলো Machine Learning-এর এমন একটি পদ্ধতি, যেখানে Model-কে Input Data-এর সঙ্গে সঠিক Answer (Label) দিয়েও Train করা হয়।**

অর্থাৎ, Model শুধু Data দেখে না; প্রতিটি Training Example-এর expected answer-ও জানে।

### বাস্তব উদাহরণ: Banking Fraud Detection

ধরো, আমাদের কাছে নিচের Training Dataset আছে:

| Transaction Amount | Location | Time | Label |
| --- | --- | --- | --- |
| €50 | Germany | 10 AM | Legitimate |
| €8,000 | Unknown | 3 AM | Fraud |
| €100 | Germany | 11 AM | Legitimate |
| €6,000 | Unknown | 4 AM | Fraud |

এখানে Model-কে আমরা Input এবং Correct Answer দুটোই দিচ্ছি।

**দুটি গুরুত্বপূর্ণ Term:**

- **Features:** যেসব Input Data ব্যবহার করে Model শেখে। যেমন Amount, Location, Time।
- **Label:** যে Answer বা Result Model-কে শেখানো হচ্ছে। যেমন Fraud অথবা Legitimate।

**Supervised Learning Architecture**

```text
Training Dataset
Features + Labels
        ↓
ML Training Algorithm
Input এবং Correct Answer-এর সম্পর্ক শেখে
        ↓
Trained Model
        ↓
New Transaction → Prediction
Fraud / Legitimate
```

### Supervised Learning-এর দুটি প্রধান Task

#### Classification

কোনো Data কোন Category বা Class-এর অন্তর্ভুক্ত তা Predict করা।

উদাহরণ:

- Fraud / Legitimate
- Spam / Not Spam
- Approved / Rejected
- Customer Will Leave / Will Stay

**Classification:** Category বা Class Predict করে।

#### Regression

কোনো Numerical Value Predict করা।

উদাহরণ:

- আগামী মাসের Sales কত হবে?
- একটি House-এর সম্ভাব্য Price কত?
- আগামী সপ্তাহে কতগুলো Transaction হতে পারে?

**Regression:** Numerical Value Predict করে।

| Task | Prediction Output | উদাহরণ |
| --- | --- | --- |
| Classification | Category বা class | Fraud / Legitimate |
| Regression | Numerical value | House price / Monthly sales |

### C#/.NET Developer হিসেবে বোঝা

ধরো, আমাদের একটি House Price Prediction Model আছে।

Input Features:

```csharp
public sealed class HouseFeatures
{
    public double Area { get; set; }
    public int Bedrooms { get; set; }
    public int Age { get; set; }
}
```

Expected Label:

```csharp
public sealed class HousePriceLabel
{
    public decimal Price { get; set; }
}
```

Training Data-তে House-এর Features এবং Actual Price থাকবে।

Trained Model নতুন House-এর Features পেলে Price Predict করবে।

এখানে Price একটি Numerical Value, তাই এটি Regression Task।

### Knowledge Check — Question 2

একটি Bank-এর AI System নিচের কাজগুলো করতে চায়:

1. Transaction Fraud নাকি Legitimate তা নির্ধারণ করা।
2. আগামী মাসে Customer কত টাকা Spend করবে তা Predict করা।

কোন Classification সঠিক?

**A.** দুটোই Classification

**B.** প্রথমটি Regression, দ্বিতীয়টি Classification

**C.** প্রথমটি Classification, দ্বিতীয়টি Regression

**D.** দুটোই Regression

**Answer Guide**

**C.** Fraud নাকি Legitimate নির্ধারণ করা একটি category prediction, তাই এটি Classification। Customer-এর আগামী মাসের spending একটি numerical value predict করা, তাই এটি Regression।

## 1.19 Lesson 04 — অন্যান্য Learning Approach

### Unsupervised Learning

**Unsupervised Learning**-এ Training Dataset-তে সাধারণত predefined correct answer বা label থাকে না।

Model নিজে Data-তে pattern, similarity বা structure খোঁজে। ব্যবহার করা হয়:

- Customer segmentation
- Transaction pattern clustering
- Anomaly detection
- Dataset grouping

```text
Data
  ↓
Pattern discovery
  ↓
Clusters / Similar groups / Anomalies
```

### Reinforcement Learning

**Reinforcement Learning (RL)**-এ একটি agent environment পর্যবেক্ষণ করে action নেয়।

প্রত্যেক action-এর পরে সে reward বা penalty পায়। Feedback ব্যবহার করে ভবিষ্যতের decision উন্নত করে।

```text
Environment State
        ↓
Agent Action
        ↓
Reward / Penalty
        ↓
Policy Improvement
        ↓
Future Decision
```

#### Robot-এর সিদ্ধান্ত

Robot কোনো predefined correct answer অনুসরণ করছে না। বরং:

1. Environment-এর বর্তমান State পর্যবেক্ষণ করছে।
2. একটি Action নিচ্ছে।
3. Action-এর ফলাফল থেকে Reward বা Penalty পাচ্ছে।
4. Feedback ব্যবহার করে ভবিষ্যতের Decision উন্নত করছে।

এটাই **Reinforcement Learning (RL)**।

### তিনটি Learning Approach

| Approach | শেখার Input | মূল উদ্দেশ্য |
| --- | --- | --- |
| Supervised Learning | Data + correct answer/label | Known answers থেকে prediction বা classification শেখা |
| Unsupervised Learning | Data only | Pattern বা structure নিজে খুঁজে বের করা |
| Reinforcement Learning | Action + reward/penalty | Environment-এ দীর্ঘমেয়াদী reward maximize করা |

## 1.20 Lesson 04 — Part 05: ML Training Lifecycle

এবার একজন AI Engineer হিসেবে বুঝতে হবে, বাস্তবে একটি Machine Learning Model কীভাবে তৈরি করে Production-এ ব্যবহার করা হয়।

একটি ML Model তৈরি করা শুধু Training Algorithm চালানো নয়। এর একটি সম্পূর্ণ Engineering Lifecycle আছে।

### Machine Learning Lifecycle

1. **Data Collection**

Database, API বা অন্য Source থেকে Data সংগ্রহ।

2. **Data Preparation**

Missing values, duplicate এবং incorrect data ঠিক করা।

3. **Feature Engineering**

Model-এর জন্য প্রয়োজনীয় Input Features তৈরি করা।

4. **Train / Validation / Test Split**

Data-কে আলাদা ভাগে ভাগ করা।

5. **Model Training**

Training Data দিয়ে Model শেখানো।

6. **Model Evaluation**

নতুন Data-তে Model কতটা ভালো কাজ করছে যাচাই করা।

7. **Deployment**

Model-কে API বা অন্য Application-এর মাধ্যমে ব্যবহারযোগ্য করা।

8. **Monitoring**

Production Performance, Prediction Quality ও Data Drift পর্যবেক্ষণ করা।

### Train, Validation এবং Test Data

ধরো, তোমার কাছে ১০০,০০০টি Historical Transaction আছে।

একটি উদাহরণমূলক split:

| Dataset | Percentage | কাজ |
| --- | --- | --- |
| Training | 70% | Model শেখানো |
| Validation | 15% | Model এবং hyperparameter নির্বাচন |
| Test | 15% | Final performance যাচাই |

এই অনুপাত বাধ্যতামূলক নয়। Dataset ও সমস্যার ধরন অনুযায়ী পরিবর্তন হতে পারে।

**কেন তিন ভাগ?**

ধরো, Model-কে একই প্রশ্ন ও উত্তর বারবার দেখিয়ে Train করলে সে সেগুলো মুখস্থ করতে পারে।

কিন্তু নতুন Transaction এলে ভালো Prediction নাও দিতে পারে।

এই সমস্যার নাম **Overfitting**।

পরবর্তী অংশে আমরা Overfitting, Underfitting এবং Generalization বিস্তারিত শিখব।

### Knowledge Check — Question 5

ধরো, একটি Fraud Detection Model Training Data-তে 99% Accuracy পাচ্ছে।

কিন্তু নতুন, আগে কখনো না দেখা Test Data-তে মাত্র 65% Accuracy পাচ্ছে।

সবচেয়ে সম্ভাব্য সমস্যা কোনটি?

**A.** Underfitting

**B.** Overfitting

**C.** Reinforcement Learning

**D.** Tokenization

**Answer Guide**

**B.** Training data-তে অত্যন্ত ভালো এবং unseen test data-তে অনেক কম accuracy বড় ধরনের generalization gap নির্দেশ করে। এটি সাধারণত Overfitting-এর লক্ষণ।

### সঠিক উত্তর — B (Feature Engineering)

চমৎকার! তোমার উত্তর সঠিক।

**কেন B সঠিক?**

Raw Transaction Data থেকে আমরা নতুন অর্থবহ Features তৈরি করেছি:

- `TransactionsInLast10Minutes` — Customer-এর Transaction Frequency বোঝায়।
- `IsNewCountry` — Customer-এর পরিচিত Transaction Pattern থেকে ভিন্নতা বোঝায়।

এগুলো Model-কে আরও ভালো Pattern শিখতে সাহায্য করতে পারে।

একজন AI Engineer হিসেবে মনে রাখবে:

**ভালো Model তৈরি করতে শুধু ভালো Algorithm যথেষ্ট নয়; ভালো Data এবং ভালো Features-ও গুরুত্বপূর্ণ।**

## 1.21 Lesson 04 — Part 08: ML.NET দিয়ে Practical C# Implementation

এবার আমাদের শেখা Concepts-গুলো বাস্তব .NET Development-এর সঙ্গে যুক্ত করি।

আমরা একটি ছোট Fraud Classification Model-এর Architecture বুঝব।

### .NET ML Architecture

```text
Historical Transaction Data
Amount, Transaction Count, Fraud Label
        ↓
ML.NET Training Pipeline
Data Preparation + Algorithm + Training
        ↓
Trained Model (.zip)
        ↓
ASP.NET Core Web API
Load Model → Predict → Return Result
```

### Training Data Model

```csharp
public sealed class TransactionData
{
    public float Amount { get; set; }

    public float TransactionsInLast10Minutes { get; set; }

    // True = Fraud, False = Legitimate
    public bool IsFraud { get; set; }
}
```

এখানে:

- `Amount` এবং `TransactionsInLast10Minutes` = Features
- `IsFraud` = Label

### Prediction Model

```csharp
public sealed class FraudPrediction
{
    [ColumnName("PredictedLabel")]
    public bool IsFraud { get; set; }

    public float Probability { get; set; }

    public float Score { get; set; }
}
```

### ML.NET Training Pipeline

এটি একটি illustrative Binary Classification Training Pipeline:

```csharp
var mlContext = new MLContext(seed: 42);

var data = mlContext.Data.LoadFromEnumerable(trainingData);

var pipeline = mlContext.Transforms
    .Concatenate(
        "Features",
        nameof(TransactionData.Amount),
        nameof(TransactionData.TransactionsInLast10Minutes))
    .Append(
        mlContext.BinaryClassification.Trainers
            .SdcaLogisticRegression(
                labelColumnName: nameof(TransactionData.IsFraud),
                featureColumnName: "Features"));

var model = pipeline.Fit(data);

mlContext.Model.Save(
    model,
    data.Schema,
    "fraud-model.zip");
```

এখানে গুরুত্বপূর্ণ কয়েকটি বিষয়:

| Code | কাজ |
| --- | --- |
| `MLContext` | ML.NET-এর মূল Entry Point |
| `LoadFromEnumerable` | C# Data থেকে Training Dataset |
| `Concatenate` | Features একত্র করা |
| `SdcaLogisticRegression` | Classification Algorithm |
| `Fit()` | Model Training |
| `Model.Save()` | Trained Model সংরক্ষণ |

বাস্তব Production Training-এ Training, Validation এবং Test Dataset আলাদা রাখতে হবে। শুধু Training Data দিয়ে `Fit()` করলেই Model Production-ready হয়ে যায় না।

### ASP.NET Core থেকে Prediction

Training শেষ হওয়ার পর Model Load করে নতুন Transaction-এর Prediction করা যায়।

```csharp
var mlContext = new MLContext();

ITransformer model = mlContext.Model.Load(
    "fraud-model.zip",
    out var modelSchema);

var predictionEngine =
    mlContext.Model.CreatePredictionEngine<
        TransactionData,
        FraudPrediction>(model);

var transaction = new TransactionData
{
    Amount = 7500,
    TransactionsInLast10Minutes = 8
};

var result = predictionEngine.Predict(transaction);
```

এখানে `PredictionEngine` সহজ Demonstration-এর জন্য। ASP.NET Core-এর concurrent Production Application-এ এটিকে সরাসরি Singleton হিসেবে ব্যবহার করা উচিত নয়; এটি thread-safe নয়। Production-এ `PredictionEnginePool` বা উপযুক্ত concurrent inference strategy ব্যবহার করা যায়।

### Knowledge Check — Question 8

ধরো, তুমি একটি ML.NET Model তৈরি করেছ।

এই Code:

```csharp
var model = pipeline.Fit(data);
```

এখানে `Fit(data)`-এর মূল কাজ কী?

**A.** Model-কে HTTP API হিসেবে Deploy করা।

**B.** Training Data ব্যবহার করে Model Train করা।

**C.** Database থেকে Transaction Delete করা।

**D.** Model-এর Prediction সরাসরি Customer-কে পাঠানো।

**Answer Guide**

**B.** `Fit(data)` pipeline-এর transformations এবং configured trainer ব্যবহার করে training data থেকে model train করে। এটি deployment বা prediction execution করে না।

## 1.22 Chapter 01 - Lesson 06: Understanding Natural Language Processing (NLP)

আজ আমরা শিখব কীভাবে Computer মানুষের ভাষা বুঝতে, বিশ্লেষণ করতে এবং ব্যবহার করতে পারে।

এই Lesson-টি খুব গুরুত্বপূর্ণ। কারণ পরবর্তী সময়ে LLM, Embeddings, Vector Database, Semantic Search এবং RAG শেখার জন্য NLP-এর ভিত্তি জানা প্রয়োজন।

### 1. NLP কী?

**NLP (Natural Language Processing)** হলো Artificial Intelligence-এর একটি শাখা, যার মাধ্যমে Computer মানুষের ভাষা (Text বা Speech) process, analyze এবং understand করার চেষ্টা করে।

সহজ উদাহরণ:

তুমি একটি Banking Application-এ লিখলে:

> গত মাসে আমার মোট কত টাকা খরচ হয়েছে?

Computer-কে বুঝতে হবে:

- User কী জানতে চাচ্ছে?
- কোন সময়ের Transaction দরকার?
- কোন তথ্য Database থেকে আনতে হবে?
- কীভাবে উত্তর তৈরি করতে হবে?

এই ভাষা বোঝা ও বিশ্লেষণের কাজের একটি বড় অংশ NLP-এর অন্তর্ভুক্ত।

### 2. NLP কোথায় ব্যবহার হয়?

![Customer support chatbot](https://images.openai.com/static-rsc-4/IXAsNU94B9p4iYFl8CrKJNviLzBGDR62rUwtvf2ZHsszkYRidqLOT4yv2Rxa5-Iz1a6kMBgn7FgO90VEDfaCa0plmgWE3l_k9g18bTQYXj4ppjNaSxgR6LxNROFzMYrnMRIQemF0vi9Ojt6m-KI-l-0ir1yFMkp4HdUaQvkbQ8A?purpose=inline)

**Chatbots**

Customer-এর প্রশ্ন বুঝে উত্তর দেওয়া।

![Sentiment analysis](https://images.openai.com/static-rsc-4/OsMv0DBJsqZCY3Ppw5cxnoln7KPQQPTQeR5iWzdFjR2LZVKHzNQBOgvrQT4rWgV5Dm9Ba3D_-3FbwRmfbQrVjetkGuE2WhdudGEV6_HZ43OCuksvYigXB0TgyKODDWNRly6ktVL9ayjRAuiFSEk1g9aLOASHxPU7XeGKg25OAks?purpose=inline)

**Sentiment Analysis**

Customer feedback Positive, Negative নাকি Neutral তা বোঝা।

![Machine translation](https://images.openai.com/static-rsc-4/AxY63lm79actNaGhdnKTg3yguRHwPjiQlh-ovC65UAG3dyNpckOWqkMrcSyzAC7X2ecZQl16a4BLQ72bHPajCekBrG6AnsesZpTPquokvhxg5CLF11T-FlRpvhANIkcVHX1u5jvE7RgykNjET58i42DS9A-WHN0bDNGXrksdbxM?purpose=inline)

**Machine Translation**

বাংলা থেকে ইংরেজি বা ইংরেজি থেকে জার্মান অনুবাদ।

![Spam detection](https://images.openai.com/static-rsc-4/WWSobtAdKYhbZMwaBIqQzg0jcdBD0ctvW7hGQ1BPc4RCp26kANJUC8xAK4D7lodL_-oerSndvmnCgAsf2BDmlcTtfSQZ-WsKxtMRcPrwZwMbJuyM_wGzwPQ7ezb399wx3U1wHlNw7aNTKehWifqyuDK_rDCBJUbFZkKvxKvQbaA?purpose=inline)

**Spam Detection**

Email Spam নাকি legitimate তা শনাক্ত করা।

### 3. Traditional NLP vs Modern NLP

NLP-এর পদ্ধতি সময়ের সঙ্গে পরিবর্তিত হয়েছে।

| Traditional NLP | Modern NLP |
| --- | --- |
| Rule-based processing | Neural Networks |
| Keyword matching | Context understanding |
| Bag of Words | Embeddings |
| TF-IDF | Transformer Models |
| Manual feature engineering | Learned representations |

উদাহরণ:

ধরো, দুটি বাক্য:

1. "I am happy."
2. "I am feeling great."

Keyword matching করলে বাক্য দুটির শব্দ আলাদা। কিন্তু অর্থ প্রায় একই।

Modern NLP-এর Embeddings ব্যবহার করে এই semantic similarity বোঝা সম্ভব।

**মনে রাখবে:** Traditional NLP এখনও অনেক ক্ষেত্রে কার্যকর। সব সমস্যার জন্য LLM বা Transformer প্রয়োজন হয় না।

### 4. Text Preprocessing কী?

Computer-কে Text বিশ্লেষণ করতে দেওয়ার আগে অনেক সময় Text পরিষ্কার ও প্রস্তুত করতে হয়। এই প্রক্রিয়াকে **Text Preprocessing** বলে।

ধরো, User লিখেছে:

```text
"   HELLO!!! I am using ChatGPT.   "
```

Preprocessing-এর পর হতে পারে:

```text
"hello i am using chatgpt"
```

সাধারণত Preprocessing-এর কাজগুলো হলো:

| Technique | কাজ |
| --- | --- |
| Lowercasing | সব অক্ষর ছোট হাতের করা |
| Removing Extra Spaces | অতিরিক্ত Space সরানো |
| Punctuation Removal | অপ্রয়োজনীয় punctuation সরানো |
| Stopword Removal | নির্দিষ্ট অপ্রয়োজনীয় শব্দ বাদ দেওয়া |
| Tokenization | Text-কে ছোট ছোট Token-এ ভাগ করা |

তবে প্রতিটি NLP task-এ সব preprocessing দরকার হয় না।

**একটি গুরুত্বপূর্ণ সতর্কতা:** LLM বা Transformer-based model-এর ক্ষেত্রে অতিরিক্ত preprocessing ক্ষতিকর হতে পারে। যেমন punctuation বা word order সরিয়ে ফেললে বাক্যের অর্থ বদলে যেতে পারে। তাই কাজ অনুযায়ী preprocessing করতে হবে।

### 5. C# দিয়ে একটি Simple Example

ধরো, আমাদের একটি Customer Feedback Analysis System আছে।

```csharp
using System.Text.RegularExpressions;

public static class TextPreprocessor
{
    public static string Normalize(string text)
    {
        text = text.ToLowerInvariant();

        text = Regex.Replace(text, @"[^\w\s]", "");

        text = Regex.Replace(text, @"\s+", " ");

        return text.Trim();
    }
}
```

ব্যবহার:

```csharp
var input = "   HELLO!!! I am using ChatGPT.   ";

var result = TextPreprocessor.Normalize(input);

Console.WriteLine(result);
```

Output:

```text
hello i am using chatgpt
```

এটি শুধু একটি শিক্ষামূলক উদাহরণ। Production NLP system-এ ভাষা অনুযায়ী উপযুক্ত tokenizer ও preprocessing library ব্যবহার করা ভালো।

### 6. Real-world Engineering Example

ধরো, তুমি একটি ASP.NET Core API তৈরি করছো, যেখানে Customer Feedback-এর Sentiment Analysis করা হবে।

**Customer Feedback**

```text
"I LOVE this banking app!!!"
```

**Text Preprocessing**

Normalize text

**NLP Model**

Analyze sentiment

**Prediction**

```text
Positive
```

এখানে C# Application API request গ্রহণ করছে, আর NLP Model sentiment prediction করছে।

### Knowledge Check — Question 1

ধরো, একটি NLP System-এর কাছে নিচের দুটি বাক্য আছে:

- "I love this product."
- "I LOVE this product!!!"

তুমি চাও, শুধু uppercase/lowercase এবং punctuation-এর পার্থক্য যেন Text Analysis-এ অপ্রয়োজনীয় সমস্যা তৈরি না করে।

কোন preprocessing technique সবচেয়ে উপযুক্ত?

**A.** Lowercasing এবং punctuation normalization

**B.** সব শব্দ মুছে ফেলা

**C.** বাক্যকে Reverse করা

**D.** প্রতিটি শব্দের অর্থ পরিবর্তন করা

তোমার উত্তর কী?

**Answer Guide**

**A.** `Lowercasing` এবং punctuation removal/normalization uppercase ও punctuation-এর পার্থক্য কমিয়ে দুটি বাক্যকে একই ধরনের text representation দেয়। বাক্যটি reverse করা বা শব্দ মুছে দেওয়া information loss তৈরি করবে।

সঠিক উত্তর!
🎉

তোমার উত্তর: **A. Lowercasing এবং punctuation normalization।**

একদম ঠিক!

দুটি বাক্য:

```text
I love this product.
I LOVE this product!!!
```

Normalization-এর পর:

```text
i love this product
i love this product
```

এখন NLP System সহজে একই ধরনের Text হিসেবে process করতে পারবে।

**Engineering Insight:** সবসময় punctuation remove করা উচিত নয়। যেমন:

- `I'm happy` বনাম `I'm not happy`
- `Let's eat, Grandma!` বনাম `Let's eat Grandma!`

Punctuation এবং শব্দের অবস্থান অর্থ পরিবর্তন করতে পারে।

### Lesson 06 - Topic 6: Tokenization

এটি NLP-এর অন্যতম গুরুত্বপূর্ণ Concept।

**Tokenization কী?**

Tokenization হলো Text-কে ছোট ছোট অংশে ভাগ করার প্রক্রিয়া। এই অংশগুলোকে Token বলে।

উদাহরণ:

Input:

```text
I love artificial intelligence
```

Word-based Tokenization:

```text
["I", "love", "artificial", "intelligence"]
```

এখানে ৪টি Word Token পাওয়া গেল।

কিন্তু সব Tokenization Word-based হয় না।

#### Tokenization-এর বিভিন্ন পদ্ধতি

**1. Word-based Tokenization**

প্রতিটি Word-কে আলাদা Token হিসেবে বিবেচনা করে।

```text
"Hello world"
→ ["Hello", "world"]
```

**2. Character-based Tokenization**

প্রতিটি Character আলাদা Token।

```text
"Hello"
→ ["H", "e", "l", "l", "o"]
```

**3. Subword Tokenization**

একটি Word-কে একাধিক ছোট অংশে ভাগ করতে পারে।

```text
"unbelievable"
→ ["un", "believ", "able"]
```

উপরের Subword বিভাজনটি শুধু ধারণা বোঝানোর উদাহরণ। বাস্তব Tokenizer ভিন্নভাবে ভাগ করতে পারে।

#### LLM-এর ক্ষেত্রে Tokenization কেন গুরুত্বপূর্ণ?

GPT-এর মতো LLM সাধারণত সরাসরি Text নিয়ে Neural Network-এর ভিতরে কাজ করে না।

প্রথমে:

**Input Text**

```text
Hello, how are you?
```

**Tokenizer**

```text
["Hello", ",", " how", " are", " you", "?"]
```

**Token IDs**

```text
["Hello" → 15496, ...]
```

**Model Processing**

```text
Token IDs → Embeddings → Transformer
```

মনে রাখবে:

- Word এবং Token এক জিনিস নয়।
- একটি Word একাধিক Token হতে পারে।
- Tokenizer অনুযায়ী Token-এর সংখ্যা পরিবর্তিত হয়।
- API Cost এবং Context Window সাধারণত Token-এর সঙ্গে সম্পর্কিত।

#### C#/.NET Example

আমরা একটি abstraction কল্পনা করতে পারি:

```csharp
public interface ITokenizer
{
    IReadOnlyList<int> Encode(string text);
}
```

এখানে `Encode()` Text-কে Token ID-তে রূপান্তর করবে।

এটি একটি conceptual interface; বাস্তব Tokenizer implementation ব্যবহার করতে হবে সংশ্লিষ্ট Model-এর tokenizer specification অনুযায়ী।

### Knowledge Check - Question 2

ধরো, একটি Word হলো:

```text
unbelievable
```

Subword Tokenization-এর ক্ষেত্রে কোন বক্তব্যটি সঠিক?

**A.** সবসময় পুরো Word-টি একটি Token হবে।

**B.** Word-টি একাধিক ছোট Token-এ ভাগ হতে পারে।

**C.** Word-টি সবসময় ১১টি Character Token হবে।

**D.** Tokenization-এর সঙ্গে LLM-এর কোনো সম্পর্ক নেই।

তোমার উত্তর কী?

সঠিক উত্তর!
🎉

তোমার উত্তর: **B. Word-টি একাধিক ছোট Token-এ ভাগ হতে পারে।**

একদম ঠিক!

উদাহরণ হিসেবে:

```text
unbelievable
       ↓
["un", "believ", "able"]
```

আবার অন্য Tokenizer-এ একই Word এক বা দুইটি Token-ও হতে পারে।

**গুরুত্বপূর্ণ Engineering Insight:**

একই Text-এর Token Count বিভিন্ন Model বা Tokenizer-এ আলাদা হতে পারে। তাই LLM API-এর Cost এবং Context Window হিসাব করার সময় সংশ্লিষ্ট Model-এর Tokenizer ব্যবহার করা উচিত।

### Lesson 06 - Topic 7: Stemming vs Lemmatization

এবার NLP-এর দুটি গুরুত্বপূর্ণ Text Normalization Technique শিখব।

দুটির উদ্দেশ্য কাছাকাছি: একটি Word-এর বিভিন্ন Form-কে একটি Common Form-এ নিয়ে আসা।

#### 1. Stemming কী?

Stemming হলো Word-এর শেষে বা শুরুতে থাকা কিছু অংশ সরিয়ে একটি Root-like Form তৈরি করা।

| Original Word | Stem |
| --- | --- |
| playing | play |
| played | play |
| studies | studi |
| running | run |

এখানে `studi` একটি grammatical root নয়। Stemming সবসময় Dictionary-এর সঠিক Word তৈরি করে না।

#### 2. Lemmatization কী?

Lemmatization হলো Word-এর grammatical context ও linguistic rules ব্যবহার করে তার সঠিক Base Form বা Lemma বের করা।

| Original Word | Lemma |
| --- | --- |
| playing | play |
| played | play |
| studies | study |
| better | good |
| was | be |

বিশেষ করে `better → good` এবং `was → be` বুঝতে হবে। শুধু suffix বাদ দিয়ে এই পরিবর্তন করা যায় না।

#### Stemming vs Lemmatization

| বিষয় | Stemming | Lemmatization |
| --- | --- | --- |
| পদ্ধতি | Rule-based cutting | Linguistic analysis |
| Output | সবসময় সঠিক Word নয় | সাধারণত Dictionary form |
| Complexity | তুলনামূলক কম | তুলনামূলক বেশি |
| Context | সাধারণত বিবেচনা করে না | প্রয়োজন অনুযায়ী বিবেচনা করে |

#### C#/.NET Example

ধরো, আমাদের Customer Search System আছে।

Customer লিখেছে:

```text
I am running a business
```

Stemming বা Lemmatization ব্যবহার করে `running`-কে `run`-এর সঙ্গে সম্পর্কিত করা সম্ভব।

তবে একটি গুরুত্বপূর্ণ বিষয়: আধুনিক Transformer-based LLM সাধারণত নিজস্ব Tokenizer ও learned representations ব্যবহার করে। সেখানে Traditional Stemming/Lemmatization সবসময় প্রয়োজন হয় না।

#### Real-world Use Case

ধরো, Banking Application-এ Search System তৈরি করছো।

Customer Search করছে:

```text
"transactions"
```

কিন্তু Database-এ আছে:

```text
"transaction"
```

Text Normalization Search-এর সময় এই দুই Form-এর মধ্যে সম্পর্ক তৈরি করতে সাহায্য করতে পারে।

### Knowledge Check - Question 3

ধরো, একটি NLP System-এ নিচের Word-টি দেওয়া হলো:

```text
studies
```

তুমি চাও সঠিক Dictionary Base Form পাওয়া যাক।

কোন Technique সবচেয়ে উপযুক্ত?

**A.** Stemming

**B.** Lemmatization

**C.** Tokenization

**D.** Lowercasing

তোমার উত্তর কী?

সঠিক উত্তর!
🎉

তোমার উত্তর: **B. Lemmatization।**

কারণ `studies`-এর সঠিক Dictionary Base Form হলো `study`।

Stemming করলে `studi`-এর মতো অসম্পূর্ণ Root পাওয়া যেতে পারে। কিন্তু Lemmatization linguistic rules ব্যবহার করে সঠিক Base Form বের করে।

### তিনটি Concept একবারে মনে রাখো

| Technique | কাজ | Example |
| --- | --- | --- |
| Tokenization | Text ভাগ করা | `playing` → `["playing"]` |
| Stemming | Root-like form তৈরি | `studies` → `studi` |
| Lemmatization | Dictionary Base Form | `studies` → `study` |

### Lesson 06 - Topic 8: Bag of Words (BoW)

এবার আমরা Traditional NLP-এর একটি গুরুত্বপূর্ণ Technique শিখব।

**Bag of Words কী?**

Bag of Words হলো এমন একটি Text Representation Technique, যেখানে একটি Document-এ কোন Word কতবার এসেছে, সেটি গণনা করা হয়।

এখানে Word-এর Position বা Grammar সাধারণত বিবেচনা করা হয় না।

#### Example

ধরো, আমাদের দুটি Sentence আছে:

Sentence 1:

```text
I love AI
```

Sentence 2:

```text
I love programming
```

প্রথমে Vocabulary তৈরি করি:

```text
["I", "love", "AI", "programming"]
```

তারপর প্রতিটি Sentence-এর Word Count বের করি।

**Vocabulary**

```text
I
love
AI
programming
```

**Sentence 1: I love AI**

```text
I · love · AI · programming

[1, 1, 1, 0]
```

**Sentence 2: I love programming**

```text
I · love · AI · programming

[1, 1, 0, 1]
```

এখন Computer Text-কে Numerical Vector হিসেবে Represent করতে পারছে।

#### BoW-এর সীমাবদ্ধতা

ধরো:

- "I love AI"
- "AI love I"

Bag of Words দুটিকে একই Vector হিসেবে Represent করতে পারে।

কারণ এটি Word-এর Order বোঝে না।

আরও কিছু সীমাবদ্ধতা:

1. Semantic Meaning বোঝে না।
2. Synonym বুঝতে পারে না।
3. বড় Vocabulary হলে Vector অনেক বড় ও Sparse হতে পারে।

#### C# দিয়ে Simple BoW Example

```csharp
var sentences = new[]
{
    "I love AI",
    "I love programming"
};

var vocabulary = sentences
    .SelectMany(s => s.ToLowerInvariant().Split(' '))
    .Distinct()
    .ToList();

foreach (var sentence in sentences)
{
    var words = sentence.ToLowerInvariant().Split(' ');

    var vector = vocabulary
        .Select(word => words.Count(w => w == word))
        .ToArray();

    Console.WriteLine(string.Join(", ", vector));
}
```

এটি একটি সরল শিক্ষামূলক implementation; production tokenizer-এর বিকল্প নয়।

### Knowledge Check - Question 4

Bag of Words-এর সবচেয়ে বড় সীমাবদ্ধতা কোনটি?

**A.** এটি Text-কে Numerical Vector-এ রূপান্তর করতে পারে না।

**B.** এটি Word-এর Position বা Order সাধারণত সংরক্ষণ করে না।

**C.** এটি Word Count করতে পারে না।

**D.** এটি শুধু ছবি বিশ্লেষণ করতে পারে।

তোমার উত্তর কী?

সঠিক উত্তর!
🎉

তোমার উত্তর: **B. ২টি Document-এ থাকা Word।**

একদম ঠিক!

IDF-এর Formula:

\[
IDF(t)=\ln\left(\frac{N}{DF(t)}\right)
\]

ধরি মোট Document ১০০টি।

**Word A:** ২টি Document-এ আছে।

\[
IDF(A)=\ln(100/2)=\ln(50)
\]

**Word B:** ৯০টি Document-এ আছে।

\[
IDF(B)=\ln(100/90)=\ln(1.11)
\]

তাই Word A-এর IDF অনেক বেশি।

**মনে রাখবে:** কোনো Word যত কম Document-এ থাকে, সাধারণত তার IDF তত বেশি হয়।

### Lesson 06 - Topic 10: Word Embeddings

এটি আজকের Lesson-এর সবচেয়ে গুরুত্বপূর্ণ Topic-গুলোর একটি।

এখান থেকেই আমরা Modern NLP, Semantic Search, Vector Database এবং RAG-এর দিকে এগোব।

#### Word Embeddings কী?

Word Embeddings হলো এমন একটি technique, যার মাধ্যমে Word বা Text-কে Numerical Vector-এ রূপান্তর করা হয়, যাতে তাদের অর্থগত সম্পর্ক (Semantic Relationship) Numerical Space-এ প্রকাশ পেতে পারে।

সহজভাবে:

Computer-এর কাছে নিচের Word-গুলো:

- King
- Queen
- Apple
- Car

শুধু Text হিসেবে থাকে। কিন্তু Embeddings-এর মাধ্যমে প্রতিটি Word-এর জন্য একটি Numerical Representation তৈরি করা যায়।

শিক্ষামূলক উদাহরণ:

**Word → Vector**

**King**

```text
[0.82, 0.41, 0.73, ...]
```

**Queen**

```text
[0.79, 0.45, 0.71, ...]
```

**Apple**

```text
[0.12, 0.91, 0.24, ...]
```

উপরের সংখ্যাগুলো কাল্পনিক, শুধু ধারণা বোঝানোর জন্য।

King এবং Queen-এর Vector কাছাকাছি হতে পারে, কারণ তাদের Semantic Relationship আছে।

Apple-এর Vector আলাদা হতে পারে।

#### BoW vs TF-IDF vs Embeddings

| বিষয় | BoW | TF-IDF | Embeddings |
| --- | --- | --- | --- |
| Numerical Vector | হ্যাঁ | হ্যাঁ | হ্যাঁ |
| Word Frequency | হ্যাঁ | হ্যাঁ | সাধারণত সরাসরি নয় |
| Semantic Relationship | না | না | হ্যাঁ |
| Context বোঝা | না | না | Model অনুযায়ী সম্ভব |

#### একটি গুরুত্বপূর্ণ পার্থক্য

**Traditional Word Embeddings:**

Word2Vec, GloVe-এর মতো Model সাধারণত একটি Word-এর জন্য একটি নির্দিষ্ট Vector তৈরি করে।

**Contextual Embeddings:**

Transformer-based Model একই Word-এর আশপাশের Context অনুযায়ী ভিন্ন Vector তৈরি করতে পারে।

উদাহরণ:

- "I deposited money at the bank."
- "I sat beside the river bank."

এখানে `bank` শব্দটি দুই জায়গায় ভিন্ন অর্থে ব্যবহৃত হয়েছে।

Contextual Embeddings এই পার্থক্য ধরতে পারে।

#### Semantic Similarity

দুটি Vector কতটা কাছাকাছি বা তাদের অর্থ কতটা সম্পর্কিত, তা পরিমাপ করার একটি জনপ্রিয় পদ্ধতি হলো Cosine Similarity।

\[
Similarity(A,B)=
\frac{A\cdot B}{||A||\,||B||}
\]

সাধারণত এর ফল -1 থেকে +1-এর মধ্যে থাকে।

- +1 → একই দিকে
- 0 → Orthogonal
- -1 → বিপরীত দিকে

বাস্তব Embedding Search-এ কোন Score Interpretation প্রযোজ্য, তা Model এবং Vector Database-এর configuration-এর ওপর নির্ভর করে।

### Knowledge Check - Question 6

ধরো, একটি Customer লিখল:

`"I want to purchase a vehicle."`

কিন্তু Database-এ Document-এ লেখা আছে:

`"How to buy a car."`

Keyword Matching-এর তুলনায় Embeddings কেন এখানে বেশি কার্যকর হতে পারে?

**A.** কারণ Embeddings সব Word-কে Alphabetically Sort করে।

**B.** কারণ Embeddings Semantic Meaning ও সম্পর্কিত শব্দের ধারণা ধরতে পারে।

**C.** কারণ Embeddings সব Text মুছে দেয়।

**D.** কারণ Embeddings শুধু Word Count করে।

তোমার উত্তর কী?

সঠিক উত্তর!
🎉

তোমার উত্তর: **B. কারণ Embeddings Semantic Meaning ও সম্পর্কিত শব্দের ধারণা ধরতে পারে।**

একদম ঠিক!

এখানে:

- `purchase` ≈ `buy`
- `vehicle` ≈ `car`

Keyword Matching করলে দুটি বাক্যের মধ্যে exact match কম পাওয়া যাবে।

কিন্তু Embeddings ব্যবহার করলে অর্থের মিল খুঁজে পাওয়া সম্ভব।

### 1. Semantic Search কীভাবে কাজ করে?

ধরো, একটি Enterprise Banking Document Search System তৈরি করছো।

Customer Search করল:

```text
How can I block my debit card?
```

কিন্তু Document-এ লেখা আছে:

```text
Procedure for disabling a lost payment card.
```

দুটি বাক্যের শব্দ আলাদা, কিন্তু অর্থ কাছাকাছি।

**Customer Query**

```text
How can I block my debit card?
```

**Embedding Model**

**Query Vector**

```text
[0.21, 0.83, 0.45, ...]
```

**Vector Similarity Search**

**Matched Document**

```text
Procedure for disabling a lost payment card.
```

এটাই Semantic Search-এর মূল ধারণা।

### 2. C#/.NET Architecture

আমাদের ভবিষ্যৎ AI Application-এ এই Flow ব্যবহার হতে পারে:

```text
ASP.NET Core API
       |
       v
Search Service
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
Similar Documents
```

এখানে PostgreSQL + pgvector অথবা অন্য Vector Database ব্যবহার করা যেতে পারে।

একটি গুরুত্বপূর্ণ বিষয়: Embedding Model শুধু Vector তৈরি করে। Similarity Search করার জন্য Vector Database বা উপযুক্ত Search Engine প্রয়োজন।

### Lesson 06 - Topic 11: C#/.NET দিয়ে NLP

এবার দেখি .NET Application-এ NLP কীভাবে ব্যবহার করা যায়।

তিনটি গুরুত্বপূর্ণ Approach:

| Approach | ব্যবহার |
| --- | --- |
| Custom C# Processing | Basic normalization, filtering |
| ML.NET | Traditional ML/NLP workflows |
| External AI/Embedding API | Modern embeddings, language understanding |

উদাহরণ হিসেবে ASP.NET Core-এ একটি abstraction:

```csharp
public interface IEmbeddingService
{
    Task<float[]> GenerateAsync(
        string text,
        CancellationToken cancellationToken);
}
```

Implementation-এর দায়িত্ব হবে Embedding Provider থেকে Vector সংগ্রহ করা।

তারপর:

```csharp
var vector = await embeddingService.GenerateAsync(
    "How can I block my debit card?",
    cancellationToken);
```

এখানে `vector` হলো Text-এর Numerical Representation।

এটি পরে Vector Database-এ Search-এর কাজে ব্যবহার করা যাবে।

**Engineering Judgment:**

- শুধু Text cleanup প্রয়োজন → C# যথেষ্ট।
- Traditional Classification প্রয়োজন → ML.NET বিবেচনা করো।
- Semantic Search প্রয়োজন → Embedding Model + Vector Search।
- RAG প্রয়োজন → Embeddings + Retrieval + LLM।

সবকিছুর জন্য LLM ব্যবহার করা প্রয়োজন নেই।

### Lesson 06 - Final Assessment

এখন একটি গুরুত্বপূর্ণ Architecture Question।

ধরো, তুমি একটি Enterprise Knowledge Base তৈরি করছো।

Customer প্রশ্ন করবে নিজের ভাষায়। System-কে অর্থের ভিত্তিতে সবচেয়ে Relevant Document খুঁজে বের করতে হবে।

কোন Architecture সবচেয়ে উপযুক্ত?

**A.** শুধু SQL `LIKE '%keyword%'` Search।

**B.** Embedding Model + Vector Database + Similarity Search।

**C.** শুধু Text Preprocessing।

**D.** শুধু Bag of Words।

তোমার উত্তর কী?

## 1.23 Chapter 01 - Lesson 07: Understanding Generative AI (GenAI)

**Chapter 01 — Final Lesson**

আজ আমরা Generative AI-এর মূল ধারণা, Architecture এবং বাস্তব Application Engineering শিখব।

এই Lesson-টি বিশেষ গুরুত্বপূর্ণ, কারণ পরবর্তী Chapter থেকে আমরা LLM ও GenAI Engineering আরও গভীরভাবে শিখব।

### 1. Generative AI কী?

**Generative AI (GenAI)** হলো Artificial Intelligence-এর এমন একটি ক্ষেত্র, যেখানে Model শেখা Patterns ব্যবহার করে নতুন Content তৈরি করতে পারে।

এই Content হতে পারে:

- Text
- Image
- Audio
- Video
- Computer Code
- 3D Objects

উদাহরণ:

তুমি ChatGPT-কে বললে:

`Write a C# method to calculate compound interest.`

ChatGPT নতুন C# Code তৈরি করে দিল।

এটি Generative AI-এর একটি উদাহরণ।

**উদাহরণের ধরন:**

- Text এবং code generation
- Image generation
- Writing assistance
- Music and audio generation

### 2. Traditional AI vs Generative AI

এখানে একটি গুরুত্বপূর্ণ পার্থক্য বুঝতে হবে।

**Traditional / Discriminative AI** সাধারণত Input বিশ্লেষণ করে কোনো Category বা Prediction দেয়।

**Generative AI** শেখা Patterns ব্যবহার করে নতুন Content তৈরি করে।

ধরো, একটি Banking Application:

| Problem | AI Approach | Output |
| --- | --- | --- |
| Transaction Fraud Detection | Discriminative ML | Fraud / Legitimate |
| Customer Sentiment | Discriminative ML | Positive / Negative |
| Customer Email Generation | Generative AI | নতুন Email |
| Banking Policy Summary | Generative AI | Text Summary |
| SQL Query Generation | Generative AI | SQL Code |

#### Visual Comparison

**Discriminative AI**

```text
Transaction Data
       ↓
ML Model
       ↓
Fraud / Legitimate
```

**Generative AI**

```text
User Prompt
       ↓
Generative Model
       ↓
New Content
```

**মনে রাখবে:** এটি একটি সাধারণ পার্থক্য। আধুনিক Model একই সঙ্গে classification ও generation-এর কাজ করতে পারে।

### 3. Generative AI কীভাবে Content তৈরি করে?

এটি বোঝার জন্য আগের Lesson 03-এর বিষয়গুলো মনে করো।

আমরা শিখেছিলাম:

- Tokenization
- Model Parameters
- Next-token Prediction
- Temperature
- Top-P
- Autoregressive Generation

Text Generation-এর ক্ষেত্রে একটি LLM সাধারণত এভাবে কাজ করে:

ধরো, Prompt:

`The capital of Germany is`

Model পরবর্তী Token-এর সম্ভাবনা হিসাব করে।

সম্ভাব্য পরবর্তী Token:

| Token | Probability |
| --- | --- |
| Berlin | 95% |
| Munich | 2% |
| Hamburg | 1% |
| Others | 2% |

Model Sampling Strategy ব্যবহার করে একটি Token নির্বাচন করে।

তারপর সেটিকে Context-এ যুক্ত করে পরবর্তী Token তৈরি করে।

এভাবে ধাপে ধাপে সম্পূর্ণ উত্তর তৈরি হয়।

**গুরুত্বপূর্ণ:** উপরের Probability শুধু ধারণা বোঝানোর জন্য। বাস্তব Model-এর probability distribution এবং token selection আরও জটিল।

### 4. Generative AI-এর বিভিন্ন ধরন

GenAI শুধু ChatGPT বা Text Generation নয়।

#### Text Generation

ChatGPT, Claude, Gemini-এর মতো LLM দিয়ে Text, Code ও Summary তৈরি।

#### Image Generation

Prompt থেকে নতুন Image তৈরি। যেমন Diffusion Models।

#### Audio Generation

Text-to-Speech, Music ও Sound Generation।

#### Video Generation

Text বা Image থেকে Video তৈরি।

### 5. Foundation Models এবং Generative AI

আগের Lesson-এ আমরা Foundation Model সম্পর্কে শিখেছি।

Foundation Model হলো বড় ও বিস্তৃত Dataset-এ Pretrain করা Model, যা বিভিন্ন ধরনের downstream task-এ ব্যবহার করা যায়।

উদাহরণ:

- LLM → Text Generation ও Understanding
- Image Foundation Model → Image Understanding বা Generation
- Audio Foundation Model → Speech Understanding বা Generation
- Multimodal Foundation Model → একাধিক ধরনের Input/Output নিয়ে কাজ

এখানে মনে রাখবে:

**সব Foundation Model Generative Model নয়, এবং সব Generative Model Foundation Model নয়।**

### Knowledge Check — Question 1

ধরো, একটি Banking Application তৈরি করা হচ্ছে।

Application-এর দুটি Feature:

1. Transaction Fraud কিনা শনাক্ত করা।
2. Customer-এর জন্য Personalized Financial Summary তৈরি করা।

কোন Approach সবচেয়ে যুক্তিযুক্ত?

**A.** দুটি Feature-এই শুধু Generative AI ব্যবহার করা।

**B.** Fraud Detection-এর জন্য Discriminative ML এবং Summary Generation-এর জন্য Generative AI ব্যবহার করা।

**C.** দুটি Feature-এই শুধু SQL Query ব্যবহার করা।

**D.** Fraud Detection-এর জন্য Image Generation Model ব্যবহার করা।

তোমার উত্তর কী?

#### Answer Guide

**B.** Transaction fraud detection একটি classification/prediction problem, তাই Discriminative ML সাধারণত উপযুক্ত। Personalized financial summary তৈরি করা এক ধরনের text generation, তাই Generative AI ব্যবহার করা যুক্তিযুক্ত। তবে বাস্তব application-এ correctness, privacy এবং authorization সম্পর্কিত safeguards অবশ্যই প্রয়োজন।

## Chapter Summary

AI Engineering model-generated behavior-কে reliable application behavior-তে রূপান্তর করে। একজন AI Engineer model parameter, training ও inference বোঝেন, token এবং context limits manage করেন, generation settings বুঝেন এবং application-level validation, security ও observability যুক্ত করেন।

পরবর্তী chapter-এ AI-এর ইতিহাস, types, capabilities ও limitations আরও বিস্তারিতভাবে আলোচনা করা হবে।
