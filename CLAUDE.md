# 🔄 Project Awareness & Context
- **Always read `PLANNING.md`** at the start of a new conversation to understand the project's architecture, goals, style, and constraints.
- **Check `TASK.md`** before starting a new task. If the task isn’t listed, add it with a brief description and today's date.
- **Use consistent naming conventions, file structure, and architecture patterns** as described in `PLANNING.md`.
- **Use Maven/Gradle profiles** (for Spring Boot) and Angular environments for configuration management.

---

# 🧱 Code Structure & Modularity
- **Never create a file longer than 500 lines of code.** If a file approaches this limit, refactor by splitting it into modules or helper files.
- **Organize code into clearly separated modules**, grouped by feature or responsibility.  
  For backend services this looks like:
  - `controller/` – REST controllers (expose endpoints)  
  - `service/` – Business logic services  
  - `repository/` – MongoDB repositories (Spring Data)  
  - `model/` – Domain models / DTOs  
  - `config/` – Configuration classes (security, Mongo, etc.)  

  For Angular frontend:
  - `components/` – UI components  
  - `services/` – API calls & state management  
  - `models/` – TypeScript interfaces & DTOs  
  - `guards/` – Route guards and auth checks  

- **Use clear, consistent imports** (prefer relative imports within Angular; package imports for Java).  
- **Use Spring Boot configuration** (`application.yml`) and Angular environment files for environment variables.  

---

# 🧪 Testing & Reliability
- **Always create unit tests for new features**:
  - Backend: Use **JUnit 5** + **Mockito** for Spring Boot services and repositories.  
  - Frontend: Use **Jasmine + Karma** (default Angular test runner).  

- **After updating any logic**, check whether existing tests need to be updated. If so, do it.  
- **Tests should live in a `/tests` folder** mirroring the main app structure:
  - Backend: `src/test/java/...`  
  - Frontend: `src/app/.../*.spec.ts`  

  Include at least:
  - 1 test for expected use  
  - 1 edge case  
  - 1 failure case  

---

# ✅ Task Completion
- **Mark completed tasks in `TASK.md`** immediately after finishing them.  
- Add new sub-tasks or TODOs discovered during development to `TASK.md` under a “Discovered During Work” section.  

---

# 📎 Style & Conventions
- **Use Java (Spring Boot)** for backend and **Angular (TypeScript)** for frontend.  
- Backend:  
  - Follow **Google Java Style Guide**.  
  - Use DTOs with **Lombok** for boilerplate.  
  - Use layered architecture (Controller → Service → Repository).  
- Frontend:  
  - Follow Angular style guide.  
  - Use strongly typed interfaces.  
  - Consistent SCSS naming conventions.
  - Payload CMS add a folder that will be installed the payload app   

- **Database**: Use **MongoDB** with **Spring Data MongoDB**.  
- **Configuration**: Use `application.yml` profiles for dev, test, prod.  

- **Docstrings & Comments**:  
  - Backend: Javadoc for all classes/methods.  
  - Frontend: JSDoc-style comments for Angular services and complex components.  

---

# 📚 Documentation & Explainability
- **Update `README.md`** when new features are added, dependencies change, or setup steps are modified.  
- **Comment non-obvious code** and ensure everything is understandable to a mid-level developer.  
- When writing complex logic, **add an inline `// Reason:` comment** explaining the why, not just the what.  

---

# 🧠 AI Behavior Rules
- **Never assume missing context. Ask questions if uncertain.**  
- **Never hallucinate libraries or functions** – only use verified Java/Angular/MongoDB packages.  
- **Always confirm file paths and module names** exist before referencing them in code or tests.  
- **Never delete or overwrite existing code** unless explicitly instructed to or if part of a task from `TASK.md`.  
