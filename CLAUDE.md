# Project Overview & WAT Framework Guidelines

This project uses the **WAT (Workflows, Agents, Tools)** framework to build our application. Follow these rules to maintain strict separation between orchestration, reasoning, and deterministic execution.

## 🛠️ System Architecture (WAT)

### 1. Workflows (Orchestration)
*   All multi-step processes must be defined in `src/workflows/`.
*   Workflows manage state transitions and chain together agent decisions.
*   Keep workflows deterministic; do not embed raw AI prompts inside orchestration logic.

### 2. Agents (Reasoning)
*   Agent personalities and LLM prompts reside in `src/agents/`.
*   Agents must only process inputs and output structured data (JSON).
*   Agents have zero direct access to the file system or external APIs.

### 3. Tools (Capabilities)
*   All side-effects (disk I/O, API calls, database queries) happen in `src/tools/`.
*   Tools must be stateless, pure functions with strict TypeScript definitions.
*   Agents invoke tools; tools never invoke agents.

---

## 💻 Development Commands

### Setup & Installation
```bash
npm install
```

### Build & Run
```bash
npm run build
npm run start
```

### Testing
*   **Unit Tests:** `npm run test` (Run before committing)
*   **Integration Tests:** `npm run test:integration` (Validates WAT communication)

---

## 📜 Coding Standards & Style Guide

### TypeScript & Code Structure
*   Use TypeScript strictly; `any` is forbidden.
*   Export all Tool inputs/outputs as explicit interfaces.
*   Asynchronous operations must use `async/await` with `try/catch` blocks.

### Error Handling
*   Tools must return an explicit `{ success: false, error: string }` object instead of throwing unhandled exceptions to the Agent.

### File Restrictions (DO NOT MODIFY)
*   `config/secure/` - Contains sensitive credentials.
*   `package-lock.json` - Handled only via npm CLI.
