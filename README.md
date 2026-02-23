# 🧠 SimpleMemLite — Lightweight Memory Agent System

A minimal, dependency-light memory agent built with Python that uses TF-IDF vectorization and cosine similarity for intelligent memory storage and retrieval.

## 🎯 Overview

SimpleMemLite implements a lightweight memory system for AI agents that can extract important signals from text and decide what to store in memory using regex-based entity recognition and basic heuristic rules.

## ✨ Key Features

- **TF-IDF Memory Retrieval** — Uses scikit-learn's TfidfVectorizer for semantic memory search
- - **Cosine Similarity Matching** — Finds relevant memories based on vector similarity
  - - **Named Entity Extraction** — Regex-based entity recognition for important signals
    - - **Dependency-Light** — Minimal requirements: numpy, scikit-learn
      - - **Dataclass Architecture** — Clean, typed Python dataclasses for memory structures
       
        - ## 🛠️ Tech Stack
       
        - - **Language**: Python
          - - **Vectorization**: TF-IDF (scikit-learn)
            - - **Similarity**: Cosine Similarity
              - - **Data Structures**: Python Dataclasses
                - - **Environment**: Jupyter Notebook
                 
                  - ## 🚀 Getting Started
                 
                  - ```bash
                    pip install numpy scikit-learn
                    ```

                    Open `memoryAgents.ipynb` in Jupyter Notebook or Google Colab and run all cells.

                    ## 📄 License

                    This project is open source and available for educational purposes.
