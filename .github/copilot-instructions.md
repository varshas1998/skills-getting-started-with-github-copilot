# AI Coding Agent Instructions for Mergington High School Activities API

## Project Overview

This is a **simple full-stack educational project** featuring a FastAPI backend with an in-memory database and a vanilla JavaScript frontend. It's designed to teach GitHub Copilot basics by managing high school extracurricular activities.

**Technology Stack:**
- Backend: FastAPI + Uvicorn
- Frontend: Vanilla JavaScript, HTML, CSS
- Data: In-memory dictionary (resets on server restart)

## Architecture

### Backend (`src/app.py`)
- **Single FastAPI application** with two main endpoints
- **In-memory data storage**: `activities` dict maps activity names to details (description, schedule, max_participants, participants list)
- **Stateless design**: No persistence layer—data is ephemeral
- **Static file serving**: Mounts `src/static/` directory at `/static` mount point

**Key Pattern:**
Activities use activity **name as identifier** (not ID). Students are identified by email. This design choice simplifies the tutorial but limits scalability.

### Frontend (`src/static/`)
- **Single-page app** (no build tool, loaded directly from `index.html`)
- **Two main UI sections**: activities list (read-only cards) and signup form
- **API communication**: Uses fetch API with `/activities` GET and `/activities/{activity_name}/signup` POST endpoints
- **Dynamic rendering**: Activities loaded from API at page load and populate both the cards section and dropdown

**Key Pattern:**
The signup form uses URL-encoded activity names in the API endpoint. Always use `encodeURIComponent()` when constructing URLs with activity names containing special characters.

## Critical Developer Workflows

### Running the Application
```bash
# From workspace root
pip install fastapi uvicorn
python src/app.py
```
Application runs on `http://localhost:8000` by default.

**Frontend access**: `/` redirects to `/static/index.html`  
**API docs**: Interactive Swagger UI at `/docs`, alternative at `/redoc`

### Testing the API
Use the built-in `/docs` endpoint (Swagger UI) to test endpoints directly, or use:
```bash
curl http://localhost:8000/activities
curl -X POST "http://localhost:8000/activities/Chess%20Club/signup?email=test@mergington.edu"
```

### Key Data Flows
1. **Page Load**: `app.js` → fetch `/activities` → populate activity cards + dropdown options
2. **User Signup**: Form submit → POST to `/activities/{activity_name}/signup?email=...` → update in-memory participants list → show success/error message

## Project-Specific Patterns & Conventions

### Activity Management
- **Activity name as primary key**: Changes to names require updates everywhere (frontend dropdown, API URLs, activities dict)
- **Participant validation is minimal**: The signup endpoint doesn't check if email already signed up or if activity is full—it just appends
- **Email format assumption**: The code assumes valid email format (no validation on backend)

### Frontend Conventions
- **Message visibility**: Success/error messages auto-hide after 5 seconds (`messageDiv.classList.add("hidden")`)
- **CSS hidden class**: Uses `.hidden` utility class, not display:none toggles
- **Loading state**: Initial text "Loading activities..." is replaced once API data arrives

### Data Model Constraints
- All data structures use simple Python dicts/lists (not SQLAlchemy models or dataclasses)
- No error handling for duplicate signups or capacity enforcement
- Schedule is a free-text string, not structured time data

## Important Implementation Details

### Adding New Features
- **New endpoints**: Follow the existing pattern—use FastAPI route decorators with parameter validation
- **Frontend updates**: Always call `fetchActivities()` to refresh the UI after backend changes that affect activity state
- **Static file changes**: Restart the server (static files are mounted at startup)

### Common Pitfalls
1. **URL encoding**: Activity names with spaces/special chars must be `encodeURIComponent()`-encoded in fetch URLs
2. **Data persistence**: Changes are lost on server restart—there's no database
3. **Participant duplicate**: Signup doesn't validate if student is already enrolled
4. **Capacity enforcement**: Max participants is stored but never enforced in the signup logic

## File Structure Reference
```
src/
  app.py                    # FastAPI application & in-memory data
  static/
    index.html              # Page structure
    app.js                  # API client & DOM manipulation
    styles.css              # UI styling
```

## Integration Points
- **Frontend↔Backend**: Fetch API communicates via JSON over HTTP
- **Static file serving**: FastAPI's StaticFiles middleware mounts the `static/` directory
- **No external services**: Self-contained, no API keys or third-party integrations required
