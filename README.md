# 🧠 WebMind – AI Research Assistant

WebMind is a full-stack AI research platform. Ask any question and it searches
real websites, analyzes the sources, compares their findings, and produces a
structured report with clickable citations.

**No fake citations.** Every reference comes from a real search result, and any
claim that cites a source that wasn't actually retrieved is rejected by the
server. If the search API is unavailable, WebMind says so instead of guessing.

## ✨ Features
- Multi-source web research with real, clickable citations
- Findings labeled as verified, likely, or uncertain
- Conflict detection and source comparison tables
- Save, bookmark, and remove sources
- Professional research reports with PDF export
- Follow-up questions, keyword extraction, and auto-categorization
- Personal workspace: projects, history, favorites, search and filters
- Light/dark themes and a fully responsive UI

## 🛠 Tech Stack
| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend | Node.js, Express |
| Database & Auth | Supabase (PostgreSQL + Auth, Row Level Security) |
| AI | Google Gemini API |
| Web Search | Tavily Search API |

## 🚧 Status
In active development. Backend foundation and database schema are done;
auth, research pipeline, and UI are being built step by step.

## 🚀 Getting Started
1. Create a Supabase project and run `supabase/schema.sql` in the SQL Editor.
2. Copy `.env.example` to `.env` and add your keys.
3. `cd server && npm install && npm run dev`
   
