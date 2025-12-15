# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is **Session 3** of the AI Engineer Onramp (AIE02 cohort), focused on building and deploying a complete full-stack LLM application called "Santa's Magical Wish List." The project demonstrates frontend-to-backend integration patterns with separate deployments.

**Key Learning Objectives:**
- Connecting Next.js frontend to FastAPI backend
- Managing environment variables across separate services
- Deploying frontend and backend independently to Vercel
- CORS configuration for cross-origin communication
- Full-stack debugging and integration testing

## Architecture

This is a **dual-deployment full-stack application** with separate frontend and backend services:

```
Browser
  ↓
Frontend (Next.js 16 + React 19)
  ↓ HTTPS API calls via Next.js API routes
Backend (FastAPI + Python 3.12+)
  ↓ OpenAI API calls
GPT-4o-mini
```

**Project Structure:**
```
aie02_sess03/
├── app/
│   ├── backend-wish-list/      # FastAPI backend (Python)
│   │   ├── api/
│   │   │   └── index.py        # Main FastAPI app with /api/chat endpoint
│   │   ├── pyproject.toml      # Python dependencies (uv)
│   │   ├── requirements.txt    # Vercel deployment dependencies
│   │   ├── vercel.json         # Serverless function config
│   │   ├── .env.example        # Environment template
│   │   └── .env                # Local secrets (NEVER commit!)
│   │
│   └── frontend-wish-list/     # Next.js frontend (TypeScript)
│       ├── app/
│       │   ├── page.tsx        # Main UI component
│       │   ├── layout.tsx      # Root layout
│       │   └── api/            # Next.js API routes (proxy layer)
│       │       ├── santa-chat/route.ts      # Chat proxy to backend
│       │       ├── chat/single/route.ts     # Wish evaluation
│       │       └── evaluate/route.ts        # Alternative evaluation
│       ├── components/         # shadcn/ui components
│       ├── package.json        # Node dependencies
│       ├── next.config.ts      # Next.js configuration
│       └── .env.local          # Local environment vars (NEVER commit!)
│
├── README.md                   # Assignment instructions
├── CHEATSHEET.md              # Comprehensive reference guide
└── diagrams.md                # Architecture diagrams
```

## Critical Concepts

### Two Separate Deployments

**IMPORTANT:** The `app/` folder contains reference code for BOTH services. To deploy, you MUST copy each service to its own separate GitHub repository:

```bash
# Create two separate repositories on GitHub:
# 1. your-username/santa-backend
# 2. your-username/santa-frontend

# Copy backend to its own repo
git clone git@github.com:your-username/santa-backend.git
cd santa-backend
cp -r /path/to/aie02_sess03/app/backend-wish-list/* .
git add . && git commit -m "Initial backend" && git push

# Copy frontend to its own repo
git clone git@github.com:your-username/santa-frontend.git
cd santa-frontend
cp -r /path/to/aie02_sess03/app/frontend-wish-list/* .
git add . && git commit -m "Initial frontend" && git push
```

### Environment Variables Pattern

**Backend:**
- **Local:** `.env` file with `OPENAI_API_KEY=sk-...`
- **Production:** Vercel Dashboard → Environment Variables → `OPENAI_API_KEY`

**Frontend:**
- **Local:** `.env.local` file with `NEXT_PUBLIC_BACKEND_URL=http://localhost:8000`
- **Production:** Vercel Dashboard → Environment Variables → `NEXT_PUBLIC_BACKEND_URL=https://your-backend.vercel.app`

**Rules:**
- Never commit `.env` or `.env.local` files (they're gitignored)
- `NEXT_PUBLIC_` prefix required for client-side access in Next.js
- Always restart dev servers after changing environment files
- Remove trailing slashes from URLs to avoid double-slash bugs

### API Routes as Proxy Layer

Next.js API routes (`app/api/*/route.ts`) act as middleware between browser and FastAPI:

```typescript
// Browser → Next.js API Route → FastAPI Backend → OpenAI
// Example: /api/santa-chat/route.ts proxies to backend /api/chat
```

**Why proxy?**
- Securely manage backend URL via environment variables
- Add authentication/logging without exposing backend directly
- Transform requests/responses
- Provide debugging logs visible in Vercel function logs

## Common Development Commands

### Backend Development

```bash
# Navigate to backend
cd app/backend-wish-list

# Install dependencies (using uv - required for Python 3.12+)
uv sync

# Create .env file with your OpenAI API key
cp .env.example .env
# Edit .env and add: OPENAI_API_KEY=sk-your-actual-key

# Run backend server (localhost:8000)
uv run uvicorn api.index:app --reload --port 8000

# Alternative: Use standard Python venv
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
pip install -r requirements.txt
uvicorn api.index:app --reload --port 8000

# Test endpoints
curl http://localhost:8000                    # Health check
curl http://localhost:8000/docs               # Swagger UI
curl -X POST http://localhost:8000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello Santa!"}'
```

### Frontend Development

```bash
# Navigate to frontend
cd app/frontend-wish-list

# Install dependencies
npm install
# If peer dependency errors: npm install --legacy-peer-deps

# Create .env.local for local development
echo "NEXT_PUBLIC_BACKEND_URL=http://localhost:8000" > .env.local

# Run frontend dev server (localhost:3000)
npm run dev

# Build for production (test before deploying)
npm run build

# Run production build locally
npm run start
```

### Deployment Commands

**Backend Deployment:**
```bash
cd app/backend-wish-list

# Deploy to Vercel
vercel --prod

# CRITICAL: Add environment variable in Vercel Dashboard
# Project Settings → Environment Variables → Add:
#   OPENAI_API_KEY = sk-your-actual-key

# Test deployed backend
curl https://your-backend.vercel.app/
open https://your-backend.vercel.app/docs
```

**Frontend Deployment:**
```bash
cd app/frontend-wish-list

# Deploy to Vercel
vercel --prod

# CRITICAL: Add environment variable in Vercel Dashboard
# Project Settings → Environment Variables → Add:
#   NEXT_PUBLIC_BACKEND_URL = https://your-backend.vercel.app

# Test deployed frontend
open https://your-frontend.vercel.app
```

### Testing Workflow

**Local Integration Testing:**
```bash
# Terminal 1: Start backend
cd app/backend-wish-list
uv run uvicorn api.index:app --reload --port 8000

# Terminal 2: Start frontend
cd app/frontend-wish-list
npm run dev

# Browser: Test at http://localhost:3000
# 1. Submit a wish → verify NICE/NAUGHTY verdict appears
# 2. Send chat message → verify AI response from St. Nicholas
# 3. Check browser console for API call logs
# 4. Check Network tab in DevTools for request/response details
```

**Production Testing:**
```bash
# Test backend independently
curl https://your-backend.vercel.app/
curl https://your-backend.vercel.app/docs

# Test frontend
open https://your-frontend.vercel.app
# Submit wish, test chat, check browser console for errors

# Check Vercel logs
vercel logs [deployment-url]
```

## Key Files and Their Purpose

### Backend Files

**`api/index.py`** - FastAPI application entry point
- Health check endpoint: `GET /`
- Chat endpoint: `POST /api/chat` (accepts `{"message": "text"}`)
- CORS middleware configured for `allow_origins=["*"]`
- OpenAI GPT-4o-mini integration with St. Nicholas persona
- Error handling for missing API key or OpenAI failures

**`vercel.json`** - Serverless function configuration
- Routes all requests to `api/index.py`
- Enables Vercel serverless deployment

**`pyproject.toml`** - Python project metadata (uv format)
- Dependencies: fastapi, uvicorn, openai, python-dotenv
- Requires Python 3.12+

**`requirements.txt`** - Vercel deployment dependencies
- Duplicate of pyproject.toml dependencies
- Required for Vercel's Python runtime

### Frontend Files

**`app/page.tsx`** - Main UI component
- Wish list management with NICE/NAUGHTY verdicts
- Santa chat interface with message history
- Christmas spirit meter (0-100% based on wish count)
- Theme unlocking system (Classic, Snow, Aurora, Gingerbread)
- Animated snowflakes background

**`app/api/santa-chat/route.ts`** - Chat API proxy
- Receives chat messages from browser
- Forwards to backend `/api/chat` endpoint
- Reads `NEXT_PUBLIC_BACKEND_URL` from environment
- Handles errors and returns user-friendly messages
- Includes detailed console logging for debugging

**`app/api/chat/single/route.ts`** - Wish evaluation endpoint
- Used for evaluating wishes as NICE/NAUGHTY
- Accepts `{"message": "wish text", "character": "nicholas"}`

**`package.json`** - Node.js dependencies
- Next.js 16.0.7, React 19.2.1, React DOM 19.2.1
- shadcn/ui components (@radix-ui/*)
- Tailwind CSS 4.1.9
- TypeScript 5

**`next.config.ts`** - Next.js configuration
- Currently minimal (default config)

## Technology Stack

**Backend:**
- Python 3.12+
- FastAPI (web framework)
- uvicorn (ASGI server)
- OpenAI Python SDK
- python-dotenv (environment variables)
- Deployed as Vercel serverless functions

**Frontend:**
- Next.js 16.0.7 (React framework)
- React 19.2.1
- TypeScript 5
- Tailwind CSS 4.1.9
- shadcn/ui components (Radix UI primitives)
- Deployed as Vercel static site with API routes

**Development Tools:**
- uv (Python package manager)
- npm (Node.js package manager)
- Vercel CLI (deployment)
- Cursor IDE (AI-assisted development)

## Common Issues and Solutions

### Environment Variables Not Working
**Problem:** Frontend can't connect to backend, API calls fail
**Solution:**
- Verify `.env.local` exists in `app/frontend-wish-list/`
- Ensure variable starts with `NEXT_PUBLIC_` for client access
- Restart dev server after changing environment files: `Ctrl+C` then `npm run dev`
- In Vercel: Project Settings → Environment Variables → verify values
- Remove trailing slashes from backend URL

### CORS Errors
**Problem:** Browser console shows CORS policy errors
**Solution:**
- Verify `api/index.py` has CORS middleware: `allow_origins=["*"]`
- For production security, replace `["*"]` with specific frontend URL
- Check backend is running and accessible

### React Version Mismatch
**Problem:** npm warnings about peer dependency conflicts
**Solution:**
```bash
# Edit package.json - ensure both are same version:
"react": "19.2.1",
"react-dom": "19.2.1"

# Delete and reinstall
rm -rf node_modules package-lock.json
npm install --legacy-peer-deps
```

### Backend Not Starting
**Problem:** uvicorn command fails or backend doesn't respond
**Solution:**
- Check you're in correct directory: `cd app/backend-wish-list`
- Verify `.env` file exists with valid `OPENAI_API_KEY=sk-...`
- Ensure dependencies installed: `uv sync` or `pip install -r requirements.txt`
- Check port 8000 not in use: `lsof -i :8000` (kill with `kill -9 <PID>`)

### API Returns 500 Error
**Problem:** Backend returns internal server error
**Solution:**
- Check `.env` has `OPENAI_API_KEY` set (local)
- Check Vercel dashboard has `OPENAI_API_KEY` environment variable (production)
- Verify API key format starts with `sk-`
- Check OpenAI API rate limits or account status
- Review backend logs in terminal or Vercel function logs

### Chat Returns "Failed to communicate with Santa"
**Problem:** Frontend shows error message for all chat attempts
**Solution:**
- Verify backend is running (local: http://localhost:8000)
- Check `NEXT_PUBLIC_BACKEND_URL` is correct in `.env.local` (local) or Vercel dashboard (production)
- Remove trailing slashes from URL: `http://localhost:8000` not `http://localhost:8000/`
- Check browser console Network tab for actual error
- Verify CORS middleware is configured in backend

### Port Already in Use
**Problem:** Can't start dev server, port conflict
**Solution:**
```bash
# Kill process on port 3000 (frontend)
kill -9 $(lsof -ti tcp:3000)

# Kill process on port 8000 (backend)
kill -9 $(lsof -ti tcp:8000)
```

### Vercel Deployment Succeeds But App Doesn't Work
**Problem:** Deployment completes but application fails at runtime
**Solution:**
- Verify environment variables are set in Vercel dashboard (not just locally)
- Check Vercel function logs for errors: Deployments → [your deployment] → View Function Logs
- Ensure backend URL doesn't use `localhost` in production
- Test backend independently before testing frontend integration

## Debugging Tips

**Browser DevTools (Frontend):**
- Console tab: Check for API call logs, errors, warnings
- Network tab: See actual requests/responses, verify correct URLs
- Look for `[v0]` prefixed logs from API routes

**Terminal Logs (Backend):**
- FastAPI shows all requests and responses
- Check for OpenAI API errors
- Verify environment variables are loaded: check log output

**Vercel Function Logs:**
- Go to Vercel Dashboard → Deployments → [deployment] → View Function Logs
- See backend errors and console output
- Check cold start times and execution duration

**Common Debugging Commands:**
```bash
# Check if process is running
ps aux | grep uvicorn    # Backend
ps aux | grep next       # Frontend

# Test backend directly
curl -v http://localhost:8000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "test"}'

# Check environment variables are loaded
# In Python: print(os.getenv("OPENAI_API_KEY"))
# In Next.js API route: console.log(process.env.NEXT_PUBLIC_BACKEND_URL)
```

## Important Notes

1. **This is a learning project** - Focus on understanding integration patterns, not production-ready code
2. **Separate repositories required for deployment** - Never deploy from the course repo's `app/` folder
3. **Environment variables are critical** - 80% of integration issues stem from misconfigured env vars
4. **Test locally before deploying** - Always verify both services work together on localhost
5. **Backend must be deployed first** - Frontend needs backend URL for production deployment
6. **CORS allows all origins by default** - For production, restrict to specific frontend URL
7. **API routes are proxies, not the backend** - Next.js API routes forward requests to FastAPI
8. **Restart dev servers after .env changes** - Environment variables are loaded at startup
9. **Reference CHEATSHEET.md** - Comprehensive troubleshooting and detailed workflows
10. **Review README.md** - Complete assignment instructions and submission requirements
