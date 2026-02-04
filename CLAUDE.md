# CLAUDE.md - AI Assistant Guide for Banana Slides

This document provides guidance for AI assistants working with the Banana Slides codebase.

## Project Overview

Banana Slides is an AI-powered PowerPoint presentation generator that creates professional presentations from various input formats. It follows a full-stack architecture with:

- **Frontend**: React 18 + TypeScript + Vite (port 3000)
- **Backend**: Flask 3.0 + SQLAlchemy REST API (port 5000)
- **AI Integration**: Google Gemini (primary), OpenAI, Vertex AI providers
- **Database**: SQLite with Alembic migrations

## Quick Commands

```bash
# Development
npm run dev              # Docker Compose (recommended)
npm run dev:backend      # Flask server only (localhost:5000)
npm run dev:frontend     # Vite dev server only (localhost:3000)

# Testing
npm run test:backend     # pytest backend tests
npm run test:frontend    # Vitest frontend tests
npm run test:e2e         # Playwright E2E tests
npm run quick-check      # Fast lint + build checks

# Linting
npm run lint             # Run all linters
npm run lint:backend     # flake8 backend
npm run lint:frontend    # ESLint frontend
```

## Project Structure

```
banana-slides/
├── backend/
│   ├── app.py                  # Flask app factory
│   ├── config.py               # Configuration classes
│   ├── controllers/            # API endpoint controllers
│   │   ├── project_controller.py    # Project CRUD
│   │   ├── page_controller.py       # Page operations
│   │   ├── material_controller.py   # Material management
│   │   ├── export_controller.py     # PPTX/PDF export
│   │   └── settings_controller.py   # Settings management
│   ├── models/                 # SQLAlchemy ORM models
│   │   ├── project.py          # Project model
│   │   ├── page.py             # Page/slide model
│   │   ├── task.py             # Async task tracking
│   │   └── settings.py         # Global settings
│   ├── services/               # Business logic
│   │   ├── ai_service.py       # Core AI generation
│   │   ├── task_manager.py     # Async task orchestration
│   │   ├── export_service.py   # PPTX/PDF export
│   │   ├── prompts.py          # AI prompt templates
│   │   └── ai_providers/       # Pluggable AI providers
│   │       ├── text/           # Text generation (genai, openai)
│   │       └── image/          # Image generation (genai, openai)
│   ├── utils/
│   │   ├── response.py         # Unified API response format
│   │   └── validators.py       # Input validation
│   ├── migrations/             # Alembic DB migrations
│   └── tests/                  # pytest tests
├── frontend/
│   ├── src/
│   │   ├── pages/              # React page components
│   │   ├── components/         # Reusable UI components
│   │   │   ├── shared/         # Common components (Modal, Input, Button)
│   │   │   ├── outline/        # Outline editor components
│   │   │   └── preview/        # Preview components
│   │   ├── store/              # Zustand state management
│   │   │   └── useProjectStore.ts  # Main project store
│   │   ├── api/                # Axios client and endpoints
│   │   ├── types/              # TypeScript definitions
│   │   └── utils/              # Helper functions
│   ├── vite.config.ts          # Vite + Vitest config
│   └── tailwind.config.js      # Tailwind with banana theme
├── docker-compose.yml          # Docker orchestration
├── pyproject.toml              # Python dependencies (uv)
└── package.json                # NPM scripts
```

## Architecture Patterns

### Backend Patterns

**Unified API Response Format** (`backend/utils/response.py`):
```python
# Success response
return success_response(data=result, message="Success")

# Error response
return error_response("ERROR_CODE", "Error message", status_code=400)

# Common helpers
return bad_request("Invalid input")
return not_found("Project")
return ai_service_error("Generation failed")
```

**Model to_dict Pattern**:
All models implement `to_dict()` for JSON serialization. Use consistent field naming:
- Backend uses `project_id`, `page_id`, `task_id`
- Frontend normalizes to `id` alias for convenience

**Async Task Pattern**:
Long-running operations (image generation, batch processing) use the Task model:
1. Create task with `PENDING` status
2. Return `task_id` to client
3. Client polls `/api/projects/{id}/tasks/{task_id}`
4. Task progresses: `PENDING` -> `PROCESSING` -> `COMPLETED|FAILED`

**Status State Machine**:
- Project: `DRAFT` -> `OUTLINE_GENERATED` -> `DESCRIPTIONS_GENERATED` -> `COMPLETED`
- Page: `DRAFT` -> `DESCRIPTION_GENERATED` -> `GENERATING` -> `COMPLETED|FAILED`

### Frontend Patterns

**State Management (Zustand)**:
```typescript
// Use the project store
const { currentProject, syncProject, generateImages } = useProjectStore();

// Optimistic updates with debounced API sync
updatePageLocal(pageId, { outline_content: newContent });
```

**API Client**:
- Base URL is empty (uses Vite proxy in dev, nginx in prod)
- 5-minute timeout for AI operations
- FormData auto-handling in interceptors

**TypeScript Patterns**:
- Define types in `src/types/index.ts`
- Use field aliases (e.g., `id?: string` alongside `page_id: string`)
- Support multiple response formats for backward compatibility

## Key Conventions

### Code Style

**Python (Backend)**:
- Follow PEP 8 with flake8 checks
- Use black for formatting (`uv run black .`)
- Docstrings for all public functions
- Type hints encouraged but not enforced
- Chinese comments are common in this codebase

**TypeScript (Frontend)**:
- Strict TypeScript with ESLint
- Use path aliases (`@/components`, `@/store`, etc.)
- Prefer functional components with hooks
- Tailwind CSS for styling (banana color theme)

### Database

- SQLite with WAL mode for concurrent access
- Use Alembic for schema migrations
- Migration naming: `XXX_description.py` (sequential numbers)
- Models define relationships with `back_populates`

### Testing

**Backend (pytest)**:
- Fixtures in `conftest.py` provide `app`, `client`, `db_session`
- Mock AI service with `mock_ai_service` fixture
- Use `assert_success_response()` and `assert_error_response()` helpers
- Tests run with in-memory SQLite

**Frontend (Vitest)**:
- Setup in `src/tests/setup.ts`
- Component tests use jsdom environment
- Store tests mock API calls

### Environment Configuration

Required environment variables (see `.env.example`):
- `GOOGLE_API_KEY` or `OPENAI_API_KEY` (based on provider)
- `AI_PROVIDER_FORMAT`: `gemini` | `openai` | `vertex`
- `TEXT_MODEL`: e.g., `gemini-3-flash-preview`
- `IMAGE_MODEL`: e.g., `gemini-3-pro-image-preview`

## Common Tasks

### Adding a New API Endpoint

1. Create/update controller in `backend/controllers/`
2. Register route in controller's blueprint
3. Use `success_response()` / `error_response()` for responses
4. Add corresponding function in `frontend/src/api/endpoints.ts`
5. Update TypeScript types if needed

### Adding a New Model

1. Create model file in `backend/models/`
2. Export from `backend/models/__init__.py`
3. Create Alembic migration: `cd backend && uv run alembic revision -m "description"`
4. Implement `to_dict()` method
5. Add relationships if needed

### Modifying AI Generation

- Text generation prompts: `backend/services/prompts.py`
- Provider implementations: `backend/services/ai_providers/`
- Main AI service: `backend/services/ai_service.py`
- Task orchestration: `backend/services/task_manager.py`

## Important Notes

1. **AI Provider Abstraction**: The codebase supports multiple AI providers. Check `AI_PROVIDER_FORMAT` to understand which SDK is in use.

2. **Async Tasks**: Image generation and batch operations are async. Always return `task_id` and support polling.

3. **File Paths**: Use `backend/config.py` constants for file paths. Uploads go to `PROJECT_ROOT/uploads/`.

4. **CORS**: Configured via `CORS_ORIGINS` env var. Default allows `localhost:3000`.

5. **Thinking Mode**: Recent commits indicate Gemini thinking mode is enabled by default for image generation.

6. **Output Language**: Supports `zh`, `en`, `ja`, `auto` via `OUTPUT_LANGUAGE` setting.

## CI/CD

- **PR Quick Check**: Linting + build verification (2-3 min)
- **Full Tests**: Complete pytest + Vitest suite
- **Nightly E2E**: Playwright tests on schedule
- **Docker Publish**: Image publishing workflow

Pre-commit hooks available via `npm run setup:hooks`.

## Debugging Tips

1. **Backend logs**: Check Flask console output or `instance/app.log`
2. **Frontend state**: Use React DevTools + Zustand DevTools
3. **API issues**: Check browser Network tab, verify proxy config
4. **AI failures**: Look for `AI_SERVICE_ERROR` responses, check API key validity
5. **Database issues**: SQLite file at `backend/instance/database.db`

## File Reference Quick Links

- Configuration: `backend/config.py`
- API Response Format: `backend/utils/response.py`
- Main Store: `frontend/src/store/useProjectStore.ts`
- Type Definitions: `frontend/src/types/index.ts`
- API Client: `frontend/src/api/client.ts`
- Test Fixtures: `backend/tests/conftest.py`
