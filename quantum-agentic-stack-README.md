# Quantum Agentic Stack

This stack is designed to provide a fully integrated local environment for building advanced AI Agentic systems combined with Quantum Computing capabilities. It seamlessly integrates with the `n8n-io/self-hosted-ai-starter-kit` stack.

---

## 🚀 Included Services

### 1. `quantum-core`
Gate-based quantum service using:
- Qiskit
- PennyLane
- FastAPI

Runs on port **8090**

### 2. `quantum-anneal`
Quantum annealing service using:
- D-Wave Ocean SDK
- Amazon Braket SDK
- FastAPI

Runs on port **8091**

### 3. `embed-server`
Local embedding server using:
- `sentence-transformers`
- FastAPI

Runs on port **80**

### 4. `agent-hub`
Agent framework container with preinstalled:
- AutoGen
- CrewAI
- LangGraph
- LangChain
- Semantic-Router
- Transformers

Runs indefinitely (for use via n8n or internal agent control)

---

## 📦 How to Use

### Prerequisites
- Docker & Docker Compose installed
- n8n AI starter stack already running (recommended)

### Quick Start

```bash
# Unzip the stack
unzip quantum-agentic-stack.zip
cd quantum-agentic-stack

# Build and start all services
docker compose up -d --build
```

### Check Status

```bash
docker ps --format "{{.Names}} | {{.Status}} | {{.Ports}}"
```

---

## 🧠 Integrating with n8n

Each service exposes a REST API, which can be accessed via n8n's HTTP Request node.

Example: Call `quantum-core`

- URL: `http://quantum-core:8090/your-endpoint`
- Method: `POST` / `GET` depending on implementation

---

## 🔄 Networking

All containers are connected to a shared Docker network called `ai-net`, ensuring internal communication is seamless.

---

## 📁 File Structure

```
quantum-agentic-stack/
│
├── docker-compose.yml
├── quantum-core/
│   └── Dockerfile
├── quantum-anneal/
│   └── Dockerfile
├── embed-server/
│   └── Dockerfile
└── agent-hub/
    └── Dockerfile
```

---

## 🛠 Customization

- Add your own `app.py` files inside each service folder as needed.
- Use volumes to persist data or cache if desired.
- Extend the Dockerfiles to add additional libraries.

---

## 🤝 Credits

Built for seamless integration with local and automated AI agent workflows using open-source tools.