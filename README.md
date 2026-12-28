# AI Engineering Notes 📚

A complete knowledge repository covering Python, Machine Learning, Deep Learning, Generative AI, LLMs, RAG, AI Agents, MLOps, and AI Engineering.

## 📂 Repository Structure

```text
AI-ENGINEERING-NOTES/
│
├── README.md
├── ROADMAP.md
├── REVISION-TRACKER.md
├── LEARNING-LOG.md
│
├── 01-PYTHON-PROGRAMMING/
│   ├── README.md
│   ├── 01-Python-Basics/
│   │   ├── introduction.md
│   │   ├── variables-and-data-types.md
│   │   ├── operators.md
│   │   ├── conditional-statements.md
│   │   ├── loops.md
│   │   ├── functions.md
│   │   ├── strings.md
│   │   ├── lists-tuples-sets.md
│   │   └── dictionaries.md
│   │
│   ├── 02-OOP/
│   │   ├── classes-and-objects.md
│   │   ├── inheritance.md
│   │   ├── polymorphism.md
│   │   ├── encapsulation.md
│   │   └── abstraction.md
│   │
│   ├── 03-Advanced-Python/
│   │   ├── decorators.md
│   │   ├── generators.md
│   │   ├── iterators.md
│   │   ├── lambda-functions.md
│   │   ├── exception-handling.md
│   │   ├── file-handling.md
│   │   ├── multithreading.md
│   │   └── multiprocessing.md
│   │
│   ├── 04-Python-Libraries/
│   │   ├── numpy.md
│   │   ├── pandas.md
│   │   ├── matplotlib.md
│   │   └── seaborn.md
│   │
│   └── 05-Python-Interview/
│       ├── basic-questions.md
│       ├── oops-questions.md
│       └── coding-questions.md
│
├── 02-MATHEMATICS-FOR-AI/
│   ├── README.md
│   ├── 01-Linear-Algebra/
│   │   ├── scalars-vectors-matrices.md
│   │   ├── matrix-operations.md
│   │   ├── matrix-multiplication.md
│   │   ├── eigenvalues-eigenvectors.md
│   │   └── dot-product.md
│   │
│   ├── 02-Calculus/
│   │   ├── derivatives.md
│   │   ├── partial-derivatives.md
│   │   ├── gradients.md
│   │   └── gradient-descent.md
│   │
│   ├── 03-Probability/
│   │   ├── probability-basics.md
│   │   ├── conditional-probability.md
│   │   ├── bayes-theorem.md
│   │   └── probability-distributions.md
│   │
│   └── 04-Statistics/
│       ├── mean-median-mode.md
│       ├── variance-standard-deviation.md
│       ├── hypothesis-testing.md
│       ├── correlation.md
│       └── covariance.md
│
├── 03-SQL-AND-DATABASES/
│   ├── README.md
│   ├── 01-SQL-Basics/
│   │   ├── select-queries.md
│   │   ├── where-groupby-orderby.md
│   │   ├── joins.md
│   │   ├── subqueries.md
│   │   ├── window-functions.md
│   │   └── cte.md
│   │
│   ├── 02-Database-Concepts/
│   │   ├── dbms-basics.md
│   │   ├── normalization.md
│   │   ├── indexing.md
│   │   └── transactions.md
│   │
│   └── 03-Vector-Databases/
│       ├── vector-database-basics.md
│       ├── embeddings-storage.md
│       ├── similarity-search.md
│       ├── faiss.md
│       ├── chroma.md
│       ├── pinecone.md
│       └── weaviate.md
│
├── 04-DATA-ENGINEERING/
│   ├── README.md
│   ├── data-collection.md
│   ├── data-cleaning.md
│   ├── data-preprocessing.md
│   ├── feature-engineering.md
│   ├── data-validation.md
│   ├── ETL-pipelines.md
│   ├── APIs-and-web-scraping.md
│   └── data-formats.md
│
├── 05-MACHINE-LEARNING/
│   ├── README.md
│   ├── 01-ML-Fundamentals/
│   │   ├── what-is-machine-learning.md
│   │   ├── types-of-machine-learning.md
│   │   ├── supervised-learning.md
│   │   ├── unsupervised-learning.md
│   │   └── reinforcement-learning.md
│   │
│   ├── 02-Supervised-Learning/
│   │   ├── linear-regression.md
│   │   ├── logistic-regression.md
│   │   ├── decision-trees.md
│   │   ├── random-forest.md
│   │   ├── support-vector-machines.md
│   │   ├── knn.md
│   │   ├── naive-bayes.md
│   │   └── xgboost.md
│   │
│   ├── 03-Unsupervised-Learning/
│   │   ├── kmeans-clustering.md
│   │   ├── hierarchical-clustering.md
│   │   ├── dbscan.md
│   │   └── pca.md
│   │
│   ├── 04-Model-Evaluation/
│   │   ├── confusion-matrix.md
│   │   ├── accuracy-precision-recall.md
│   │   ├── f1-score.md
│   │   ├── roc-auc.md
│   │   ├── cross-validation.md
│   │   └── overfitting-underfitting.md
│   │
│   └── 05-ML-Interview/
│       ├── ml-theory-questions.md
│       ├── algorithm-comparison.md
│       └── scenario-based-questions.md
│
├── 06-DEEP-LEARNING/
│   ├── README.md
│   ├── neural-network-fundamentals.md
│   ├── perceptron.md
│   ├── activation-functions.md
│   ├── loss-functions.md
│   ├── backpropagation.md
│   ├── optimizers.md
│   ├── cnn.md
│   ├── rnn.md
│   ├── lstm.md
│   ├── gru.md
│   ├── transformers.md
│   ├── pytorch.md
│   └── tensorflow.md
│
├── 07-NLP/
│   ├── README.md
│   ├── text-preprocessing.md
│   ├── tokenization.md
│   ├── stemming-and-lemmatization.md
│   ├── bag-of-words.md
│   ├── tf-idf.md
│   ├── word2vec.md
│   ├── word-embeddings.md
│   ├── attention-mechanism.md
│   └── transformer-architecture.md
│
├── 08-GENERATIVE-AI-AND-LLM/
│   ├── README.md
│   ├── 01-GenAI-Fundamentals/
│   │   ├── introduction-to-genai.md
│   │   ├── traditional-ai-vs-genai.md
│   │   ├── generative-models.md
│   │   └── genai-use-cases.md
│   │
│   ├── 02-LLM-Fundamentals/
│   │   ├── what-are-llms.md
│   │   ├── llm-architecture.md
│   │   ├── transformer-architecture.md
│   │   ├── pretraining.md
│   │   ├── fine-tuning.md
│   │   ├── instruction-tuning.md
│   │   ├── rlHF.md
│   │   ├── quantization.md
│   │   └── hallucinations.md
│   │
│   ├── 03-Prompt-Engineering/
│   │   ├── prompt-engineering-basics.md
│   │   ├── zero-shot-prompting.md
│   │   ├── few-shot-prompting.md
│   │   ├── chain-of-thought.md
│   │   ├── structured-output.md
│   │   └── prompt-templates.md
│   │
│   ├── 04-LLM-Providers/
│   │   ├── openai.md
│   │   ├── anthropic.md
│   │   ├── google-gemini.md
│   │   ├── meta-llama.md
│   │   └── open-source-llms.md
│   │
│   └── 05-LLM-Optimization/
│       ├── fine-tuning-strategies.md
│       ├── lora.md
│       ├── qlora.md
│       ├── model-quantization.md
│       └── inference-optimization.md
│
├── 09-RAG-RETRIEVAL-AUGMENTED-GENERATION/
│   ├── README.md
│   ├── 01-RAG-Fundamentals/
│   │   ├── introduction-to-rag.md
│   │   ├── rag-architecture.md
│   │   ├── rag-vs-fine-tuning.md
│   │   └── rag-workflow.md
│   │
│   ├── 02-Document-Processing/
│   │   ├── document-loaders.md
│   │   ├── pdf-processing.md
│   │   ├── text-splitting.md
│   │   ├── chunking-strategies.md
│   │   └── metadata-extraction.md
│   │
│   ├── 03-Embeddings/
│   │   ├── embedding-fundamentals.md
│   │   ├── embedding-models.md
│   │   └── similarity-metrics.md
│   │
│   ├── 04-Retrieval/
│   │   ├── vector-search.md
│   │   ├── keyword-search.md
│   │   ├── hybrid-search.md
│   │   ├── metadata-filtering.md
│   │   └── reranking.md
│   │
│   ├── 05-Advanced-RAG/
│   │   ├── advanced-rag.md
│   │   ├── query-transformation.md
│   │   ├── multi-query-retrieval.md
│   │   ├── contextual-retrieval.md
│   │   ├── parent-child-retrieval.md
│   │   └── graph-rag.md
│   │
│   └── 06-RAG-Evaluation/
│       ├── retrieval-evaluation.md
│       ├── answer-evaluation.md
│       ├── ragas.md
│       └── rag-troubleshooting.md
│
├── 10-AI-AGENTS-AND-AGENTIC-AI/
│   ├── README.md
│   ├── agent-fundamentals.md
│   ├── agent-architecture.md
│   ├── agent-vs-workflow.md
│   ├── tool-calling.md
│   ├── function-calling.md
│   ├── agent-memory.md
│   ├── planning-and-reasoning.md
│   ├── reflection.md
│   ├── multi-agent-systems.md
│   ├── agent-orchestration.md
│   ├── agent-evaluation.md
│   ├── agent-security.md
│   └── human-in-the-loop.md
│
├── 11-AI-FRAMEWORKS/
│   ├── README.md
│   ├── langchain/
│   │   ├── introduction.md
│   │   ├── chains.md
│   │   ├── retrievers.md
│   │   ├── tools.md
│   │   └── memory.md
│   │
│   ├── langgraph/
│   │   ├── introduction.md
│   │   ├── nodes-and-edges.md
│   │   ├── state-management.md
│   │   ├── persistence.md
│   │   └── human-in-the-loop.md
│   │
│   ├── llamaindex/
│   │   ├── introduction.md
│   │   └── data-connectors.md
│   │
│   └── huggingface/
│       ├── transformers.md
│       ├── datasets.md
│       └── model-hub.md
│
├── 12-API-AND-BACKEND-DEVELOPMENT/
│   ├── README.md
│   ├── rest-api.md
│   ├── http-methods.md
│   ├── fastapi-basics.md
│   ├── pydantic.md
│   ├── authentication.md
│   ├── async-programming.md
│   └── api-integration.md
│
├── 13-DEPLOYMENT-AND-CLOUD/
│   ├── README.md
│   ├── docker.md
│   ├── docker-compose.md
│   ├── kubernetes.md
│   ├── aws.md
│   ├── azure.md
│   ├── google-cloud.md
│   ├── model-serving.md
│   └── serverless-deployment.md
│
├── 14-MLOPS-AND-MONITORING/
│   ├── README.md
│   ├── mlflow.md
│   ├── experiment-tracking.md
│   ├── model-registry.md
│   ├── model-versioning.md
│   ├── ci-cd.md
│   ├── model-monitoring.md
│   ├── data-drift.md
│   ├── model-drift.md
│   └── llm-monitoring.md
│
├── 15-AI-SYSTEM-DESIGN/
│   ├── README.md
│   ├── system-design-fundamentals.md
│   ├── llm-system-design.md
│   ├── rag-system-design.md
│   ├── chatbot-architecture.md
│   ├── scalable-ai-systems.md
│   ├── caching.md
│   ├── latency-and-cost-optimization.md
│   └── security-and-guardrails.md
│
├── 16-AI-PROJECTS/
│   ├── README.md
│   ├── 01-Beginner-Projects/
│   │   ├── chatbot.md
│   │   ├── sentiment-analysis.md
│   │   └── text-summarizer.md
│   │
│   ├── 02-Intermediate-Projects/
│   │   ├── chat-with-pdf.md
│   │   ├── document-qa-rag.md
│   │   ├── semantic-search.md
│   │   └── knowledge-assistant.md
│   │
│   └── 03-Advanced-Projects/
│       ├── ai-research-agent.md
│       ├── multi-agent-system.md
│       ├── enterprise-rag.md
│       └── agentic-workflow.md
│
├── 17-INTERVIEW-PREPARATION/
│   ├── README.md
│   ├── python-interview-questions.md
│   ├── sql-interview-questions.md
│   ├── ml-interview-questions.md
│   ├── deep-learning-interview.md
│   ├── nlp-interview.md
│   ├── genai-interview.md
│   ├── llm-interview.md
│   ├── rag-interview.md
│   ├── agentic-ai-interview.md
│   ├── system-design-interview.md
│   └── scenario-based-questions.md
│
├── 18-CHEATSHEETS-AND-QUICK-REFERENCES/
│   ├── python-cheatsheet.md
│   ├── numpy-cheatsheet.md
│   ├── pandas-cheatsheet.md
│   ├── sql-cheatsheet.md
│   ├── ml-algorithms-cheatsheet.md
│   ├── deep-learning-cheatsheet.md
│   ├── prompt-engineering-cheatsheet.md
│   ├── langchain-cheatsheet.md
│   ├── langgraph-cheatsheet.md
│   └── git-github-cheatsheet.md
│
├── 19-RESEARCH-PAPERS-AND-RESOURCES/
│   ├── README.md
│   ├── important-research-papers.md
│   ├── useful-documentation.md
│   ├── ai-courses.md
│   ├── ai-tools.md
│   ├── ai-news-and-updates.md
│   └── youtube-channels.md
│
└── 20-TROUBLESHOOTING-AND-LEARNINGS/
    ├── README.md
    ├── python-errors.md
    ├── api-errors.md
    ├── llm-errors.md
    ├── rag-debugging.md
    ├── deployment-errors.md
    └── lessons-learned.md
```

## 📌 Quick Navigation

- [Python Programming](01-PYTHON-PROGRAMMING/README.md)
- [Mathematics for AI](02-MATHEMATICS-FOR-AI/README.md)
- [SQL and Databases](03-SQL-AND-DATABASES/README.md)
- [Data Engineering](04-DATA-ENGINEERING/README.md)
- [Machine Learning](05-MACHINE-LEARNING/README.md)
- [Deep Learning](06-DEEP-LEARNING/README.md)
- [NLP](07-NLP/README.md)
- [Generative AI and LLM](08-GENERATIVE-AI-AND-LLM/README.md)
- [RAG](09-RAG-RETRIEVAL-AUGMENTED-GENERATION/README.md)
- [AI Agents](10-AI-AGENTS-AND-AGENTIC-AI/README.md)
- [AI Frameworks](11-AI-FRAMEWORKS/README.md)
- [API and Backend Development](12-API-AND-BACKEND-DEVELOPMENT/README.md)
- [Deployment and Cloud](13-DEPLOYMENT-AND-CLOUD/README.md)
- [MLOps and Monitoring](14-MLOPS-AND-MONITORING/README.md)
- [AI System Design](15-AI-SYSTEM-DESIGN/README.md)
- [AI Projects](16-AI-PROJECTS/README.md)
- [Interview Preparation](17-INTERVIEW-PREPARATION/README.md)
- [Cheatsheets](18-CHEATSHEETS-AND-QUICK-REFERENCES/)
- [Research and Resources](19-RESEARCH-PAPERS-AND-RESOURCES/README.md)
- [Troubleshooting](20-TROUBLESHOOTING-AND-LEARNINGS/README.md)
