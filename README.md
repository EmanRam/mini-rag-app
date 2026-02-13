# mini-rag 

A lightweight Retrieval-Augmented Generation (RAG) application that retrieves relevant document context using vector embeddings and generates accurate, grounded responses with an LLM.

## Requirements

### Install the required packages

```bash
$ pip install -r requirements.txt
```

### Setup the environment variables

```bash
$ cp .env.example .env
```

## Run Docker Compose Services
```bash
$ cd docker
$ cp .env.example .env
```

- update `.env` with your credentials

## Run the FastAPI server

```bash
$ uvicorn main:app --reload --host 0.0.0.0 --port 5000
```
