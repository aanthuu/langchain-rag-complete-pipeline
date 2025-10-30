# 🧩 LangChain Concepts — Summary

## 🧠 Overview
LangChain is a modular framework for building powerful **LLM-based applications** such as chatbots, RAG systems, and AI agents.  
It provides tools to **connect language models with external data, APIs, and logic**, making it easier to build context-aware AI applications.

---

## ⚙️ Core LangChain Packages

| Package | Purpose |
|----------|----------|
| **langchain** | The main high-level framework that connects all LangChain modules together (chains, agents, memory, etc.). |
| **langchain-core** | Contains the foundational building blocks such as `Document`, `BaseMessage`, and utility interfaces that define how data flows inside LangChain. |
| **langchain-community** | A collection of integrations built by the community — includes document loaders (PDF, text, CSV, etc.), API connectors, and other utilities. |
| **langchain-text-splitters** | A separate package responsible for splitting large texts or documents into smaller, context-preserving chunks for better retrieval and embedding. |

---

## 📄 Document Concept
A **Document** represents a piece of text combined with its **metadata** (like filename, source, or page number).  
LangChain processes all kinds of data — text, PDFs, or web content — by converting them into these standardized `Document` objects.  
This allows downstream tasks like **embedding**, **retrieval**, or **summarization** to work uniformly across different sources.

---

## 📚 Document Loaders
**Document loaders** extract data from files or APIs and convert them into `Document` objects.  

**Common types include:**
- **TextLoader / DirectoryLoader** → For reading `.txt` files from folders.  
- **PyPDFLoader / PyMuPDFLoader** → For extracting text from PDF pages.  

Each PDF page is treated as a **separate document**, enabling fine-grained search and retrieval.

---

## 🔍 glob Pattern
The **glob** pattern is used to locate multiple files (e.g., all `.txt` or `.pdf` files) inside directories, including subfolders.  
Example: `**/*.pdf` searches for all PDF files recursively.

---

## ✂️ Text Splitting
Before feeding text into a language model or storing embeddings, large documents must be **split into smaller chunks**.  
`RecursiveCharacterTextSplitter` divides text intelligently while preserving context.

**Key Parameters:**
- `chunk_size` → Maximum text size per chunk  
- `chunk_overlap` → Overlap between consecutive chunks for context retention  

This ensures long documents remain searchable and meaningful during retrieval.

---

## 🧰 Metadata
Each `Document` can include metadata such as:
- `source_file` → Name of the document file  
- `file_type` → Type of file (e.g., pdf, txt)  
- `page_number` → For multi-page documents  

Metadata helps trace back retrieved information to its original source.

---

## 📁 PDF Processing Workflow
1. Scan directories for PDF files using `pathlib` and `glob`.  
2. Load each PDF using `PyPDFLoader` — each page becomes an individual `Document`.  
3. Add metadata like filename and file type.  
4. Combine all loaded documents for further processing (splitting, embedding, etc.).

---

## ⚙️ Environment & Tools

- **pathlib** → Simplifies directory and file path handling.  
- **os** → Used for basic file system operations.  
- **uv / pip** → Manage project dependencies and virtual environments.  
- **Jupyter / VS Code Kernel** → Provides an interactive notebook environment for LangChain experimentation.

---

## 🚀 What You Can Do After This Phase
After learning these concepts, you can:
- Load and manage text or PDF data efficiently.  
- Structure unorganized data into standardized LangChain `Document` objects.  
- Split large documents into context-rich chunks for embeddings.  
- Build the foundation for a **RAG (Retrieval-Augmented Generation)** system.  

---

💡 *This marks the completion of Phase 1 — Document Loading and Preprocessing in LangChain.*



