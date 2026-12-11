# AI Engineer Roadmap

Beginner to advanced in 8 phases, about 56–74 weeks at 10–15 hours a week. Exported 2026-12-11.

## 1. Programming foundations

**Level:** Beginner · **Time:** 6–8 weeks

Every AI system is software first. You need fluent Python, version control and data access before any model work.

### Skills
- [ ] **Python fundamentals**: Types, control flow, functions, modules, error handling
- [ ] **Object-oriented and idiomatic Python**: Classes, dataclasses, comprehensions, type hints
- [ ] **Environments and packages**: venv or uv, pip, requirements, project layout
- [ ] **Git and GitHub**: Branches, pull requests, resolving conflicts
- [ ] **Command line basics**: Navigating, piping, scripts, environment variables
- [ ] **SQL basics**: SELECT, JOIN, GROUP BY, indexes
- [ ] **HTTP, REST APIs and JSON**: Calling APIs with requests or httpx, auth headers

### Milestone project
- [ ] Build a CLI tool that pulls data from a public API, stores it in SQLite and prints a summary report

### University courses (Stanford, Harvard, MIT)
- [CS50x: Introduction to Computer Science](https://cs50.harvard.edu/x/) · Harvard · Course · Free
- [CS50P: Introduction to Programming with Python](https://cs50.harvard.edu/python/) · Harvard · Course · Free
- [CS50 SQL: Introduction to Databases with SQL](https://cs50.harvard.edu/sql/) · Harvard · Course · Free
- [CS50 Web Programming with Python and JavaScript](https://cs50.harvard.edu/web/) · Harvard · Course · Free
- [Code in Place (based on CS106A)](https://codeinplace.stanford.edu/) · Stanford · Course · Free
- [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/) · MIT · Course · Free
- [CS50 lectures](https://www.youtube.com/@cs50) · Harvard · Video · Free

### Other resources
- [The Python Tutorial](https://docs.python.org/3/tutorial/) · python.org · Docs · Free
- [Learn Git Branching](https://learngitbranching.js.org/) · Interactive · Docs · Free
- [SQLBolt](https://sqlbolt.com/) · Interactive SQL lessons · Docs · Free
- [Learn Python – Full Course for Beginners](https://www.youtube.com/watch?v=rfscVS0vtbw) · freeCodeCamp · Video · Free
- [Git and GitHub for Beginners – Crash Course](https://www.youtube.com/watch?v=RGOj5yH7evk) · freeCodeCamp · Video · Free
- [SQL Tutorial – Full Database Course for Beginners](https://www.youtube.com/watch?v=HXV3zeQKqGY) · freeCodeCamp · Video · Free
- [Corey Schafer's Python tutorials](https://www.youtube.com/@coreyms) · YouTube channel · Video · Free

## 2. Math for machine learning

**Level:** Beginner · **Time:** 6–8 weeks

Models are linear algebra plus calculus plus probability. Intuition here makes everything later click.

### Skills
- [ ] **Linear algebra**: Vectors, matrices, dot products, matrix multiplication, eigenvectors
- [ ] **Calculus**: Derivatives, partial derivatives, gradients, chain rule
- [ ] **Probability**: Random variables, distributions, conditional probability, Bayes' rule
- [ ] **Statistics**: Mean, variance, sampling, confidence intervals, hypothesis tests
- [ ] **NumPy**: Arrays, broadcasting, vectorised operations

### Milestone project
- [ ] Implement linear and logistic regression with gradient descent from scratch in NumPy, and plot the loss curve

### University courses (Stanford, Harvard, MIT)
- [CS109: Probability for Computer Scientists](https://web.stanford.edu/class/cs109/) · Stanford · Course · Free
- [Statistics 110: Probability (Joe Blitzstein)](https://www.youtube.com/playlist?list=PL2SOU6wwxB0uwwH80KTQ6ht66KWxbzTIo) · Harvard · Video · Free
- [18.06 Linear Algebra (Gilbert Strang)](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) · MIT · Course · Free

### Other resources
- [Mathematics for Machine Learning](https://mml-book.github.io/) · Deisenroth, Faisal, Ong · Book · Free PDF
- [Statistics and Probability](https://www.khanacademy.org/math/statistics-probability) · Khan Academy · Course · Free
- [Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) · 3Blue1Brown · Video · Free
- [Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) · 3Blue1Brown · Video · Free
- [Statistics Fundamentals](https://www.youtube.com/playlist?list=PLblh5JKOoLUK0FLuzwntyYI10UQFUhsY9) · StatQuest · Video · Free

## 3. Data and classical machine learning

**Level:** Intermediate · **Time:** 8–10 weeks

Learn how models are trained, evaluated and fooled on tabular data. These habits carry straight into LLM evaluation.

### Skills
- [ ] **pandas and data cleaning**: Loading, joining, missing values, outliers
- [ ] **Data visualisation**: matplotlib or seaborn, exploratory analysis
- [ ] **Supervised learning**: Linear models, decision trees, random forests, gradient boosting
- [ ] **Unsupervised learning**: k-means, PCA, dimensionality reduction
- [ ] **Model evaluation**: Train/val/test splits, cross-validation, precision, recall, ROC-AUC
- [ ] **Feature engineering and leakage**: Encoding, scaling, avoiding target leakage
- [ ] **Classic AI: search and reasoning**: Search, constraint satisfaction, probabilistic reasoning

### Milestone project
- [ ] Enter a Kaggle competition end to end and publish a notebook explaining your features, validation and score

### University courses (Stanford, Harvard, MIT)
- [CS229: Machine Learning](https://cs229.stanford.edu/) · Stanford · Course · Free
- [CS229: Machine Learning (Spring 2022)](https://www.youtube.com/playlist?list=PLoROMvodv4rNyWOpJg_Yh4NSqI4Z4vOYy) · Stanford · Video · Free
- [CS229: Machine Learning (Summer 2019, Anand Avati)](https://www.youtube.com/playlist?list=PLoROMvodv4rNH7qL6-efu_q2_bPuy0adh) · Stanford · Video · Free
- [CS221: Artificial Intelligence – Principles and Techniques](https://stanford-cs221.github.io/autumn2023/) · Stanford · Course · Free
- [CS221 lectures (Autumn 2021)](https://www.youtube.com/playlist?list=PLoROMvodv4rOca_Ovz1DvdtWuz8BfSWL2) · Stanford · Video · Free
- [CS50 AI: Introduction to AI with Python](https://cs50.harvard.edu/ai/) · Harvard · Course · Free
- [CS50 AI lectures](https://www.youtube.com/playlist?list=PLhQjrBD2T381PopUTYtMSstgk-hsTGkVm) · Harvard · Video · Free
- [CS109A: Introduction to Data Science](https://harvard-iacs.github.io/2019-CS109A/) · Harvard · Course · Free
- [Professional Certificate in Data Science](https://www.edx.org/certificates/professional-certificate/harvardx-data-science) · Harvard · Course · Free to audit
- [Machine Learning Specialization](https://www.coursera.org/specializations/machine-learning-introduction) · Stanford · Course · Free to audit

### Other resources
- [Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) · Google · Course · Free
- [Kaggle Learn micro-courses](https://www.kaggle.com/learn) · Kaggle · Course · Free
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html) · scikit-learn · Docs · Free
- [Machine Learning playlist](https://www.youtube.com/playlist?list=PLblh5JKOoLUICTaGLRoHQDuF_7q2GfuJF) · StatQuest · Video · Free
- [Machine Learning for Everybody – Full Course](https://www.youtube.com/watch?v=i_LwzRVP7bg) · freeCodeCamp · Video · Free

## 4. Deep learning

**Level:** Intermediate · **Time:** 8–10 weeks

Neural networks, backpropagation and PyTorch are the machinery underneath every modern AI model.

### Skills
- [ ] **Neural networks and backpropagation**: Neurons, activations, loss functions, autograd
- [ ] **PyTorch**: Tensors, modules, DataLoaders, training loops
- [ ] **Training well**: Optimisers, learning-rate schedules, regularisation, GPUs
- [ ] **CNNs and computer vision**: Convolutions, transfer learning
- [ ] **Sequence models**: RNNs, LSTMs, and why attention replaced them
- [ ] **Embeddings**: Representing words, images and items as vectors

### Milestone project
- [ ] Train an image classifier from scratch, then fine-tune a pretrained model and compare accuracy and training time

### University courses (Stanford, Harvard, MIT)
- [CS230: Deep Learning](https://cs230.stanford.edu/) · Stanford · Course · Free
- [CS230: Deep Learning (Autumn 2018, Andrew Ng)](https://www.youtube.com/playlist?list=PLoROMvodv4rOABXSygHTsbvUz4G_YQhOb) · Stanford · Video · Free
- [CS231n: Deep Learning for Computer Vision](https://cs231n.stanford.edu/) · Stanford · Course · Free
- [CS231n lectures (Spring 2017)](https://www.youtube.com/playlist?list=PL3FW7Lu3i5JvHM8ljYj-zLfQRF3EO8sYv) · Stanford · Video · Free
- [6.S191: Introduction to Deep Learning](https://introtodeeplearning.com/) · MIT · Course · Free
- [6.S191 lectures](https://www.youtube.com/playlist?list=PLtBw6njQRU-rwp5__7C0oIVt26ZgjG9NI) · MIT · Video · Free

### Other resources
- [Deep Learning Specialization](https://www.coursera.org/specializations/deep-learning) · DeepLearning.AI · Coursera · Course · Free to audit
- [Practical Deep Learning for Coders](https://course.fast.ai/) · fast.ai · Course · Free
- [Dive into Deep Learning](https://d2l.ai/) · d2l.ai · Book · Free
- [Learn PyTorch for Deep Learning](https://www.learnpytorch.io/) · Daniel Bourke · Docs · Free
- [PyTorch Tutorials](https://pytorch.org/tutorials/) · pytorch.org · Docs · Free
- [Neural Networks series](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) · 3Blue1Brown · Video · Free
- [Building micrograd: intro to neural nets and backprop](https://www.youtube.com/watch?v=VMj-3S1tku0) · Andrej Karpathy · Video · Free
- [Neural Networks: Zero to Hero](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ) · Andrej Karpathy · Video · Free
- [PyTorch for Deep Learning – Full Course](https://www.youtube.com/watch?v=V_xro1bcAuA) · freeCodeCamp · Video · Free

## 5. LLMs and transformers

**Level:** Intermediate · **Time:** 6–8 weeks

Understand what an LLM is doing inside, so you can reason about context, cost, failure modes and fine-tuning.

### Skills
- [ ] **Tokenisation**: BPE, token counts, why tokens drive cost and limits
- [ ] **Attention and the transformer**: Self-attention, multi-head attention, positional encoding
- [ ] **How LLMs are trained**: Pretraining, instruction tuning, RLHF and preference tuning
- [ ] **Sampling and decoding**: Temperature, top-p, max tokens, stop sequences
- [ ] **Prompt engineering**: System prompts, few-shot examples, chain of thought, structured prompts
- [ ] **Hugging Face ecosystem**: transformers, datasets, model hub

### Milestone project
- [ ] Build a small GPT on a text corpus by following nanoGPT, and write up what each component does

### University courses (Stanford, Harvard, MIT)
- [CS224n: NLP with Deep Learning](https://web.stanford.edu/class/cs224n/) · Stanford · Course · Free
- [CS224n lectures (Winter 2021)](https://www.youtube.com/playlist?list=PLoROMvodv4rOSH4v6133s9LFPRHjEmbmJ) · Stanford · Video · Free
- [CS25: Transformers United](https://web.stanford.edu/class/cs25/) · Stanford · Course · Free
- [CS25: Transformers United lectures](https://www.youtube.com/playlist?list=PLoROMvodv4rNiJRchCzutFw5ItR_Z27CM) · Stanford · Video · Free
- [CS324: Large Language Models](https://stanford-cs324.github.io/winter2022/) · Stanford · Course · Free
- [CS224U: Natural Language Understanding](https://web.stanford.edu/class/cs224u/) · Stanford · Course · Free
- [XCS224U: Natural Language Understanding (2023)](https://www.youtube.com/playlist?list=PLoROMvodv4rOwvldxftJTmoR3kRcWkJBp) · Stanford · Video · Free

### Other resources
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) · Jay Alammar · Docs · Free
- [LLM Course](https://huggingface.co/learn/llm-course) · Hugging Face · Course · Free
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) · Vaswani et al. · arXiv · Docs · Free
- [Prompt Engineering Guide](https://www.promptingguide.ai/) · DAIR.AI · Docs · Free
- [nanoGPT](https://github.com/karpathy/nanoGPT) · Andrej Karpathy · GitHub · Docs · Free
- [Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs) · 3Blue1Brown · Video · Free
- [Transformers, the tech behind LLMs](https://www.youtube.com/watch?v=wjZofJX0v4M) · 3Blue1Brown · Video · Free
- [Attention in transformers, step by step](https://www.youtube.com/watch?v=eMlx5fFNoYc) · 3Blue1Brown · Video · Free
- [Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) · Andrej Karpathy · Video · Free
- [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) · Andrej Karpathy · Video · Free
- [Let's build GPT: from scratch, in code](https://www.youtube.com/watch?v=kCc8FmEb1nY) · Andrej Karpathy · Video · Free
- [Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) · Andrej Karpathy · Video · Free

## 6. Building with LLMs: RAG, tools and agents

**Level:** Intermediate · **Time:** 8–10 weeks

This is the day-to-day work of an AI Engineer: turning model APIs into reliable features that answer from your data and take actions. Universities don't teach this yet, so industry courses lead here.

### Skills
- [ ] **LLM APIs**: Messages, streaming, system prompts, token and cost accounting (Claude, OpenAI, open models)
- [ ] **Structured output and tool use**: JSON schemas, Pydantic validation, function calling
- [ ] **Embeddings and vector search**: Chunking, embedding models, vector stores, hybrid search, reranking
- [ ] **Retrieval-augmented generation**: Grounding answers, citations, handling no-answer cases
- [ ] **Agents and workflows**: Routing, prompt chaining, tool loops, when not to use an agent
- [ ] **Model Context Protocol**: Connecting models to tools and data through MCP servers
- [ ] **Evaluation**: Golden datasets, LLM-as-judge, regression tests for prompts

### Milestone projects
- [ ] Build a RAG assistant over your own documents with citations and a 50-question eval set
- [ ] Build a tool-using agent that calls at least two real APIs or MCP servers and logs every step

### Other resources
- [Claude documentation](https://docs.claude.com/) · Anthropic · Docs · Free
- [Anthropic courses (prompting, tool use, API)](https://github.com/anthropics/courses) · Anthropic · GitHub · Course · Free
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · Anthropic Engineering · Docs · Free
- [OpenAI Cookbook](https://cookbook.openai.com/) · OpenAI · Docs · Free
- [Model Context Protocol](https://modelcontextprotocol.io/) · modelcontextprotocol.io · Docs · Free
- [AI Agents Course](https://huggingface.co/learn/agents-course) · Hugging Face · Course · Free
- [Short courses on RAG, agents and evals](https://www.deeplearning.ai/short-courses/) · DeepLearning.AI · Course · Free
- [LLM Zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp) · DataTalks.Club · GitHub · Course · Free
- [LangGraph](https://langchain-ai.github.io/langgraph/) · LangChain · Docs · Free
- [LlamaIndex](https://docs.llamaindex.ai/) · LlamaIndex · Docs · Free
- [Pydantic](https://docs.pydantic.dev/) · pydantic.dev · Docs · Free
- [Your AI product needs evals](https://hamel.dev/blog/posts/evals/) · Hamel Husain · Docs · Free
- [Ragas: RAG evaluation](https://docs.ragas.io/) · Ragas · Docs · Free
- [What is Retrieval-Augmented Generation (RAG)?](https://www.youtube.com/watch?v=T-D1OfcDW1M) · IBM Technology · Video · Free
- [Learn RAG From Scratch](https://www.youtube.com/watch?v=sVcwVQRHIc8) · freeCodeCamp · LangChain · Video · Free
- [How I use LLMs](https://www.youtube.com/watch?v=EWvNQjAaOHw) · Andrej Karpathy · Video · Free
- [DeepLearning.AI channel](https://www.youtube.com/@Deeplearningai) · YouTube channel · Video · Free
- [Anthropic channel](https://www.youtube.com/@anthropic-ai) · YouTube channel · Video · Free

## 7. Production, LLMOps and MLOps

**Level:** Advanced · **Time:** 6–8 weeks

A demo becomes a product when it is deployed, observable, affordable, secure and tested on every change.

### Skills
- [ ] **Serving with FastAPI**: Async endpoints, streaming responses, request validation
- [ ] **Docker and cloud deployment**: Images, compose, deploying to AWS, GCP or Azure
- [ ] **CI/CD for AI apps**: Automated tests and evals on every pull request
- [ ] **Observability**: Tracing, logging prompts and responses, dashboards, alerts
- [ ] **Cost and latency**: Caching, prompt caching, batching, model routing, token budgets
- [ ] **Safety and security**: Prompt injection, guardrails, PII handling, rate limits
- [ ] **Self-hosted model serving**: vLLM, quantisation, GPU sizing

### Milestone project
- [ ] Deploy your RAG assistant with Docker and CI, add tracing and a cost-per-request dashboard, and run evals before every release

### University courses (Stanford, Harvard, MIT)
- [CS329S: Machine Learning Systems Design](https://stanford-cs329s.github.io/) · Stanford · Course · Free
- [CS246: Mining Massive Data Sets](https://web.stanford.edu/class/cs246/) · Stanford · Course · Free
- [Machine Learning Systems (CS249r textbook)](https://mlsysbook.ai/) · Harvard · Book · Free
- [Professional Certificate in Tiny Machine Learning](https://www.edx.org/certificates/professional-certificate/harvardx-tiny-machine-learning) · Harvard · Course · Free to audit

### Other resources
- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/) · fastapi.tiangolo.com · Docs · Free
- [Docker: Get started](https://docs.docker.com/get-started/) · Docker · Docs · Free
- [Made With ML](https://madewithml.com/) · Goku Mohandas · Course · Free
- [MLOps Zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp) · DataTalks.Club · GitHub · Course · Free
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/) · FSDL · Course · Free
- [vLLM documentation](https://docs.vllm.ai/) · vLLM · Docs · Free
- [OpenAI Evals](https://github.com/openai/evals) · OpenAI · GitHub · Docs · Free
- [Designing ML Systems / AI Engineering](https://huyenchip.com/books/) · Chip Huyen · Book · Paid

## 8. Advanced specialisation

**Level:** Advanced · **Time:** 8–12 weeks

Go deeper where you want to stand out: adapting models, training them, and keeping up with research.

### Skills
- [ ] **Fine-tuning with LoRA and PEFT**: Dataset prep, adapters, evaluation against the base model
- [ ] **Preference tuning and RL**: RLHF, DPO, policy gradients and when they beat prompting
- [ ] **Training at scale**: Mixed precision, distributed data parallel, memory budgets
- [ ] **Language models from scratch**: Data pipelines, scaling laws, efficient architectures
- [ ] **Generative and multimodal models**: Diffusion, VAEs, vision-language models, speech
- [ ] **Reading research**: One paper a week, reproducing key results
- [ ] **Open-source contribution**: Fixes or features in a library you use

### Milestone project
- [ ] Fine-tune an open model with LoRA for a domain task, then publish the dataset card, eval results and a comparison with prompting a frontier model

### University courses (Stanford, Harvard, MIT)
- [CS336: Language Modeling from Scratch](https://stanford-cs336.github.io/) · Stanford · Course · Free
- [CS336 lectures (2025)](https://www.youtube.com/playlist?list=PLoROMvodv4rOY23Y0BoGoBGgQ1zmU_MT_) · Stanford · Video · Free
- [CS234: Reinforcement Learning](https://web.stanford.edu/class/cs234/) · Stanford · Course · Free
- [CS236: Deep Generative Models](https://deepgenerativemodels.github.io/) · Stanford · Course · Free
- [CS224W: Machine Learning with Graphs](https://web.stanford.edu/class/cs224w/) · Stanford · Course · Free
- [CS197: AI Research Experiences](https://www.cs197.seas.harvard.edu/) · Harvard · Course · Free
- [Stanford Online lectures](https://www.youtube.com/@stanfordonline) · Stanford · Video · Free

### Other resources
- [PEFT documentation](https://huggingface.co/docs/peft) · Hugging Face · Docs · Free
- [Lil'Log research blog](https://lilianweng.github.io/) · Lilian Weng · Docs · Free
- [Kaggle competitions](https://www.kaggle.com/competitions) · Kaggle · Docs · Free
- [Let's reproduce GPT-2 (124M)](https://www.youtube.com/watch?v=l8pRSuU81PU) · Andrej Karpathy · Video · Free
- [How DeepSeek Rewrote the Transformer (MLA)](https://www.youtube.com/watch?v=0VLAoVGf_74) · Welch Labs · Video · Free

## Project ideas

- [ ] **Expense tracker CLI** · Beginner · Phase 1 · Not started
  - Log expenses from the terminal into SQLite and print monthly summaries and category charts.
  - Stretch: Import a bank CSV and auto-categorise rows.
  - Start with: [Python tutorial](https://docs.python.org/3/tutorial/)
- [ ] **API data collector** · Beginner · Phase 1 · Not started
  - Pull weather, news or exchange-rate data on a schedule, cache it, and show trends.
  - Stretch: Add retries, rate limiting and a small web page with FastAPI.
  - Start with: [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/)
- [ ] **Gradient descent visualiser** · Beginner · Phase 2 · Not started
  - Animate gradient descent on 2D loss surfaces and compare learning rates and momentum.
  - Stretch: Add Adam and show why it converges faster on ravines.
  - Start with: [Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr)
- [ ] **A/B test analyser** · Beginner · Phase 2 · Not started
  - Simulate experiments, compute p-values and confidence intervals, and explain the result in plain words.
  - Stretch: Add a Bayesian version and compare conclusions.
  - Start with: [Stat 110 lectures](https://www.youtube.com/playlist?list=PL2SOU6wwxB0uwwH80KTQ6ht66KWxbzTIo)
- [ ] **Your first LLM chat app** · Beginner · Phase 6 · Not started
  - A terminal chat with the Claude API that streams replies and saves conversations to disk.
  - Stretch: Add a system-prompt switcher and token-cost display.
  - Start with: [Anthropic courses](https://github.com/anthropics/courses)
- [ ] **Price prediction model** · Intermediate · Phase 3 · Not started
  - Predict house or product prices from tabular data, with a clear validation setup and a model card.
  - Stretch: Explain predictions with SHAP values.
  - Start with: [Kaggle datasets](https://www.kaggle.com/datasets)
- [ ] **Customer churn classifier** · Intermediate · Phase 3 · Not started
  - Predict which customers will leave, tune for recall, and present the business trade-off.
  - Stretch: Turn it into a small API with a monitoring notebook.
  - Start with: [scikit-learn guide](https://scikit-learn.org/stable/user_guide.html)
- [ ] **Product review sentiment** · Intermediate · Phase 4 · Not started
  - Compare a classical TF-IDF model, a fine-tuned BERT and an LLM prompt on product reviews.
  - Stretch: Extract the reasons behind negative reviews, not just the label.
  - Start with: [Hugging Face datasets](https://huggingface.co/datasets)
- [ ] **Product photo classifier** · Intermediate · Phase 4 · Not started
  - Classify product images by category with transfer learning and publish a demo.
  - Stretch: Detect bad photos (blurry, wrong background) automatically.
  - Start with: [Learn PyTorch](https://www.learnpytorch.io/)
- [ ] **Tiny GPT on your own text** · Intermediate · Phase 5 · Not started
  - Train a character-level transformer on a corpus you care about and sample from it.
  - Stretch: Swap in a BPE tokenizer and compare quality.
  - Start with: [nanoGPT](https://github.com/karpathy/nanoGPT)
- [ ] **Tokenizer from scratch** · Intermediate · Phase 5 · Not started
  - Implement byte-pair encoding, train it on text, and compare token counts across languages.
  - Stretch: Measure how token counts change API cost for the same prompt.
  - Start with: [minbpe](https://github.com/karpathy/minbpe)
- [ ] **Docs Q&A with citations** · Intermediate · Phase 6 · Not started
  - A RAG assistant over your team's docs that cites sources and says when it doesn't know.
  - Stretch: Add hybrid search and a reranker; show the eval score change.
  - Start with: [Anthropic quickstarts](https://github.com/anthropics/anthropic-quickstarts)
- [ ] **Support ticket triage agent** · Intermediate · Phase 6 · Not started
  - Classify incoming tickets, extract fields as validated JSON, and draft a reply for a human to approve.
  - Stretch: Route to different tools by ticket type and log every decision.
  - Start with: [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [ ] **MCP server for a tool you use** · Intermediate · Phase 6 · Not started
  - Expose an API or database you work with as an MCP server so Claude can query it safely.
  - Stretch: Add read-only and write tools with confirmation steps.
  - Start with: [MCP servers](https://github.com/modelcontextprotocol/servers)
- [ ] **Meeting notes summariser** · Intermediate · Phase 6 · Not started
  - Transcribe audio with Whisper, then summarise decisions and action items with an LLM.
  - Stretch: Speaker labels and a weekly digest across meetings.
  - Start with: [Whisper](https://github.com/openai/whisper)
- [ ] **Product listing generator** · Intermediate · Phase 6 · Not started
  - Generate e-commerce titles and bullet points from product specs, scored by an LLM judge against a style guide.
  - Stretch: A/B two prompts on 100 products and report which wins.
  - Start with: [Your AI product needs evals](https://hamel.dev/blog/posts/evals/)
- [ ] **Natural-language to SQL agent** · Intermediate · Phase 6 · Not started
  - Answer questions over a sample database by writing and running SQL, with a read-only guardrail.
  - Stretch: Self-correct when a query errors, and show the SQL to the user.
  - Start with: [LangGraph](https://github.com/langchain-ai/langgraph)
- [ ] **Production-grade RAG service** · Advanced · Phase 7 · Not started
  - Ship your RAG app with Docker, FastAPI, tracing, caching, a cost-per-request dashboard and evals in CI.
  - Stretch: Add canary releases that compare eval scores before full rollout.
  - Start with: [Made With ML](https://madewithml.com/)
- [ ] **Prompt-injection red-team harness** · Advanced · Phase 7 · Not started
  - Attack your own agent with injected instructions in documents and tool output, and measure what gets through.
  - Stretch: Add defences one at a time and chart the attack success rate.
  - Start with: [Ragas](https://docs.ragas.io/)
- [ ] **Self-hosted model benchmark** · Advanced · Phase 7 · Not started
  - Serve an open model with vLLM or llama.cpp and compare latency, throughput and cost against an API.
  - Stretch: Route easy requests to the local model and hard ones to the API.
  - Start with: [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [ ] **LoRA fine-tune for a domain task** · Advanced · Phase 8 · Not started
  - Fine-tune a small open model on your own labelled data and compare it with prompting a frontier model.
  - Stretch: Try QLoRA on a single consumer GPU.
  - Start with: [Unsloth](https://github.com/unslothai/unsloth)
- [ ] **Preference tuning with DPO** · Advanced · Phase 8 · Not started
  - Build a small preference dataset and align a model with DPO; measure the change with an LLM judge.
  - Stretch: Compare DPO with supervised fine-tuning on the same data.
  - Start with: [Hugging Face smol course](https://github.com/huggingface/smol-course)
- [ ] **Train a tiny chat model end to end** · Advanced · Phase 8 · Not started
  - Go from raw text to a working chat model: tokenizer, pretraining, fine-tuning and a web UI.
  - Stretch: Write up cost, time and quality at each stage.
  - Start with: [nanochat](https://github.com/karpathy/nanochat)
- [ ] **Reproduce a paper result** · Advanced · Phase 8 · Not started
  - Pick a recent paper, reproduce one table or figure, and publish a blog post on what you learned.
  - Stretch: Open a pull request upstream if you find a bug.
  - Start with: [CS197 AI Research](https://www.cs197.seas.harvard.edu/)
- [ ] **Document understanding pipeline** · Advanced · Phase 8 · Not started
  - Extract tables and fields from invoices or PDFs with a vision-language model and measure accuracy per field.
  - Stretch: Handle handwritten notes and low-quality scans.
  - Start with: [Hugging Face LLM course](https://huggingface.co/learn/llm-course)

## Open-source projects worth reading

- [nanoGPT](https://github.com/karpathy/nanoGPT): Smallest readable GPT training code
- [nanochat](https://github.com/karpathy/nanochat): Full stack for a small ChatGPT-style model
- [llm.c](https://github.com/karpathy/llm.c): GPT-2 training in plain C and CUDA
- [minbpe](https://github.com/karpathy/minbpe): Minimal byte-pair encoding tokenizer
- [Anthropic quickstarts](https://github.com/anthropics/anthropic-quickstarts): Starter apps built on the Claude API
- [MCP servers](https://github.com/modelcontextprotocol/servers): Reference Model Context Protocol servers
- [LangGraph](https://github.com/langchain-ai/langgraph): Agent workflows as graphs
- [Transformers](https://github.com/huggingface/transformers): Hugging Face model library
- [llama.cpp](https://github.com/ggml-org/llama.cpp): Run open models locally on CPU and GPU
- [Ollama](https://github.com/ollama/ollama): Easiest way to run local models
- [Unsloth](https://github.com/unslothai/unsloth): Fast, low-memory fine-tuning
- [smol course](https://github.com/huggingface/smol-course): Hands-on course on aligning small models
- [Whisper](https://github.com/openai/whisper): Open speech recognition model
- [ML for Beginners](https://github.com/microsoft/ML-For-Beginners): Microsoft's 12-week classical ML curriculum
