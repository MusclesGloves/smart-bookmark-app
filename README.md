# Smart Bookmark App

I built this to keep a private list of links in sync across browser tabs. Each account has its own bookmarks.

![Private bookmark form and saved links](docs/preview.png)

*Preview of the bookmark form and list using a fictional account and sample links.*

## Try it in two tabs

1. Sign in with Google and open the app in a second tab.
2. Save a title and URL in the first tab. The second tab should show the new link without a refresh.
3. Delete the link in the second tab and check that it disappears in the first.

Supabase Realtime handles the updates. PostgreSQL row-level security limits access to the signed-in user's records.
 
---

## ✨ Features

- 🔐 Google OAuth authentication (Supabase Auth)
- 🛡️ Row-Level Security (RLS) enforced at the database layer
- ⚡ Real-time sync across multiple tabs using Supabase Realtime
- 🧠 Optimistic UI updates for smoother user experience
- 🚫 Duplicate action protection (no double add/delete)
- 📋 Copy-to-clipboard functionality with fallback support
- 🔗 Explicit open bookmark action
- 🎯 Clean component and hook separation
- 🎨 Modern UI with Tailwind CSS

---

## 🏗️ Architecture Overview

This project follows a clean separation of concerns:

app/
page.tsx

components/
BookmarkForm.tsx
BookmarkList.tsx
BookmarkScreen.tsx
SignInCard.tsx

hooks/
useBookmarks.ts

lib/
supabase.ts

types/
bookmark.ts


### Key Design Decisions

- Business logic isolated inside `useBookmarks` hook
- UI components remain presentational
- Database filtering enforced via RLS (not frontend checks)
- Realtime handled via `postgres_changes` subscription
- DELETE events handled using primary key (`old.id`) to ensure reliable cross-tab sync

---

## 🔐 Authentication

- Supabase Auth with Google OAuth
- Session handled client-side
- Protected bookmarks via RLS policy:

user_id = auth.uid()


Only authenticated users can view and modify their own bookmarks.

---

## ⚡ Real-Time Synchronization

- Uses Supabase `postgres_changes`
- Subscribes to INSERT, UPDATE, DELETE events
- Cross-tab consistency maintained without manual refresh
- DELETE handled via primary key to avoid missing payload fields

Optional (recommended DB configuration):

ALTER TABLE public.bookmarks REPLICA IDENTITY FULL;


---

## 🧩 Challenges & How I Solved Them

- **Realtime DELETE events not reliably removable by `new` payload**
  - **Problem:** In realtime change payloads, DELETE events don't include `new` row data.
  - **Solution:** Used `payload.old.id` as the source of truth for removal and added a safe `refresh()` fallback for edge cases.

- **Ensuring user privacy beyond frontend checks**
  - **Problem:** Frontend-only filtering is insecure and easy to bypass.
  - **Solution:** Enabled **Row Level Security (RLS)** and enforced policies so users can only read/write rows where `user_id = auth.uid()`.

- **Preventing double-submit / race conditions in UI**
  - **Problem:** Rapid clicks could trigger duplicate inserts/deletes and inconsistent state.
  - **Solution:** Added loading/disabled states (`isAdding`, `deletingIds`) to ensure one operation completes before another starts.

- **OAuth redirect issues after deployment**
  - **Problem:** Auth redirects fail unless deployment URLs are whitelisted.
  - **Solution:** Added the Vercel deployment URL to Supabase + Google OAuth authorized redirect URLs.

---

## 🚀 Getting Started

### 1. Clone the Repository

git clone <your-repo-url>
cd smart-bookmark-app


### 2. Install Dependencies

npm install


### 3. Configure Environment Variables

Create a `.env.local` file:

NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key


### 4. Run Development Server

npm run dev


Open:

http://localhost:3000


---

## 🗄️ Database Schema

### Table: bookmarks

id uuid (primary key)
user_id uuid (references auth.users)
title text
url text
created_at timestamp


---

## 🛡️ Row-Level Security Policy

CREATE POLICY "Users can access their own bookmarks"
ON bookmarks
FOR ALL
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);


RLS ensures data isolation at the database layer.

---

## 🧠 UX Enhancements Implemented

- Optimistic delete behavior
- Add button loading state
- Per-item delete protection
- Clipboard success feedback
- Disabled states during mutations
- Clear empty-state messaging

---

## 📦 Production Considerations

- No duplicate realtime channels
- Cleanup on unmount
- Guard against double submissions
- Error banner handling
- Clean commit history with scoped messages

---

## 🛠 Tech Stack

- Next.js (App Router)
- TypeScript
- Supabase (Auth + Database + Realtime)
- Tailwind CSS
- Postgres (RLS enabled)

---

## 📌 Tradeoffs

- Client-side data fetching (no SSR required for this scope)
- Minimal dependency footprint
- Focused on correctness and realtime reliability over feature bloat

---

## 🚀 Deployment

[Open Smart Bookmark](https://smart-bookmark-app-one-beryl.vercel.app)

Build for production:

- npm run build
- npm start


---

Built as a technical assessment with Next.js and Supabase.
