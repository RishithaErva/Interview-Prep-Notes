# Interview Prep Notes

Placement / interview preparation notes: CS fundamentals, ML & GenAI, puzzles, aptitude, behavioural prep and
project deep-dives. Every topic folder has a **README.md** (readable directly on GitHub, searchable, works on mobile)
and the **original PDF**.

> Tip: press `t` on the GitHub repo page to fuzzy-find a file, or use the search box to search across all notes.

## 📚 Subjects

| Topic | What's inside | Words |
|---|---|---|
| [Data Structures and Algorithms](2.All_Subjects/Data-Structures-and-Algorithms/) | Patterns, C++ templates, complexities, company PYQs | 25,496 |
| [Object-Oriented Programming](2.All_Subjects/Object-Oriented-Programming/) | OOP pillars, C++/Java specifics, SOLID, design patterns + C++ tutorial notes (#20–#58) | 16,996 |
| [C and C++ Programming](2.All_Subjects/C-and-Cpp-Programming/) | Pointers, memory, STL, modern C++, tricky outputs | 16,571 |
| [Operating Systems](2.All_Subjects/Operating-Systems/) | Processes, scheduling, sync, deadlocks, memory, file systems | 19,515 |
| [Computer Networks](2.All_Subjects/Computer-Networks/) | OSI/TCP-IP, TCP/UDP, HTTP, DNS, routing, security | 16,489 |
| [DBMS and SQL](2.All_Subjects/DBMS-and-SQL/) | Normalization, transactions, indexing, SQL queries | 18,107 |
| [System Design and Cloud/DevOps](2.All_Subjects/System-Design-and-Cloud-DevOps/) | HLD building blocks, case studies, cloud and DevOps | 15,823 |
| [Machine Learning and GenAI](2.All_Subjects/Machine-Learning-and-GenAI/) | NEW: maths, classical ML, DL, transformers, LLMs, RAG, agents, MLOps, ML system design | 16,014 |
| [Puzzles](2.All_Subjects/Puzzles/) | Classic, probability, logic and estimation puzzles with solutions | 3,248 |
| [Computer Architecture (COA) and Embedded Basics](2.All_Subjects/Computer-Architecture-COA/) | Digital logic, ISA, pipelining, caches, ARM/embedded | 4,381 |
| [Java and Python Specifics](2.All_Subjects/Java-and-Python/) | JVM, GC, collections, concurrency; Python internals | 3,243 |
| [Aptitude and Online Assessment (OA) Practice](2.All_Subjects/Aptitude-and-OA/) | Quant, logical reasoning, CS MCQs, OA strategy | 1,964 |
| [Behavioral and HR](2.All_Subjects/Behavioral-and-HR/) | STAR stories, HR questions, company-specific tips | 11,401 |

## 🛠️ Project Interview Prep

| Topic | What's inside | Words |
|---|---|---|
| [Dynamo-Inspired Key-Value Store](1.Projects_Prep/Dynamo-Key-Value-Store/) | Distributed KV store: consistent hashing, replication, quorums, vector clocks | 7,913 |
| [Language Model](1.Projects_Prep/Language-Model/) | Telugu/Nepali GPT from scratch: tokenizer, pretraining, reasoning fine-tune | 8,891 |
| [Night2Day Segmentation](1.Projects_Prep/Night2Day-Segmentation/) | Night-to-day image translation and segmentation | 7,525 |
| [P2P File Sharing System](1.Projects_Prep/P2P-File-Sharing-System/) | Peer-to-peer file sharing: trackers, chunking, sockets, threads | 11,093 |
| [POSIX Shell](1.Projects_Prep/POSIX-Shell/) | Custom shell: fork/exec, pipes, redirection, signals, job control | 8,377 |
| [Political Answer Understanding](1.Projects_Prep/Political-Answer-Understanding/) | NLP: understanding/classifying answers to political questions | 7,241 |
| [Regrade Appeal Agent](1.Projects_Prep/Regrade-Appeal-Agent/) | LLM agent for handling regrade appeals | 10,191 |

## 📄 Coding Questions and Extra PDFs

| File | What's inside |
|---|---|
| [DSA Questions From the Question Bank](3.Coding_Questions/) | 163 DSA questions from the question bank (asked by seniors + likely): question, one example and C++ code for each |
| [Coding Questions and Solutions](<3.Coding_Questions/Coding Questions and Solutions.pdf>) | 108 coding problems with solutions (LeetCode, practice problems, Meltwater OA, Apple, MathWorks PYQs): each problem with one example and its code on its own page; clickable bookmarks |
| [Placement Interview Question Bank](<Placement Interview Question Bank.pdf>) | Question bank by subject (C/C++, OOP, OS, CN, DBMS, system design, HR, ...); the DSA questions are in the README above |
| [Python](<3.Coding_Questions/Python.pdf>) | Python notes |
| [SQL](<3.Coding_Questions/SQL.pdf>) | SQL notes |

## Suggested order before an interview

1. **DSA** daily (coding rounds everywhere).
2. **OOP + C/C++ + OS + DBMS + CN** (core CS rounds).
3. **System Design** (SDE) or **Machine Learning and GenAI** (ML/GenAI roles).
4. **Your projects** (every resume line is fair game).
5. **Puzzles, Aptitude/OA, COA** (company-specific), then **Behavioral & HR**.

## 🎯 What each company asked (from seniors' interview experiences) → where to read

| Company | What they focus on | Read |
|---|---|---|
| Google | DSA (graphs, BFS/multi-source BFS, intervals/sweep line, KMP), Googliness | DSA, Behavioral |
| Microsoft | DSA (optimal directly), puzzles, OS virtual memory, CN layers + HTTPS; ML (PCA, n-grams) for AI roles | DSA, Puzzles, OS, CN, ML |
| Apple | DSA + DS choice, resume deep-dive (JWT, gRPC vs REST, transformers), DBMS/OS/CN/C/OOP rapid fire, strong behavioural | all core subjects, CN visual guide, Behavioral |
| Qualcomm | C & pointers, bit manipulation, OS depth (paging/TLB, IPC, sync, interrupts), C++ (virtual, smart pointers, macros), COA, puzzles, security for some panels | C/C++, OS, COA, OOP, CN (crypto), Puzzles |
| NVIDIA | OS (schedulers, interrupts, context switch, priority inversion), C (`volatile`, malloc/realloc, smart pointers), linked lists, puzzles | OS, C/C++, DSA, Puzzles |
| SAP Labs | DSA, LRU/LFU, LLD (zoo, interview system), SQL, Kubernetes/Docker/distributed systems (Raft, CAP), git, LLM basics | System Design, OOP, DBMS, OS (containers), ML |
| Oracle | DSA on paper, SQL (max salary per dept), indexing/B+ trees, hashing, OOP, external sort, distributed systems | DSA, DBMS, OOP, OS |
| MathWorks | OOP + C/C++/Java output questions, pointers, smart pointers, fork/dup2, linked lists; very heavy HR/managerial (attend the PPT: EDG) | OOP, C/C++, Java-Python, Behavioral |
| Navi | DSA (DP, greedy, binary search), deep project/design grilling (Kafka, HTTP/2, CAP, payments, cloud-native) | DSA, System Design, CN |
| Flipkart | DSA; DS role: PCA, LM probability, cross-entropy, sigmoid gradient, attention complexity | DSA, ML |
| Atlassian | MLE: ML craft (project, metrics, loss, ensembles, LLM/RAG); DE: SQL, data pipelines, Parquet | ML, DBMS, System Design |
| IDfy / CloudPhysician / Schneider | optimizers, activations, regularization, temperature; backprop, CV design, real-time inference; feature selection, RAG, LLM eval | ML |
| Typeface | resume, rate limiter, LLD (Google Docs + justify), JWT, sockets, TLS | System Design, OOP, CN |
| FinBox / Head Digital / Meltwater / Oleria / CHUBB / TCS Research | DSA, puzzles, backend design (DB schema, Redis sessions, load balancing), git, normal forms, P2P/BitTorrent | DSA, DBMS, System Design, CN, Puzzles |

**Advice repeated by almost every senior:** think aloud and state assumptions; ask clarifying questions; give complexities for every approach; write clean, runnable code (hard-code test inputs, implement your own Node/Tree classes); know every word on your resume and every design decision in your projects; explain concepts with real examples, not definitions; always ask the interviewer questions at the end.
