# **Level 2 — LLM & GenAI Engineering**

## **Chapter 07 — Understanding Large Language Models (LLMs)**

### **Lesson 01 — Introduction to Large Language Models**

আজকের প্রথম লক্ষ্য হলো LLM-এর মূল ধারণা বোঝা। আমরা এখনই Transformer architecture বা Attention Mechanism-এ যাব না। সেগুলো পরবর্তী lesson-এ বিস্তারিত শিখব।

### **1. LLM কী?**

**LLM (Large Language Model)** হলো এমন একটি AI model, যা বিপুল পরিমাণ text data থেকে language-এর patterns, relationships এবং structure শিখে মানুষের ভাষা বুঝতে ও তৈরি করতে পারে।

উদাহরণ:

- ChatGPT
- Claude
- Gemini
- Llama
- Qwen

LLM দিয়ে করা যায়:

- প্রশ্নের উত্তর দেওয়া।
- Text summarization।
- Translation।
- Code generation।
- Code explanation।
- Document analysis।
- Information extraction।
- Conversational applications তৈরি।

তবে মনে রাখতে হবে, LLM মানুষের মতো করে সবকিছু বোঝে—এমন নিশ্চয়তা নেই। এটি শেখা patterns ও context ব্যবহার করে response তৈরি করে।

### **2. সাধারণ Language Model বনাম Large Language Model**

আগে Language Model তুলনামূলক ছোট ও সীমিত dataset নিয়ে তৈরি হতো।

ধরো, একটি সাধারণ Language Model-কে দেওয়া হলো:

```plaintext
I am going to ...
```

Model পরবর্তী শব্দ অনুমান করতে পারে:

```plaintext
school
```

অথবা:

```plaintext
work
```

এটাই মূল ধারণা—আগের text-এর ভিত্তিতে পরবর্তী token অনুমান করা।

আধুনিক LLM একই মৌলিক ধারণাকে অনেক বড় পরিসরে প্রয়োগ করে। এটি দীর্ঘ context, জটিল language patterns এবং বিভিন্ন ধরনের instruction নিয়ে কাজ করতে পারে।

| বিষয়          | Traditional Language Model | Modern LLM                              |
| ------------- | -------------------------- | --------------------------------------- |
| Model scale   | তুলনামূলক ছোট              | অনেক বড় হতে পারে                        |
| Training data | তুলনামূলক সীমিত            | বৃহৎ ও বৈচিত্র্যময়                      |
| Context       | সাধারণত সীমিত              | অনেক বড় হতে পারে                        |
| Task          | নির্দিষ্ট language task    | বিভিন্ন ধরনের task                      |
| Reasoning     | সীমিত                      | জটিল reasoning করতে সক্ষম, তবে ভুলও করে |
| Application   | নির্দিষ্ট NLP system       | Chatbot, coding, RAG, AI Agent          |

এগুলো সাধারণ তুলনা; প্রতিটি traditional model বা LLM-এর বৈশিষ্ট্য এক নয়।

### **3. LLM কীভাবে কাজ করে?**

আগের Level 1-এ আমরা Next-token Prediction শিখেছি। LLM-এর মূল generation process সেটির ওপরই নির্ভরশীল।

**LLM Text Generation Flow**

**User Prompt**

"Explain dependency injection in C#"

**Tokenization**

Text → Tokens → Token IDs

**LLM Processing**

Transformer layers + learned parameters

**Next-token Prediction**

Probability distribution + sampling

**Generated Response**

"Dependency Injection is a design pattern..."

এই process-এ model একবারে পুরো response তৈরি করে না। সাধারণত একের পর এক token generate করে।

### **4. কেন LLM এত গুরুত্বপূর্ণ?**

একজন .NET developer হিসেবে আগে তোমাকে প্রতিটি business scenario-এর জন্য আলাদা logic লিখতে হতো।

ধরো, একটি customer support application:

**Traditional approach:**

```csharp
if (message.Contains("refund"))
{
    // Refund workflow
}
else if (message.Contains("payment"))
{
    // Payment workflow
}
else if (message.Contains("account"))
{
    // Account workflow
}
```

এখানে প্রতিটি নতুন scenario-এর জন্য code পরিবর্তন করতে হতে পারে।

**LLM-based approach:**

Customer লিখল:

```plaintext
I paid twice for the same order.
Can you help me get my money back?
```

LLM message-এর intent বুঝতে এবং refund-related workflow নির্বাচন করতে সাহায্য করতে পারে।

তবে গুরুত্বপূর্ণ বিষয়:

- LLM intent বুঝতে সাহায্য করবে।
- C# backend customer ও order যাচাই করবে।
- Payment service প্রকৃত refund process করবে।
- Authorization ও business rules backend-এ থাকবে।

অর্থাৎ LLM application-এর সব দায়িত্ব নেবে না। এটি application-এর একটি intelligent component।

### **5. AI Engineering-এ LLM-এর অবস্থান**

```plaintext
ASP.NET Core Application
          |
          v
    AI Application Layer
          |
          v
     LLM Integration
          |
          v
    LLM Provider / API
          |
          v
       LLM Model
          |
          v
    Generated Response
```

আমরা Level 3-এ গিয়ে `Microsoft.Extensions.AI`, `IChatClient`, Semantic Kernel এবং C# দিয়ে এই integration হাতে-কলমে করব।

## **Knowledge Check — Question 1**

একটি e-commerce application-এ customer লিখল:

"I received the wrong product. I want to return it and get a refund."

কোন বক্তব্যটি LLM-এর ভূমিকা সবচেয়ে ভালোভাবে ব্যাখ্যা করে?

**A.** LLM নিজেই database থেকে product যাচাই করে এবং সরাসরি refund দিয়ে দেবে।

**B.** LLM customer-এর language ও intent বুঝতে সাহায্য করবে; কিন্তু order verification এবং refund execution backend service করবে।

**C.** LLM-এর জন্য আর কোনো backend business logic প্রয়োজন হবে না।

**D.** LLM শুধু predefined keyword match করতে পারে।

তোমার উত্তর এবং সংক্ষিপ্ত reasoning দাও। আমি সেটি evaluate করে পরবর্তী topic-এ যাব।