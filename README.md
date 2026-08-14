# RAG Optimization Context

RAG systems can suffer from latency issues due to several factors, including:

- Size of embeddings
- Complexity of retrieval operations
- Underlying algorithm used
- Computational demands of large-scale vector similarity searches

Optimizing RAG systems is crucial for deploying or using them internally. This involves reducing the memory footprint and computational load to deliver faster retrieval and inference without compromising accuracy.

The goal of this project is to learn techniques that balance speed and accuracy, making RAG systems more practical and useful.

## Step 1: Dataset preparation

To build an RAG system, preparation of a dataset is necessary.
For this tutorial, the SQuAD dataset (Stanford Question Answering Dataset) will be used, which includes:

- Questions
- Contexts
- Answers

Only the contexts will be gathered, embedded, and stored in the vector database as the context serves as the "knowledge base" from which answers can be fetched.

## Step 2: Embed dataset

The next step is to create an `EmbedData` class that handles the loading of an embedding model and generates embeddings for a dataset. The `EmbedData` class should have the following attributes:

- A way to load an embedding model
- Methods to batch-process the dataset for efficient embedding generation
- Storage for generated embeddings

A method named `__init__` will be added to the class, which defines these instance-level attributes.

## Step 3: Vector database

Now that we have embedded our dataset, we can define a vector database and dump our embeddings in it.

- start a Docker container for Qdrant
- define vector database class `QdrantVDB` that will interact with a Qdrant vector database for storing and managing.

## Step 4: Retriever class

The Retriever the class will encapsulate the logic for searching the vector database using a query (of string type). It will integrate the embedding model and our vector database to retrieve the most relevant results for a given query.

## Step 5: RAG class

The RAG class is the final step in combining the components of a Retrieval-Augmented Generation system.
It will integrate the retriever and a language model (LLM) to generate responses based on retrieved-context and user queries.
Thus, in order to do that, we must run an LLM locally, for which we shall use Ollama.
