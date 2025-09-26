# Migration Notes: React (Vite) to Next.js

## Overview
This document outlines the migration from the original React todo app (using Vite) to a Next.js version, maintaining all the same functionality and dependencies.

## Technology Stack Comparison

| Aspect | React App (Original) | Next.js App (New) |
|--------|---------------------|-------------------|
| **Framework** | React 19 + Vite | React 19 + Next.js 15 |
| **Bundler** | Vite | Next.js (Webpack/Turbopack) |
| **Routing** | Single Page | App Router (file-based) |
| **Styling** | Tailwind CSS | Tailwind CSS |
| **UI Components** | Radix UI | Radix UI |
| **Icons** | Lucide React | Lucide React |
| **TypeScript** | ✅ | ✅ |
| **Development** | `npm run dev` | `npm run dev` |

## File Structure Changes

### React App Structure
```
react-todo-app/
├── src/
│   ├── App.tsx              # Main component
│   ├── main.tsx             # Entry point
│   ├── index.css            # Global styles
│   ├── components/ui/       # UI components
│   └── lib/utils.ts         # Utilities
├── index.html               # HTML template
├── vite.config.ts           # Vite config
└── package.json
```

### Next.js App Structure
```
nextjs-todo-app/
├── src/
│   ├── app/
│   │   ├── layout.tsx       # Root layout
│   │   ├── page.tsx         # Home page (was App.tsx)
│   │   └── globals.css      # Global styles (was index.css)
│   ├── components/ui/       # UI components (same)
│   └── lib/utils.ts         # Utilities (same)
├── next.config.js           # Next.js config
└── package.json
```

## Key Migration Changes

### 1. Entry Point Migration
**React (main.tsx):**
```tsx
import ReactDOM from "react-dom/client"
import App from "./App"
import "./index.css"

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
)
```

**Next.js (layout.tsx + page.tsx):**
```tsx
// layout.tsx - Root layout
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  )
}

// page.tsx - Main component (was App.tsx)
'use client'
export default function Home() {
  // Same todo logic as App.tsx
}
```

### 2. Configuration Changes

**React (vite.config.ts):**
```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: { '@': path.resolve(__dirname, './src') }
  }
})
```

**Next.js (next.config.js):**
```js
const nextConfig = {
  experimental: {
    optimizePackageImports: ['lucide-react']
  }
}
module.exports = nextConfig
```

### 3. Package.json Scripts

**React:**
```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

**Next.js:**
```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build", 
    "start": "next start"
  }
}
```

## Dependencies Maintained

All core dependencies remain the same:
- ✅ `@radix-ui/react-checkbox`
- ✅ `@radix-ui/react-slot`
- ✅ `class-variance-authority`
- ✅ `clsx`
- ✅ `lucide-react`
- ✅ `react` & `react-dom`
- ✅ `tailwind-merge`
- ✅ `tailwindcss`
- ✅ `typescript`

## New Dependencies Added

Next.js specific:
- `next` - The Next.js framework
- `@next/eslint-config-next` - Next.js ESLint config
- `eslint-config-next` - Additional ESLint rules

## Functionality Preserved

All original features work identically:
- ✅ Add todos
- ✅ Toggle completion status
- ✅ Delete todos
- ✅ Real-time statistics
- ✅ Keyboard shortcuts (Enter to add)
- ✅ Responsive design
- ✅ Accessible UI components
- ✅ Dark mode support

## Benefits of Next.js Migration

1. **Performance**: Automatic optimizations and code splitting
2. **SEO**: Server-side rendering capabilities
3. **Routing**: Built-in file-based routing for future expansion
4. **API Routes**: Can add backend functionality easily
5. **Deployment**: Optimized for Vercel and other platforms
6. **Developer Experience**: Enhanced debugging and development tools

## Future Enhancements Possible

With Next.js, you can now easily add:
- Server-side rendering for better SEO
- API routes for data persistence
- Multiple pages and navigation
- Static site generation
- Image optimization
- Internationalization

## Migration Checklist

- [x] Project structure converted to Next.js App Router
- [x] All UI components migrated
- [x] Styling system preserved (Tailwind + CSS variables)
- [x] TypeScript configuration updated
- [x] All dependencies maintained
- [x] Functionality tested and verified
- [x] Documentation updated
- [x] Development scripts configured