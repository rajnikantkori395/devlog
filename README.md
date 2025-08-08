// README.md

# DevLog

A modern Next.js application built with **TypeScript** and **Tailwind CSS**, designed to grow into a comprehensive developer blog and portfolio platform.

## ✅ Current Features

- ✅ Next.js 15 with App Router
- ✅ TypeScript for type safety
- ✅ Tailwind CSS for styling
- ✅ ESLint for code quality
- ✅ Responsive design ready
- ✅ Turbopack for fast development

## 🚀 Planned Features

- 🔄 Blog system with MDX support
- 🔄 Dark/Light theme toggle
- 🔄 Authentication system
- 🔄 Admin dashboard
- 🔄 Database integration (Prisma + PostgreSQL)
- 🔄 SEO optimization
- 🔄 Search functionality
- 🔄 Comments system
- 🔄 Newsletter subscription
- 🔄 Analytics integration

---

## 📁 Project Structure

```
devlog/
├── src/
│   ├── app/                      # App Router pages
│   │   ├── layout.tsx            # Root layout
│   │   ├── globals.css           # Global styles
│   │   ├── page.tsx              # Home page
│   │   ├── favicon.ico           # App icon
│   │   ├── blog/                 # Blog routes (future)
│   │   │   ├── page.tsx
│   │   │   └── [slug]/
│   │   │       └── page.tsx
│   │   ├── admin/                # Admin routes (future)
│   │   │   └── page.tsx
│   │   └── api/                  # API routes (future)
│   │       └── posts/
│   │           └── route.ts
│   ├── components/               # Reusable components
│   │   ├── ui/                   # UI components
│   │   │   ├── Button.tsx
│   │   │   ├── Card.tsx
│   │   │   └── ThemeToggle.tsx
│   │   ├── layout/               # Layout components
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   └── Sidebar.tsx
│   │   └── blog/                 # Blog-specific components
│   │       ├── PostCard.tsx
│   │       └── PostList.tsx
│   ├── lib/                      # Utility functions
│   │   ├── utils.ts
│   │   ├── auth.ts
│   │   └── db.ts
│   ├── types/                    # TypeScript types
│   │   └── index.ts
│   ├── styles/                   # Additional styles
│   │   └── components.css
│   └── content/                  # MDX content (future)
│       └── posts/
├── public/                       # Static assets
│   ├── images/
│   ├── icons/
│   └── fonts/
├── prisma/                       # Database schema (future)
│   └── schema.prisma
├── tests/                        # Test files
│   ├── unit/
│   └── integration/
├── docs/                         # Documentation
│   ├── api.md
│   └── deployment.md
├── package.json
├── tsconfig.json
├── eslint.config.mjs
├── next.config.ts
├── postcss.config.mjs
├── tailwind.config.ts
├── .env.example
├── .env.local
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone and Install
```bash
git clone <repository-url>
cd devlog
npm install
```

### 2. Environment Setup
```bash
cp .env.example .env.local
# Edit .env.local with your configuration
```

### 3. Run Development Server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

### 4. Build for Production
```bash
npm run build
npm start
```

---

## 🛠️ Available Scripts

- `npm run dev` - Start development server with Turbopack
- `npm run build` - Build the application for production
- `npm run start` - Start the production server
- `npm run lint` - Run ESLint to check code quality
- `npm run type-check` - Run TypeScript type checking
- `npm run test` - Run tests (when added)
- `npm run test:watch` - Run tests in watch mode
- `npm run db:generate` - Generate Prisma client (future)
- `npm run db:push` - Push schema to database (future)
- `npm run db:studio` - Open Prisma Studio (future)

---

## 📦 Dependencies

### Core Dependencies
- **Next.js 15.4.6** - React framework with App Router
- **React 19.1.0** - UI library
- **TypeScript** - Type safety and better DX

### Styling
- **Tailwind CSS 4** - Utility-first CSS framework
- **PostCSS** - CSS processing

### Development
- **ESLint** - Code linting and formatting
- **Turbopack** - Fast bundler for development

### Future Dependencies (planned)
- **@prisma/client** - Database ORM
- **@next/mdx** - MDX support
- **next-auth** - Authentication
- **@vercel/analytics** - Analytics
- **@tailwindcss/typography** - Typography plugin
- **@tailwindcss/forms** - Form styling
- **zod** - Schema validation
- **react-hook-form** - Form handling

---

## 🏗️ Development Guidelines

### Code Style
- Use TypeScript for all new files
- Follow ESLint rules
- Use meaningful component and variable names
- Write self-documenting code

### Component Structure
```tsx
// components/ui/Button.tsx
interface ButtonProps {
  children: React.ReactNode;
  variant?: 'primary' | 'secondary';
  size?: 'sm' | 'md' | 'lg';
  onClick?: () => void;
}

export function Button({ children, variant = 'primary', size = 'md', onClick }: ButtonProps) {
  return (
    <button 
      className={`btn btn-${variant} btn-${size}`}
      onClick={onClick}
    >
      {children}
    </button>
  );
}
```

### File Naming Conventions
- Components: PascalCase (`Button.tsx`)
- Pages: kebab-case (`blog-post.tsx`)
- Utilities: camelCase (`formatDate.ts`)
- Constants: UPPER_SNAKE_CASE (`API_ENDPOINTS.ts`)

### State Management
- Use React hooks for local state
- Consider Zustand for global state (when needed)
- Use React Query for server state (when added)

---

## 🗄️ Database Setup (Future)

### 1. Install Prisma
```bash
npm install prisma @prisma/client
npx prisma init
```

### 2. Configure Database
```env
# .env.local
DATABASE_URL="postgresql://username:password@localhost:5432/devlog"
```

### 3. Define Schema
```prisma
// prisma/schema.prisma
model Post {
  id        String   @id @default(cuid())
  title     String
  slug      String   @unique
  content   String
  published Boolean  @default(false)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

### 4. Generate and Push
```bash
npx prisma generate
npx prisma db push
```

---

## 🎨 Styling Guidelines

### Tailwind CSS Classes
- Use utility classes for styling
- Create custom components for repeated patterns
- Use CSS variables for theming

### Custom CSS
```css
/* styles/components.css */
@layer components {
  .btn {
    @apply px-4 py-2 rounded-md font-medium transition-colors;
  }
  
  .btn-primary {
    @apply bg-blue-600 text-white hover:bg-blue-700;
  }
}
```

### Dark Mode Support
```tsx
// components/ui/ThemeToggle.tsx
'use client';

import { useTheme } from 'next-themes';

export function ThemeToggle() {
  const { theme, setTheme } = useTheme();
  
  return (
    <button onClick={() => setTheme(theme === 'dark' ? 'light' : 'dark')}>
      {theme === 'dark' ? '🌙' : '☀️'}
    </button>
  );
}
```

---

## 🧪 Testing Strategy (Future)

### Unit Tests
```bash
npm install --save-dev jest @testing-library/react @testing-library/jest-dom
```

### Integration Tests
```bash
npm install --save-dev @playwright/test
```

### Test Structure
```
tests/
├── unit/
│   ├── components/
│   └── utils/
├── integration/
│   └── pages/
└── e2e/
    └── user-flows/
```

---

## 🚀 Deployment Options

### Vercel (Recommended)
```bash
npm install -g vercel
vercel
```

### Docker
```dockerfile
# Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

### Environment Variables
```env
# Production
NEXT_PUBLIC_API_URL=https://api.devlog.com
DATABASE_URL=postgresql://...
NEXTAUTH_SECRET=your-secret-key
NEXTAUTH_URL=https://devlog.com
```

---

## 📊 Performance Optimization

### Image Optimization
```tsx
import Image from 'next/image';

<Image
  src="/hero.jpg"
  alt="Hero image"
  width={1200}
  height={600}
  priority
  className="rounded-lg"
/>
```

### Code Splitting
```tsx
import dynamic from 'next/dynamic';

const HeavyComponent = dynamic(() => import('./HeavyComponent'), {
  loading: () => <p>Loading...</p>,
  ssr: false
});
```

### SEO Optimization
```tsx
import { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'DevLog - Developer Blog',
  description: 'A modern developer blog built with Next.js',
  openGraph: {
    title: 'DevLog',
    description: 'Developer blog and portfolio',
  },
};
```

---

## 🔧 Configuration Files

### Next.js Config
```ts
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  experimental: {
    turbo: {
      rules: {
        '*.svg': {
          loaders: ['@svgr/webpack'],
          as: '*.js',
        },
      },
    },
  },
  images: {
    domains: ['images.unsplash.com'],
  },
};

export default nextConfig;
```

### TypeScript Config
```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["dom", "dom.iterable", "es6"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

---

## 🧱 Development Roadmap

### Phase 1: Foundation ✅
- [x] Next.js setup with TypeScript
- [x] Tailwind CSS configuration
- [x] Basic layout structure
- [x] ESLint setup

### Phase 2: Core Features 🔄
- [ ] Blog system with MDX
- [ ] Dark/Light theme
- [ ] Responsive navigation
- [ ] SEO optimization

### Phase 3: Advanced Features 📋
- [ ] Authentication system
- [ ] Admin dashboard
- [ ] Database integration
- [ ] Search functionality

### Phase 4: Enhancement 📋
- [ ] Comments system
- [ ] Newsletter subscription
- [ ] Analytics integration
- [ ] Performance optimization

### Phase 5: Scale 📋
- [ ] CDN integration
- [ ] Caching strategies
- [ ] Monitoring and logging
- [ ] CI/CD pipeline

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Commit Message Convention
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code style changes
- `refactor:` Code refactoring
- `test:` Adding tests
- `chore:` Maintenance tasks

---

## 📚 Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [MDX Documentation](https://mdxjs.com)

---

## 📌 License

MIT © 2025 DevLog

---

## 🙏 Acknowledgments

- Next.js team for the amazing framework
- Vercel for hosting and deployment
- Tailwind CSS for the utility-first approach
- The open-source community for inspiration
