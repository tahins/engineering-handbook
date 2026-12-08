# System Architecture Principles

Core tenets guiding our system design and software maintenance.

### 1. Plain Text as Universal Format
Data stored in Markdown survives proprietary platform closures and retains full git history forever.

### 2. Client-First Performance
Editing must feel instant:
- Local optimistic updates with zero UI lag
- Background debounced Git commits
- Offline-resilient local storage fallback

### 3. Clean Separation of Layers
- View: Pure React with Tailwind design tokens
- State: Local reactive store
- Sync: Git REST APIs / isomorphic git
