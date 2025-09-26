# Next.js Todo App

A modern, responsive todo application built with Next.js 15, TypeScript, and Tailwind CSS. This project is a Next.js adaptation of the original React todo app, maintaining all the same functionality while leveraging Next.js features.

## 🚀 Features

- ✅ Add, complete, and delete todos
- 📊 Real-time statistics (total, completed, remaining)
- 🎨 Beautiful UI with Tailwind CSS and custom design system
- 🌙 Dark mode support (via CSS variables)
- ♿ Accessible components using Radix UI primitives
- 📱 Fully responsive design
- ⚡ Built with Next.js 15 for optimal performance
- 🔧 TypeScript for type safety

## 🛠️ Technologies Used

### Core Framework
- **Next.js 15** - React framework with App Router
- **React 19** - UI library
- **TypeScript** - Type safety

### Styling & UI
- **Tailwind CSS** - Utility-first CSS framework
- **Radix UI** - Accessible component primitives
- **Lucide React** - Beautiful icons
- **Class Variance Authority** - Component variant management
- **clsx & tailwind-merge** - Conditional styling utilities

### Development Tools
- **ESLint** - Code linting
- **PostCSS** - CSS processing
- **Autoprefixer** - CSS vendor prefixing

## 📦 Installation

1. **Clone or navigate to the project directory:**
   ```bash
   cd nextjs-todo-app
   ```

2. **Install dependencies:**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   ```

4. **Open your browser and visit:**
   ```
   http://localhost:3000
   ```

## 🏗️ Project Structure

```
nextjs-todo-app/
├── src/
│   ├── app/
│   │   ├── globals.css          # Global styles with CSS variables
│   │   ├── layout.tsx           # Root layout component
│   │   └── page.tsx             # Home page with todo functionality
│   ├── components/
│   │   └── ui/                  # Reusable UI components
│   │       ├── button.tsx       # Button component with variants
│   │       ├── card.tsx         # Card components
│   │       ├── checkbox.tsx     # Checkbox component
│   │       └── input.tsx        # Input component
│   └── lib/
│       └── utils.ts             # Utility functions
├── public/                      # Static assets
├── next.config.js              # Next.js configuration
├── tailwind.config.js          # Tailwind CSS configuration
├── tsconfig.json               # TypeScript configuration
└── package.json                # Dependencies and scripts
```

## 🎨 Design System

The app uses a comprehensive design system with:

- **CSS Variables** for theming (light/dark mode support)
- **Consistent spacing** and typography
- **Accessible color palette** with proper contrast ratios
- **Responsive design** that works on all devices
- **Component variants** for different use cases

## 📝 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run typecheck` - Run TypeScript type checking

## 🔧 Configuration

### Tailwind CSS
The project uses a custom Tailwind configuration with:
- Custom color palette using CSS variables
- Extended border radius values
- Dark mode support

### TypeScript
Configured with strict mode and path aliases for clean imports.

### Next.js
Optimized for performance with:
- App Router for modern routing
- Optimized package imports for lucide-react

## 🚀 Deployment

This Next.js app can be deployed to various platforms:

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Deploy automatically

### Other Platforms
- **Netlify**: Use `npm run build` and deploy the `out` folder
- **Railway**: Connect your GitHub repository
- **DigitalOcean App Platform**: Use the GitHub integration

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Built with [Next.js](https://nextjs.org/)
- UI components inspired by [shadcn/ui](https://ui.shadcn.com/)
- Icons by [Lucide](https://lucide.dev/)
- Styled with [Tailwind CSS](https://tailwindcss.com/)

---

**Happy coding! ✨**