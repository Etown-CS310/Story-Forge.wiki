<html><head></head><body><h1>StoryForge Project Structure</h1>
<pre><code>StoryForge/
│
├── .cursor/
│   └── rules
│
├── convex/
│   │
│   ├── _generated/
│   │   ├── api.d.ts
│   │   ├── api.js
│   │   ├── dataModel.d.ts
│   │   ├── server.d.ts
│   │   └── server.js
│   │
│   ├── queries/
│   │   ├── stories.ts
│   │   └── visualization.ts
│   │
│   ├── ai.ts
│   ├── auth.config.ts
│   ├── debug.ts
│   ├── image.ts
│   ├── myFunctions.ts
│   ├── README.md
│   ├── schema.ts
│   ├── suggestions.ts
│   ├── tsconfig.json
│   └── ui.ts
│
├── node_modules/
│
├── public/
│
├── src/
│   │
│   ├── components/
│   │   │
│   │   ├── ThemeToggle.tsx
│   │   └── ui/
│   │       │
│   │       ├── story/
│   │       │   ├── AIAssistant.tsx
│   │       │   ├── ImageUpload.tsx
│   │       │   ├── index.ts
│   │       │   ├── NewStoryCard.tsx
│   │       │   ├── SavedSuggestionsViewer.tsx
│   │       │   ├── SessionTile.tsx
│   │       │   ├── SessionView.tsx
│   │       │   ├── StoryDialog.tsx
│   │       │   ├── StoryDialogToolTip.tsx
│   │       │   ├── StoryEditor.tsx
│   │       │   ├── StoryGraphViewer.tsx
│   │       │   └── StoryRow.tsx
│   │       │
│   │       ├── button.tsx
│   │       ├── card.tsx
│   │       ├── dialog.tsx
│   │       ├── input.tsx
│   │       ├── scroll-area.tsx
│   │       ├── storyplay.tsx
│   │       ├── textarea.tsx
│   │       └── tooltip.tsx
│   │
│   ├── lib/
│   │   └── utils.ts
│   ├── App.tsx
│   ├── ConvexProviderWithAuthKit.tsx
│   ├── ErrorBoundary.tsx
│   ├── index.css
│   ├── main.tsx
│   └── vite-env.d.ts
│
├── .env.local
├── .env.local.example
├── .gitignore
├── .prettierignore
├── components.json
├── eslint.config.js
├── index.html
├── LICENSE
├── package-lock.json
├── package.json
├── prettier.config.mjs
├── README.md
├── tailwind.config.js
├── tsconfig.app.json
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
</code></pre>

<hr>
<h2>📁 Directory Overview</h2>

<h3><strong><code>/public</code></strong></h3>
<p>Static assets served directly (images, fonts, etc.)</p>

<h3><strong><code>/node_modules</code></strong></h3>
<p>NPM package dependencies (auto-generated)</p>

<h3><strong><code>/convex</code></strong></h3>
<p>Backend logic and database schema powered by Convex. Contains serverless functions, database queries, and authentication configuration.</p>
<ul>
<li><strong><code>_generated/</code></strong> - Auto-generated API types and definitions</li>
<li><strong><code>queries/</code></strong> - Database query functions for stories and visualizations</li>
<li><strong><code>ai.ts</code></strong> - Backend integration with AI services for generating or enhancing story content</li>
<li><strong><code>auth.config.ts</code></strong> - Authentication and authorization setup</li>
<li><strong><code>debug.ts</code></strong> - Utilities for debugging Convex functions and server behavior</li>
<li><strong><code>image.ts</code></strong> - Backend logic for image storage, retrieval, and processing
<li><strong><code>myFunctions.ts</code></strong> - Custom backend functions</li>
<li><strong><code>schema.ts</code></strong> - Database schema and table definitions</li>
<li><strong><code>suggestions.ts</code></strong> - Database storage of AI-powered story suggestions and content generation</li>
<li><strong><code>ui.ts</code></strong> - UI-related backend logic</li>
<li><strong><code>README.md</code></strong> - Backend documentation and development guidelines</li>
<li><strong><code>tsconfig.json</code></strong> - TypeScript configuration specific to Convex backend</li>
</ul>

<h3><strong><code>/src</code></strong></h3>
<p>Frontend React application source code built with TypeScript and Vite.</p>
<ul>
<li><strong><code>components/ui/</code></strong> - Reusable UI components library</li>
<li><strong><code>components/ui/story/</code></strong> - Story-specific React components (editor, viewer, cards)</li>
<li><strong><code>components/ThemeToggle.tsx</code></strong> - Theme switcher for light/dark mode</li>
<li><strong><code>lib/</code></strong> - Utility functions, helpers, and shared logic</li>
<li><strong><code>App.tsx</code></strong> - Main application component</li>
<li><strong><code>ConvexProviderWithAuthKit.tsx</code></strong> - Connects frontend authentication with Convex backend</li>
<li><strong><code>ErrorBoundary.tsx</code></strong> - Global error handler for React rendering issues</li>
<li><strong><code>index.css</code></strong> - Global styles and Tailwind CSS imports</li>
<li><strong><code>main.tsx</code></strong> - Application entry point</li>
<li><strong><code>vite-env.d.ts</code></strong> - TypeScript definitions for Vite environment variables</li>
</ul>

<h4><strong><code>/src/components/ui/</code></strong></h4>
<p>Frontend React application UI Components source code</p>
<ul>
  <li><strong><code>story/</code></strong> - Story-specific React components (editor, viewer, cards)</li>
  <li><strong><code>button.tsx</code></strong> - Reusable button component with variants and sizes</li>
  <li><strong><code>card.tsx</code></strong> - Card container component for content organization</li>
  <li><strong><code>dialog.tsx</code></strong> - Modal dialog component for overlays and popups</li>
  <li><strong><code>input.tsx</code></strong> - Text input field component with validation support</li>
  <li><strong><code>scroll-area.tsx</code></strong> - Scrollable container with custom scrollbar styling</li>
  <li><strong><code>storyplay.tsx</code></strong> - Story playback and interactive reading interface</li>
  <li><strong><code>textarea.tsx</code></strong> - Multi-line text input component with auto-resize</li>
  <li><strong><code>tooltip.tsx</code></strong> - Contextual tooltip component for hints and information</li>
</ul>

<h4><strong><code>/src/components/ui/story/</code></strong></h4>
<p>Frontend React application UI Story Components source code</p>
<ul>
  <li><strong><code>AIAssistant.tsx</code></strong> - AI-powered writing assistant interface with OpenAI integration</li>
  <li><strong><code>ImageUpload.tsx</code></strong> - Image upload and management component for story nodes</li>
  <li><strong><code>index.ts</code></strong> - Barrel export file for centralized story component imports</li>
  <li><strong><code>NewStoryCard.tsx</code></strong> - Interactive card for creating new story projects</li>
  <li><strong><code>SavedSuggestionsViewer.tsx</code></strong> - Component for viewing and managing saved AI suggestions</li>
  <li><strong><code>SessionTile.tsx</code></strong> - Compact tile displaying story session metadata and preview</li>
  <li><strong><code>SessionView.tsx</code></strong> - Full-page view for story editing sessions</li>
  <li><strong><code>StoryDialog.tsx</code></strong> - Modal dialog for editing story nodes and choices</li>
  <li><strong><code>StoryDialogToolTip.tsx</code></strong> - Specialized tooltip for story dialog interactions</li>
  <li><strong><code>StoryEditor.tsx</code></strong> - Main story editing interface with node management</li>
  <li><strong><code>StoryGraphViewer.tsx</code></strong> - Interactive graph visualization of story structure using Mermaid.js</li>
  <li><strong><code>StoryRow.tsx</code></strong> - List row component displaying story details and actions</li>
</ul>
<hr>

<h2>⚙️ Configuration Files</h2>

File | Purpose
-- | --
vite.config.ts | Vite build tool configuration
tsconfig.json | TypeScript compiler options
tsconfig.app.json, tsconfig.node.json | Scoped TypeScript configurations for frontend and Node/Convex code
package.json | Project dependencies and scripts
eslint.config.js | Code linting rules
prettier.config.mjs | Code formatting rules
components.json | shadcn/ui components configuration
.env.local | Environment variables (not in version control)
.env.local.example | Example of environment variable structure

<hr>
</body></html>