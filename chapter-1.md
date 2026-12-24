সঠিক উত্তর — C
চমৎকার! তোমার উত্তর একদম সঠিক।

RAG (Retrieval-Augmented Generation) এই সমস্যার জন্য উপযুক্ত।
কেন RAG?
ধরো, তোমার Banking AI-এর কাছে তিনটি document আছে:
- Banking Policy 2026
- Updated Interest Rate 2026
- Customer Account Rules
আগামী মাসে Interest Rate পরিবর্তন হলো।

RAG ব্যবহার করলে:
1. নতুন Interest Rate document database বা vector database-এ update করবে।
2. User প্রশ্ন করবে: "What is the current interest rate?"
3. RAG relevant document retrieve করবে।
4. Retrieved information LLM-এর কাছে context হিসেবে পাঠাবে।
5. LLM সেই context ব্যবহার করে উত্তর তৈরি করবে।
User Question

Retrieve Relevant Documents

Retrieved Context + User Question

LLM Generates Answer


Engineering Insight
একটি গুরুত্বপূর্ণ বিষয়:

RAG ব্যবহার করলেই hallucination সম্পূর্ণ বন্ধ হয় না। তাই production banking application-এ:
- Source validation
- Document versioning
- Access control
- Citation/source tracking
- Answer validation
এগুলোও প্রয়োজন।
এখন পর্যন্ত তোমার Progress
প্রশ্ন	বিষয়	ফলাফল
Q1	Model Parameters	Correct
Q2	Training vs Inference	Correct
Q3	RAG vs Fine-tuning	Correct
3/3 — Excellent!
পরবর্তী Topic: Token ও Tokenization
এখানে আমরা বুঝব:
- Token কী?
- একটি word কি সবসময় একটি token?
- Tokenizer কীভাবে text ভাঙে?
- Input token ও Output token কী?
- Token কীভাবে AI API-এর cost এবং context window-কে প্রভাবিত করে?
এটি বোঝা AI Engineer হিসেবে অত্যন্ত গুরুত্বপূর্ণ।