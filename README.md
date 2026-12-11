# LangBot

A language-agnostic AI chatbot: a React chat UI backed by a Spring Boot API that talks to **Groq** for fast LLM inference, with users, conversations, and messages persisted in PostgreSQL.

## Features

- Chat interface with conversation history
- User authentication and profile page
- Conversations and messages stored per user
- Groq-powered responses (`llama-3.3-70b-versatile`)
- CORS-configured REST API
- Docker/Railway-ready backend

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React (Create React App), Tailwind CSS, Axios |
| Backend | Spring Boot 3.1.5, Java 17, Spring Web, Spring Data JPA |
| Database | PostgreSQL |
| LLM | Groq (OpenAI-compatible chat completions API) |

## Project structure

```
backend/
  src/main/java/com/chatbot/
    ChatbotApplication.java
    controller/SimpleController.java
    service/GroqService.java
    model/User.java, Conversation.java, Message.java
    repository/...
    config/CorsConfig.java
frontend/
  src/
    App.jsx, pages/ChatPage.jsx, pages/AuthPage.jsx, pages/ProfilePage.jsx
    services/api.js, hooks/useAuth.js
```

## Getting started

### Backend

Requirements: Java 17+, Maven, PostgreSQL.

```bash
cd backend
export GROQ_API_KEY=your_key_here
./mvnw spring-boot:run      # http://localhost:8080
```

Configuration lives in `backend/src/main/resources/application.yml`:

| Setting | Purpose |
|---|---|
| `spring.datasource.*` | PostgreSQL connection |
| `llm.api-key` | Groq API key (`GROQ_API_KEY` env var) |
| `llm.model` | Groq model id |
| `server.port` | API port (8080) |

### Frontend

```bash
cd frontend
npm install
npm start                  # http://localhost:3000
```

The API base URL is set in `frontend/src/services/api.js` (currently the Railway production URL). Change it to `http://localhost:8080/api` when running the backend locally.

## Deployment

The backend includes `railway.json` for Railway (Nixpacks build, `java -jar target/langbot-1.0.0.jar`).

## Security notes

- Database credentials are currently committed in `application.yml`. Move them to environment variables and **rotate them**, since they are in the Git history.
- Keep `GROQ_API_KEY` in the environment, never in code.

## License

Private project. All rights reserved.
