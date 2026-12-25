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

## Chapter Summary

AI Engineering model-generated behavior-কে reliable application behavior-তে রূপান্তর করে। একজন AI Engineer model parameter, training ও inference বোঝেন, token এবং context limits manage করেন, generation settings বুঝেন এবং application-level validation, security ও observability যুক্ত করেন।

পরবর্তী chapter-এ AI-এর ইতিহাস, types, capabilities ও limitations আরও বিস্তারিতভাবে আলোচনা করা হবে।
