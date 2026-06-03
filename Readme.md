# Roadly

**AI-native learning platform for software engineering.**

**AI-native платформа для навчання програмуванню.**

Roadly combines personalized learning paths, real coding in isolated workspaces, and mentor-style AI guidance inside the student's actual project.

Roadly поєднує персоналізовані навчальні траєкторії, реальне кодування в ізольованих workspace та mentor-style AI-супровід у межах реального проєкту студента.

---

## What Roadly Does / Що робить Roadly

- Builds adaptive roadmaps with theory, quizzes, and coding tasks.
  Формує адаптивні roadmap з теорією, квізами й coding tasks.
- Lets learners write, run, and test code in a full Web IDE or in VS Code.
  Дає змогу писати, запускати й перевіряти код у повному Web IDE або у VS Code.
- Provides an AI mentor that works with task context, files, and project state.
  Дає AI-ментора, який працює з контекстом задачі, файлами та актуальним станом проєкту.

## Why It Matters / Чому це важливо

- Most learning products teach theory without a real development environment.
  Більшість навчальних продуктів дає теорію без реального dev-середовища.
- Generic courses rarely adapt to a learner's target stack, goals, and current level.
  Типові курси рідко адаптуються під цільовий стек, цілі та поточний рівень користувача.
- Standalone AI chat can answer questions, but it is not the same as mentorship inside the project.
  Окремий AI-чат може відповідати на питання, але це не те саме, що менторство всередині проєкту.

## What Is Already in the Product / Що вже є в продукті

- Learning paths with progress tracking, mixed step types, and checkpoint logic.
  Дорожні карти з трекінгом прогресу, різними типами кроків і checkpoint-логікою.
- Web IDE with Monaco, terminal, file tree, test execution, and browser preview.
  Web IDE з Monaco, терміналом, файловим деревом, запуском тестів і browser preview.
- Blip, an AI mentor with tool-calling, code guidance, quality checks, and task-aware help.
  Blip, AI-ментор з tool-calling, підказками по коду, quality check і допомогою в межах конкретного task.
- Scaffold-based coding tasks for frameworks like NestJS and Next.js.
  Coding tasks на основі scaffold-підходу для фреймворків на кшталт NestJS і Next.js.
- RAG-backed knowledge layer for grounded generation and in-context support.
  RAG-шар для grounded generation і контекстної підтримки.
- VS Code extension for working with the same account, roadmap, and tasks locally.
  VS Code extension для локальної роботи з тим самим акаунтом, roadmap і задачами.

## Why the Architecture Is Different / Чим відрізняється архітектура

- Each learner works in a real containerized workspace instead of a simplified sandbox.
  Кожен студент працює в реальному контейнеризованому workspace, а не в спрощеному sandbox.
- The platform separates business API, AI orchestration, realtime flows, and container access into clear services.
  Платформа розділяє business API, AI-оркестрацію, realtime-потоки й доступ до контейнерів на окремі сервіси.
- The generation pipeline combines FastAPI, LangChain, queues, and pgvector-backed retrieval.
  Генераційний контур поєднує FastAPI, LangChain, черги та retrieval на базі pgvector.
- Scaffold rules are coordinated across Python generation, .NET runtime, container flows, and VS Code integration.
  Правила scaffold узгоджені між Python-генерацією, .NET-рантаймом, контейнерним контуром і VS Code-інтеграцією.
- The engineering baseline includes typed frontend, CQRS boundaries, IaC, and CI/CD across services.
  Базова інженерна архітектура включає typed frontend, CQRS-межі, IaC і CI/CD для сервісів.

## Platform Architecture / Архітектура платформи

```mermaid
flowchart TB
  User[User]
  Web[Web App]
  API[Backend API]
  AI[AI Service]
  Proxy[Container Bridge]
  Docker[Docker Workspace]

  User --> Web
  User --> VSCode[VS Code Extension]
  Web --> API
  Web --> AI
  Web --> Proxy
  VSCode --> API
  AI --> API
  API --> Docker
  Proxy --> Docker
```

Learning flow: a learner sets goals, Roadly builds a roadmap, coding tasks open inside the IDE, code runs in a containerized workspace, and Blip helps in the context of files and task requirements.

Навчальний потік: користувач задає цілі, Roadly будує roadmap, coding tasks відкриваються в IDE, код виконується в контейнеризованому workspace, а Blip допомагає в контексті файлів і вимог задачі.

## Stack / Стек

| Layer / Шар | Technologies / Технології |
|-------------|----------------------------|
| Frontend | TypeScript, React 19, Vite, Tailwind, Redux Toolkit / Zustand |
| Backend API | C# (.NET 9), PostgreSQL, Redis, RabbitMQ, Hangfire |
| AI Service | Python 3.12, FastAPI, LangChain, Celery, pgvector |
| Container Bridge | Go, WebSocket PTY, filesystem API, reverse proxy |
| Desktop | TypeScript, VS Code Extension API |
| Auth | AWS Cognito, JWT |
| Cloud | Microsoft Azure, Terraform, Docker, Azure Container Registry |

## Repository Ecosystem / Екосистема репозиторіїв

| Repository / Репозиторій | Role / Роль |
|--------------------------|-------------|
| react-ui | Frontend app, Web IDE, roadmap experience, mentor UI / Frontend-додаток, Web IDE, робота з roadmap, UI ментора |
| dotnet_core | Core business API, users, tasks, Docker sessions, realtime / Основний API, користувачі, задачі, Docker-сесії, realtime |
| python_service | AI agent, content generation, RAG, queues / AI-агент, генерація контенту, RAG, черги |
| docker-pty-proxy | Secure terminal, filesystem access, reverse proxy / Безпечний термінал, доступ до файлової системи, reverse proxy |
| vscode-extention | Desktop workflow for the same account and tasks / Desktop-досвід для тих самих задач і акаунта |
| infrastructure | Terraform, Azure topology, delivery infrastructure / Terraform, Azure-топологія, інфраструктура доставки |
| .github | Public organization profile and ecosystem entry point / Публічна вітрина організації та точка входу в екосистему |

## Current Status / Поточний стан

- Core services run as a local full stack and already have CI/CD foundations.
  Основні сервіси запускаються як локальний full stack і вже мають базовий CI/CD-контур.
- Web IDE runtime, preview, and file operations are under active development.
  Runtime Web IDE, preview і файлові операції активно розвиваються.
- Scaffold mode is expanding to support more frameworks and learning paths.
  Scaffold mode розширюється для підтримки нових фреймворків і навчальних сценаріїв.
- Infrastructure migration from DigitalOcean to Azure is defined through IaC.
  Міграція інфраструктури з DigitalOcean на Azure описана через IaC.

Detailed engineering documentation lives in the service repositories and infrastructure materials.

Детальна інженерна документація знаходиться в сервісних репозиторіях та інфраструктурних матеріалах.
