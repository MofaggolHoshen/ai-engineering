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

## 1.13 LLM Request-এর Lifecycle

একটি typical LLM request-এর lifecycle:

```text
User Prompt
    ↓
System Prompt and Application Context
    ↓
Tokenization
    ↓
Token IDs
    ↓
Model Processing
    ↓
Next-Token Probability Distribution
    ↓
Sampling
    ↓
Repeated Token Generation
    ↓
Output Token Decoding
    ↓
Validated Application Response
```

RAG application-এ lifecycle-এর আগে retrieval data যুক্ত হতে পারে:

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

### Answer Guide

1. AI Engineering application integration, evaluation, deployment এবং operations-সহ full system build করে; ML Engineering primarily model এবং ML infrastructure নিয়ে কাজ করে।
2. Parameters training-এর সময় শেখা weights; activations inference-এর সময় তৈরি হওয়া intermediate values।
3. Tokenization model vocabulary এবং tokenizer rules-এর ওপর নির্ভর করে।
4. দুটিই context limit এবং provider cost-এ হিসাব হয়; output generation-এর জন্য capacity reserve করা প্রয়োজন।
5. Model প্রতি step candidate token-এর probability হিসাব করে এবং sampling অনুযায়ী sequentially next token নির্বাচন করে।
6. Classification-এর জন্য সাধারণত low temperature বেশি appropriate, কারণ consistency এবং predictable output priority।
7. RAG retrieval quality, source freshness, access control এবং answer validation-এর উপর নির্ভরশীল। Retrieval ছাড়াও model unsupported বা incorrect information তৈরি করতে পারে।

## Chapter Summary

AI Engineering model-generated behavior-কে reliable application behavior-তে রূপান্তর করে। একজন AI Engineer model parameter, training ও inference বোঝেন, token এবং context limits manage করেন, generation settings বুঝেন এবং application-level validation, security ও observability যুক্ত করেন।

পরবর্তী chapter-এ AI-এর ইতিহাস, types, capabilities ও limitations আরও বিস্তারিতভাবে আলোচনা করা হবে।
