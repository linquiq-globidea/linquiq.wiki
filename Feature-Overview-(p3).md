# Phase 3 Feature Overview

Linquiq is a networking capture application designed for conferences and expos. It allows users to capture, organize, and query notes, files, photos, and voice recordings, synchronizing this content across devices using a privacy-first, on-device machine learning approach.

## Core Minimum Viable Product Features (MVP Features)

### MVP-1: Optical Character Recognition (OCR)

### MVP-2: Speech-to-Text
Users can record voice memos directly within the application. Using `@huggingface/transformers`, the app runs a local Whisper AI model (`whisper-tiny.en`) inside a browser Web Worker. This ensures absolute privacy by transcribing the audio directly on the user's hardware rather than sending it to a cloud API. Once transcribed, the text is automatically saved as a note and linked to the original audio file.

### MVP-3: Suggested Linking
When viewing a single file, the system acts as a smart assistant by automatically recommending other relevant, unlinked notes to connect together. This is powered entirely within the ArangoDB database using native vector cosine similarity (`bge-small` embeddings). The algorithm features a **Time-Decay Recency Bias**: files created within the last 30 minutes receive a 1.25x score multiplier, ensuring that newly captured data (like a freshly generated Whisper transcript) is instantly prioritized in the suggestions.

### MVP-4: Graph View for Closely-Connected Data

### MVP-5: AI-Empowered Search (Semantic and RAG)
The search bar dynamically adapts to user intent:
*   **Semantic Search:** Standard keywords and topic searches trigger a hybrid search, combining vector cosine similarity with standard text matching to find the most relevant files.
*   **GraphRAG (Question Answering):** If the user asks a direct question (e.g., "Why did we avoid cloud APIs?"), the system fetches a 1-hop knowledge subgraph of connected files from ArangoDB. This context is formatted and fed into a local 4-bit quantized language model (`SmolLM2-1.7B-Instruct`) running in a Web Worker, which streams back a plain-English answer with interactive source citations.

### MVP-6: Data Categories and Relationship Types
Linquiq moves beyond flat file storage by utilizing a Graph Database (ArangoDB) to structure data. 
*   **Categories:** Files are strictly typed (Linq, Document, Note, Recording, Image) for standardized UI rendering and filtering.
*   **Relationships:** Connections between files carry semantic meaning. Edges in the database include `CONTAINS` (for items inside a Linq folder), `TRANSCRIPT_OF` (linking text to audio), and `RELATED_TO` (user-created or suggested links).

---

## Architecture Summary

* **Frontend / Framework:** Built with React and Next.js. State is managed via Zustand (`useFileStore`), handling file caching, layout state, upload queues, and QA processes.
* **Authentication:** Powered by Clerk. It utilizes cookies for web sessions and JWT Bearer tokens for mobile app access.
* **Database:** ArangoDB serves as the core graph database. It stores metadata and embeddings in the `entries` collection and manages edge relationships in the `links` collection.
* **File Storage:** AWS S3 is used for raw object storage. The Next.js backend generates temporary presigned URLs for secure upload (PUT) and download/preview (GET) actions.
* **On-Device Machine Learning:** Heavy AI tasks are completely offloaded to Web Workers (`whisper.worker.ts` and `llm.worker.ts`). This keeps the main UI thread responsive, guarantees data privacy, and bypasses Vercel's serverless timeouts and memory limits.
