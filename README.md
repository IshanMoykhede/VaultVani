# 🔐 VaultVani — Privacy-First Intelligent Document Vault

**VaultVani** is a privacy-focused document management platform that combines client-side encryption with locally executed AI-powered document search and question answering.

It allows users to securely upload, organize, and access PDF documents while using Retrieval-Augmented Generation (RAG) to ask natural-language questions about their documents.

Unlike conventional document platforms that process document contents entirely on remote servers, VaultVani performs PDF text extraction, embedding generation, semantic retrieval, and LLM inference directly in the browser.

---

## 🚀 Key Features

### 🔒 Secure Document Storage
- Client-side PDF encryption using AES-256-GCM.
- Password-based key derivation using PBKDF2-SHA256.
- 600,000 PBKDF2 iterations with SHA-256.
- Randomly generated 256-bit vault encryption key.
- Recovery-phrase-based vault key protection.
- Encrypted document and chunk storage in MongoDB.

### 📁 Document Management
- Secure PDF upload and download.
- Folder-based document organization.
- Authenticated document access.
- Document deletion with associated chunk cleanup.
- Browser-side PDF text extraction using PDF.js.

### 🧠 AI-Powered Document Intelligence
- Local text embeddings using `Xenova/all-MiniLM-L6-v2`.
- Semantic search across uploaded documents.
- Cosine-similarity-based retrieval.
- Keyword-assisted retrieval ranking.
- Context-aware question answering using RAG.
- Locally executed Llama 3.2 1B language model through WebLLM.

### 🔑 Vault Security and Recovery
- Separate vault encryption key.
- Password-derived and recovery-derived key wrapping.
- Password recovery while preserving the original vault key.
- In-memory vault key management.

---

## 🏗️ System Architecture

VaultVani follows a hybrid client-server architecture with browser-side encryption and AI processing.

The React application handles document processing, encryption, embeddings, semantic retrieval, and local LLM inference. The Express backend manages authentication and encrypted document persistence through MongoDB.

```mermaid
flowchart TD
    U["User"] --> FE["React + Vite Frontend"]

    FE --> AUTH["Authentication & Vault Unlock"]
    FE --> UPLOAD["PDF Upload Pipeline"]
    FE --> BROWSE["Document & Folder Management"]
    FE --> RAG["RAG Chat Interface"]

    AUTH --> API["Express REST API"]
    UPLOAD --> API
    BROWSE --> API

    API --> DB[("MongoDB")]

    UPLOAD --> PDF["PDF.js Text Extraction"]
    PDF --> CHUNK["Page-Based Chunking"]
    CHUNK --> EMBED["MiniLM Embeddings"]
    EMBED --> ENC["AES-GCM Chunk Encryption"]
    ENC --> API

    UPLOAD --> FILEENC["AES-GCM PDF Encryption"]
    FILEENC --> API

    RAG --> API
    API --> DB
    RAG --> QUERY["Query Embedding"]
    QUERY --> SEARCH["Cosine Similarity Retrieval"]
    SEARCH --> DECRYPT["Browser-Side Chunk Decryption"]
    DECRYPT --> LLM["Local Llama 3.2 via WebLLM"]
    LLM --> ANSWER["Context-Based Answer"]

    VAULT["Vault Key"] --> ENC
    VAULT --> FILEENC
    VAULT --> DECRYPT
```

### Architecture Components

| Component | Responsibility |
|---|---|
| React + Vite | User interface and application state |
| Express.js | Authentication and REST APIs |
| MongoDB | Persistent document, folder, user, and chunk storage |
| Web Crypto API | Password key derivation and AES-GCM encryption |
| PDF.js | PDF text extraction |
| Transformers.js | Browser-side text embeddings |
| WebLLM | Local language-model inference |
| Dexie / IndexedDB | Browser-side storage and model-related state |

---

## ⚙️ How VaultVani Works

### 1. Vault Creation and Unlocking

- A random 256-bit AES-GCM vault key is generated.
- The vault key is encrypted using a password-derived key.
- A recovery-phrase-derived key provides an additional recovery mechanism.
- The decrypted vault key is maintained in browser memory during the session.

### 2. Secure Document Upload

1. The user selects a PDF document.
2. PDF.js extracts text from the document.
3. Extracted text is organized into page-based chunks.
4. MiniLM generates embeddings for the chunks.
5. Chunk text is encrypted using AES-GCM.
6. The original PDF is encrypted using the vault key.
7. Encrypted PDFs, encrypted chunks, and embeddings are stored through the Express API in MongoDB.

### 3. Intelligent Document Retrieval

1. The user enters a natural-language question.
2. The browser generates a query embedding using MiniLM.
3. Cosine similarity compares the query against stored document embeddings.
4. Keyword matching provides an additional ranking boost.
5. The most relevant chunks are selected.
6. Selected chunks are decrypted in the browser.

### 4. Local AI Answer Generation

- Retrieved document content is provided as context to the local LLM.
- Llama 3.2 1B generates a response using the supplied document context.
- The answer is displayed in the RAG chat interface.

```mermaid
flowchart TD
    A["PDF Document"] --> B["PDF.js Extraction"]
    B --> C["Page-Based Chunking"]
    C --> D["MiniLM Embedding Generation"]
    D --> E["AES-GCM Encryption of Chunk Text"]
    E --> F[("MongoDB: Encrypted Text + Embeddings")]

    G["User Question"] --> H["Query Embedding"]
    H --> I["Cosine Similarity Search"]
    F --> I
    I --> J["Top Relevant Chunks"]
    J --> K["Browser-Side Decryption"]
    K --> L["Context Construction"]
    L --> M["Llama 3.2 WebLLM"]
    M --> N["Generated Answer"]
```

---

## 🛠️ Technology Stack

### Frontend
- React 19
- JavaScript
- Vite 7
- React Router 7
- Tailwind CSS
- Axios

### Backend
- Node.js
- Express.js 5
- MongoDB
- Mongoose 9
- JWT Authentication
- bcryptjs
- Nodemailer

### AI & Machine Learning
- Transformers.js (`@xenova/transformers`)
- Xenova/all-MiniLM-L6-v2
- WebLLM (`@mlc-ai/web-llm`)
- Llama 3.2 1B Instruct

### Security & Storage
- Web Crypto API
- AES-256-GCM
- PBKDF2-SHA256
- BIP39 Recovery Phrase
- MongoDB
- Dexie
- IndexedDB

### Document Processing
- PDF.js
- Browser-side PDF text extraction

---

## 🔐 Security Architecture

VaultVani implements browser-side encryption to reduce exposure of original document contents on the backend.

| Security Component | Implementation |
|---|---|
| Document encryption | AES-256-GCM |
| Chunk encryption | AES-256-GCM |
| Key derivation | PBKDF2-SHA256 |
| PBKDF2 iterations | 600,000 |
| Vault key size | 256 bits |
| AES-GCM IV | 12 bytes |
| Password hashing | bcryptjs |
| Authentication | JWT in HTTP-only cookies |
| Recovery | BIP39 recovery phrase |

**Privacy considerations:**

- Original PDF bytes are encrypted before being uploaded.
- Extracted chunk text is encrypted before storage.
- Vault keys are maintained in browser memory rather than persisted in plaintext.
- Embeddings and selected document metadata remain plaintext in MongoDB.
- Authentication and document synchronization require a backend connection.

VaultVani is privacy-focused, but it should not be described as a fully offline or zero-knowledge platform.

---

## 📂 Project Structure

```text
VaultVani/
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ProtectedRoutes.jsx
│   │   │   ├── SecurityRouteForUploadDocument.jsx
│   │   │   ├── VaultUnlockModal.jsx
│   │   │   └── ModelDownloader.jsx
│   │   │
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── SignUp.jsx
│   │   │   ├── SignIn.jsx
│   │   │   ├── ForgotPassword.jsx
│   │   │   ├── ResetPassword.jsx
│   │   │   ├── UploadDocument.jsx
│   │   │   ├── Browse.jsx
│   │   │   ├── Files.jsx
│   │   │   └── RAGDemo.jsx
│   │   │
│   │   ├── services/
│   │   │   ├── CryptoServices.js
│   │   │   ├── getVaultKey.js
│   │   │   └── db.js
│   │   │
│   │   └── utils/
│   │       ├── ragUtils.js
│   │       └── webllm.worker.js
│   │
│   └── package.json
│
├── server/
│   ├── config/
│   │   ├── mongoDb.js
│   │   └── nodemailer.js
│   │
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── file.controllers.js
│   │   ├── folder.controller.js
│   │   └── chunk.controller.js
│   │
│   ├── middleware/
│   │   ├── auth.middleware.js
│   │   └── multer.middleware.js
│   │
│   ├── models/
│   │   ├── user.model.js
│   │   ├── files.model.js
│   │   ├── folder.model.js
│   │   └── chunk.model.js
│   │
│   ├── router/
│   │   ├── auth.router.js
│   │   ├── files.router.js
│   │   ├── folder.router.js
│   │   └── chunk.router.js
│   │
│   ├── server.js
│   └── package.json
│
├── package.json
└── README.md
```

---

## 💻 Installation and Setup

### Prerequisites

- Node.js
- npm
- MongoDB Atlas or a local MongoDB instance
- SMTP credentials for email and OTP functionality
- A modern browser supporting Web Crypto API and Web Workers

### 1. Clone the repository

```bash
git clone https://github.com/IshanMoykhede/VaultVani.git
cd VaultVani
```

### 2. Install frontend dependencies

```bash
cd client
npm install
```

### 3. Install backend dependencies

```bash
cd ../server
npm install
```

### 4. Configure environment variables

Create `server/.env`:

```env
MONGO_URL=your_mongodb_connection_string
PORT=8000

BREVO_SMTP_HOST=your_smtp_host
BREVO_SMTP_PORT=your_smtp_port
BREVO_SMTP_USER=your_smtp_username
BREVO_SMTP_PASS=your_smtp_password

COMPANY_EMAIL=your_sender_email
JWT_SECRET=your_jwt_secret

MODE=Development
```

Create `client/.env`:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Never commit real credentials or secret keys to GitHub.

### 5. Start the backend

```bash
cd server
node server.js
```

### 6. Start the frontend

Open another terminal:

```bash
cd client
npm run dev
```

Open the local URL displayed by Vite in your browser.

**Note:** The frontend API URL and backend port must match. The example configuration uses port `8000`.

---

## ⚠️ Current Limitations

- The primary document extraction pipeline supports text-based PDFs; OCR is experimental.
- Chunking is page-based rather than fully adaptive.
- Semantic retrieval scans the authenticated user's stored chunks in the browser.
- Embeddings are stored as plaintext numerical arrays.
- Chat history is maintained in component memory and is not persistently stored.
- LLM responses are not streamed.
- Browser-side model downloads require an initial network connection and sufficient device resources.
- Authentication and document synchronization depend on the backend.

---

## 🔮 Future Improvements

- More advanced document chunking strategies.
- Improved OCR integration for scanned PDFs.
- Scalable vector retrieval.
- Persistent encrypted chat history.
- Streaming LLM responses.
- Structured document citations and source references.
- Improved browser-side processing performance.
- Comprehensive automated testing.
- Production deployment and security hardening.

---

## 📸 Application Screenshots

<!-- Add your actual application screenshots here -->

### Dashboard

![VaultVani Dashboard](docs/images/dashboard.png)

### Secure Document Management

![Document Management](docs/images/document-management.png)

### AI-Powered Document Chat

![RAG Chat](docs/images/rag-chat.png)

### Vault Security

![Vault Security](docs/images/vault-security.png)

---

## 🎯 Project Highlights

VaultVani demonstrates the integration of:

- Client-side cryptographic engineering.
- Secure document storage.
- Browser-based machine learning.
- Retrieval-Augmented Generation.
- Local LLM inference.
- Full-stack application development.
- Privacy-conscious system architecture.

**VaultVani — Your documents. Your keys. Your intelligence.** 🔐

---

*This project is developed as an exploration of privacy-focused document management and browser-based AI systems.*
