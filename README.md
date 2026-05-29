Description

This project is a cloud-native, AI-powered compliance auditing system built on Azure that analyzes YouTube videos for regulatory violations using multi-modal data (video, audio, and text).

The system ingests compliance documents (PDFs), converts them into embeddings, and stores them in a vector database (Azure AI Search). It then processes video content using Azure Video Indexer (OCR + Speech-to-Text) and performs Retrieval-Augmented Generation (RAG) using Azure OpenAI to generate structured compliance reports.

The entire workflow is orchestrated using LangGraph, exposed via FastAPI, and monitored using LangSmith + Azure Application Insights for production-grade observability.


Tech Stack
-Programming Language: Python
-Backend Framework: FastAPI
-LLM Frameworks: LangChain, LangGraph
-Cloud Platform: Microsoft Azure
-LLM & Embeddings: Azure OpenAI
-Vector Database: Azure AI Search
-Video Processing: Azure Video Indexer
-Storage: Azure Blob Storage
-Data Processing: PyPDFLoader, RecursiveCharacterTextSplitter
-Observability: LangSmith, OpenTelemetry, Azure Application Insights
-Other Tools: yt-dlp, Requests, Pydantic


🎥 YouTube Video Ingestion using yt-dlp
🧠 Multi-Modal Analysis (Transcript + OCR Text Extraction)
📄 PDF Compliance Document Processing & Chunking
🔍 Semantic Search using Vector Embeddings (RAG)
🤖 LLM-based Compliance Auditing with Structured JSON Output
🔄 LangGraph-based Workflow Orchestration
🌐 REST API with FastAPI (/audit endpoint)
📊 End-to-End Observability (LangSmith + Azure Monitor)
⚡ Production-Ready Error Handling & Logging