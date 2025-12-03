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
<h3><strong><code>/convex</code></strong></h3>
<p>Backend logic and database schema powered by Convex. Contains serverless functions, database queries, and authentication configuration.</p>
<ul>
<li><strong><code>_generated/</code></strong> - Auto-generated API types and definitions</li>
<li><strong><code>queries/</code></strong> - Database query functions for stories and visualizations</li>
<li><strong><code>ai.ts</code></strong> - Backend integration with AI services for generating or enhancing story content</li>
<li><strong><code>auth.config.ts</code></strong> - Authentication and authorization setup</li>
<li><strong><code>debug.ts</code></strong> - Utilities for debugging Convex functions and server behavior</li>
<li><strong><code>myFunctions.ts</code></strong> - Custom backend functions</li>
<li><strong><code>schema.ts</code></strong> - Database schema and table definitions</li>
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
<h3><strong><code>/public</code></strong></h3>
<p>Static assets served directly (images, fonts, etc.)</p>
<h3><strong><code>/node_modules</code></strong></h3>
<p>NPM package dependencies (auto-generated)</p>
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