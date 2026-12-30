# AI Engineering --- Level 2 Detailed Study Notes

## LLM & Generative AI Engineering

**ভাষা:** সহজ বাংলা; Technical terms English-এ রাখা হয়েছে\
**উদাহরণ:** C# / ASP.NET Core\
**বর্তমান course progress:** Chapter 07 --- Lesson 02 চলমান

------------------------------------------------------------------------

# সূচিপত্র

1.  Level 2-এর লক্ষ্য ও roadmap
2.  Chapter 07 --- Understanding Large Language Models
    -   Lesson 01 --- Introduction to LLMs
    -   Lesson 02 --- LLM Architecture and Internal Components
3.  Chapter 08 --- Transformer Architecture
4.  Chapter 09 --- Tokens and Context Windows
5.  Chapter 10 --- Embeddings and Semantic Search
6.  Chapter 11 --- Prompt Engineering
7.  Chapter 12 --- LLM Parameters and Decoding
8.  End-to-end .NET Architecture
9.  Important Comparisons
10. Glossary
11. Practice Questions
12. Current Learning Progress

------------------------------------------------------------------------

# 1. Level 2-এর লক্ষ্য ও roadmap

Level 1-এ আমরা AI, Machine Learning, Deep Learning, NLP এবং Generative
AI-এর foundation শিখেছি। Level 2-এ আমরা Large Language Model (LLM)-এর
ভেতরের কাজ এবং LLM দিয়ে real-world software application তৈরির
engineering concepts শিখব।

Level 2 শেষে তোমার বোঝা উচিত:

-   LLM কী এবং কীভাবে text generate করে।
-   Tokenizer, Token ID, Embedding, Transformer, Attention, Logits-এর
    কাজ।
-   Transformer architecture কীভাবে sequence process করে।
-   Token ও Context Window কীভাবে cost এবং latency-কে প্রভাবিত করে।
-   Embedding দিয়ে Semantic Search এবং RAG কীভাবে কাজ করে।
-   নির্ভরযোগ্য output পেতে Prompt কীভাবে design করতে হয়।
-   Temperature, Top-P, Max Output Tokens কীভাবে generation নিয়ন্ত্রণ করে।
-   .NET application-এ LLM নিরাপদভাবে integrate করার নিয়ম।

  -----------------------------------------------------------------------
  Chapter                 বিষয়                    মূল ধারণা
  ----------------------- ----------------------- -----------------------
  07                      Understanding LLMs      LLM, training, internal
                                                  components

  08                      Transformer             Attention, Q/K/V,
                          Architecture            Multi-Head Attention,
                                                  KV Cache

  09                      Tokens & Context        Tokenization, context
                          Windows                 capacity, token budget

  10                      Embeddings              Vector, similarity,
                                                  chunking, retrieval

  11                      Prompt Engineering      Instruction, context,
                                                  examples, structured
                                                  output

  12                      LLM Parameters          Temperature, Top-K,
                                                  Top-P, penalties,
                                                  stopping
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 2. Chapter 07 --- Understanding Large Language Models

# Lesson 01 --- Introduction to LLMs

## 2.1 Large Language Model (LLM) কী?

LLM-এর পূর্ণরূপ **Large Language Model**। এটি Deep Learning-ভিত্তিক একটি AI
model, যা বিপুল পরিমাণ text data থেকে language pattern, শব্দের সম্পর্ক,
বাক্যের গঠন এবং context অনুযায়ী পরবর্তী token অনুমান করতে শেখে।

সহজভাবে বোঝো:

মানুষ অনেক বই, গল্প, কথোপকথন এবং বাক্য পড়ে ভাষার pattern শেখে। LLM-ও বিপুল
text data থেকে pattern শেখে। তবে মানুষের মতো সচেতনতা বা বাস্তব অভিজ্ঞতা
দিয়ে নয়; neural network-এর weights বা parameters-এর মধ্যে শেখা pattern
সংরক্ষিত থাকে।

উদাহরণ:

``` text
Input:
The capital city of Germany is

Possible continuation:
Berlin.
```

আরেকটি উদাহরণ:

``` text
Prompt:
Explain Dependency Injection in C# with a simple example.

Possible response:
Dependency Injection is a technique where a class receives
its dependencies from outside instead of creating them itself.
```

LLM শুধু প্রশ্নের উত্তর দেয় না। এটি text summarize, translate, classify,
extract, explain এবং code generate-ও করতে পারে।

### LLM কি database?

না। LLM-কে relational database হিসেবে ভাবা যাবে না।

-   Database-এ query করলে stored record পাওয়া যায়।
-   LLM learned parameters এবং current context ব্যবহার করে token generate
    করে।
-   LLM-এর response ভুল বা বানানো হতে পারে।
-   Enterprise application-এ authoritative information database বা
    trusted API থেকে আনতে হবে।

## 2.2 Next-Token Prediction

অনেক modern decoder-only LLM-এর generation-এর ভিত্তি হলো **Next-Token
Prediction**।

Model-কে একটি context দেওয়া হয়। Model অনুমান করে পরবর্তী token কী হতে
পারে। তারপর নতুন token-টি context-এ যুক্ত করে আবার পরবর্তী token অনুমান করে।

উদাহরণ:

``` text
Prompt:
C# is a

Step 1:
Model predicts: "programming"

Step 2:
Context becomes: "C# is a programming"

Model predicts: "language"

Step 3:
Context becomes: "C# is a programming language"
```

এটি illustrative example। বাস্তবে tokenizer অনুযায়ী একটি word এক বা একাধিক
token হতে পারে।

মূল কথা:

1.  Model বর্তমান context process করে।
2.  পরবর্তী token-এর score/probability তৈরি করে।
3.  Decoding strategy অনুযায়ী token নির্বাচন হয়।
4.  নির্বাচিত token context-এ যোগ হয়।
5.  এই process চলতে থাকে যতক্ষণ না stop condition আসে।

## 2.3 Traditional Language Model বনাম Modern LLM

  -----------------------------------------------------------------------
  বিষয়                    Traditional / ছোট       Modern LLM
                          Language Model          
  ----------------------- ----------------------- -----------------------
  Model size              তুলনামূলক ছোট             সাধারণত বড়

  Capability              সীমিত task              বহু ধরনের language task

  Context                 সাধারণত সীমিত           বড় context window থাকতে
                                                  পারে

  Architecture            N-gram, RNN ইত্যাদি      অধিকাংশ modern LLM
                                                  Transformer-based

  Adaptability            অনেক ক্ষেত্রে             Prompt দিয়ে বিভিন্ন task
                          task-specific           করা যায়
  -----------------------------------------------------------------------

## 2.4 Language Model-এর বিবর্তন

``` text
Rule-Based NLP
      |
      v
Statistical / N-gram Models
      |
      v
RNN
      |
      v
LSTM / GRU
      |
      v
Transformer
      |
      v
Modern LLMs
```

