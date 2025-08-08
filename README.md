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

## 🔐 Environment Variables

### Environment Files Structure
```
devlog/
├── .env.example          # Template with all required variables
├── .env.local            # Local development (git ignored)
├── .env.development      # Development environment
├── .env.staging          # Staging environment
├── .env.production       # Production environment
└── .env.test             # Testing environment
```

### Environment Variables Template
```env
# .env.example
# ===========================================
# Database Configuration
# ===========================================
DATABASE_URL="postgresql://username:password@localhost:5432/devlog"
DATABASE_POOL_SIZE=10
DATABASE_TIMEOUT=5000

# ===========================================
# Authentication
# ===========================================
NEXTAUTH_SECRET="your-super-secret-key-here"
NEXTAUTH_URL="http://localhost:3000"
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"
GITHUB_CLIENT_ID="your-github-client-id"
GITHUB_CLIENT_SECRET="your-github-client-secret"

# ===========================================
# API Configuration
# ===========================================
NEXT_PUBLIC_API_URL="http://localhost:3000/api"
NEXT_PUBLIC_SITE_URL="http://localhost:3000"
API_RATE_LIMIT=100
API_TIMEOUT=30000

# ===========================================
# External Services
# ===========================================
# Email Service (Resend, SendGrid, etc.)
EMAIL_SERVICE_API_KEY="your-email-service-key"
EMAIL_FROM="noreply@devlog.com"

# File Storage (AWS S3, Cloudinary, etc.)
STORAGE_PROVIDER="s3" # s3, cloudinary, local
AWS_ACCESS_KEY_ID="your-aws-access-key"
AWS_SECRET_ACCESS_KEY="your-aws-secret-key"
AWS_REGION="us-east-1"
AWS_S3_BUCKET="devlog-uploads"
CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-cloudinary-key"
CLOUDINARY_API_SECRET="your-cloudinary-secret"

# Analytics
NEXT_PUBLIC_GA_ID="G-XXXXXXXXXX"
NEXT_PUBLIC_VERCEL_ANALYTICS_ID="your-vercel-analytics-id"

# ===========================================
# Feature Flags
# ===========================================
NEXT_PUBLIC_ENABLE_COMMENTS="true"
NEXT_PUBLIC_ENABLE_NEWSLETTER="true"
NEXT_PUBLIC_ENABLE_SEARCH="true"
NEXT_PUBLIC_ENABLE_DARK_MODE="true"

# ===========================================
# Development & Debugging
# ===========================================
NODE_ENV="development"
DEBUG="app:*"
LOG_LEVEL="debug"
ENABLE_SWAGGER="true"

# ===========================================
# Security
# ===========================================
JWT_SECRET="your-jwt-secret-key"
ENCRYPTION_KEY="your-encryption-key"
CORS_ORIGIN="http://localhost:3000"

# ===========================================
# Performance & Caching
# ===========================================
REDIS_URL="redis://localhost:6379"
CACHE_TTL=3600
ENABLE_CACHE="true"

# ===========================================
# Monitoring & Logging
# ===========================================
SENTRY_DSN="your-sentry-dsn"
LOGTAIL_TOKEN="your-logtail-token"
```

### Environment-Specific Configurations

#### Development (.env.local)
```env
# Development - Local Database
DATABASE_URL="postgresql://dev:password@localhost:5432/devlog_dev"
NEXTAUTH_URL="http://localhost:3000"
NEXT_PUBLIC_API_URL="http://localhost:3000/api"
NODE_ENV="development"
DEBUG="app:*"
LOG_LEVEL="debug"
ENABLE_SWAGGER="true"
```

#### Staging (.env.staging)
```env
# Staging - Staging Database
DATABASE_URL="postgresql://staging:password@staging-db:5432/devlog_staging"
NEXTAUTH_URL="https://staging.devlog.com"
NEXT_PUBLIC_API_URL="https://staging.devlog.com/api"
NODE_ENV="staging"
LOG_LEVEL="info"
ENABLE_SWAGGER="false"
```

#### Production (.env.production)
```env
# Production - Production Database
DATABASE_URL="postgresql://prod:password@prod-db:5432/devlog_prod"
NEXTAUTH_URL="https://devlog.com"
NEXT_PUBLIC_API_URL="https://devlog.com/api"
NODE_ENV="production"
LOG_LEVEL="warn"
ENABLE_SWAGGER="false"
```

### Environment Variable Management

#### 1. Create Environment Files
```bash
# Copy template
cp .env.example .env.local

# Create environment-specific files
cp .env.example .env.development
cp .env.example .env.staging
cp .env.example .env.production
cp .env.example .env.test
```

#### 2. Update .gitignore
```gitignore
# Environment files
.env.local
.env.development
.env.staging
.env.production
.env.test

# Keep template
!.env.example
```

#### 3. Environment Validation
```typescript
// lib/env.ts
import { z } from 'zod';

const envSchema = z.object({
  // Database
  DATABASE_URL: z.string().url(),
  DATABASE_POOL_SIZE: z.string().transform(Number),
  
  // Authentication
  NEXTAUTH_SECRET: z.string().min(32),
  NEXTAUTH_URL: z.string().url(),
  
  // API
  NEXT_PUBLIC_API_URL: z.string().url(),
  NEXT_PUBLIC_SITE_URL: z.string().url(),
  
  // Feature Flags
  NEXT_PUBLIC_ENABLE_COMMENTS: z.string().transform(val => val === 'true'),
  NEXT_PUBLIC_ENABLE_DARK_MODE: z.string().transform(val => val === 'true'),
  
  // Environment
  NODE_ENV: z.enum(['development', 'staging', 'production', 'test']),
});

export const env = envSchema.parse(process.env);
```

#### 4. Environment Helper Functions
```typescript
// lib/env-helpers.ts
export const isDevelopment = () => process.env.NODE_ENV === 'development';
export const isStaging = () => process.env.NODE_ENV === 'staging';
export const isProduction = () => process.env.NODE_ENV === 'production';
export const isTest = () => process.env.NODE_ENV === 'test';

export const getApiUrl = () => process.env.NEXT_PUBLIC_API_URL;
export const getSiteUrl = () => process.env.NEXT_PUBLIC_SITE_URL;

export const isFeatureEnabled = (feature: string) => {
  const envVar = `NEXT_PUBLIC_ENABLE_${feature.toUpperCase()}`;
  return process.env[envVar] === 'true';
};
```

### Environment-Specific Scripts
```json
// package.json
{
  "scripts": {
    "dev": "next dev",
    "dev:staging": "NODE_ENV=staging next dev",
    "build": "next build",
    "build:staging": "NODE_ENV=staging next build",
    "build:production": "NODE_ENV=production next build",
    "start": "next start",
    "start:staging": "NODE_ENV=staging next start",
    "start:production": "NODE_ENV=production next start",
    "test": "NODE_ENV=test jest",
    "test:watch": "NODE_ENV=test jest --watch",
    "lint": "next lint",
    "type-check": "tsc --noEmit"
  }
}
```

### Environment Variable Best Practices

#### 1. Security
- ✅ Never commit sensitive environment files
- ✅ Use strong, unique secrets for each environment
- ✅ Rotate secrets regularly
- ✅ Use environment-specific databases
- ❌ Never log sensitive environment variables

#### 2. Organization
- ✅ Group related variables with comments
- ✅ Use consistent naming conventions
- ✅ Document all variables in .env.example
- ✅ Validate environment variables at startup

#### 3. Development
- ✅ Use .env.local for local development
- ✅ Keep .env.example updated with all variables
- ✅ Use different databases for different environments
- ✅ Enable debugging in development only

#### 4. Production
- ✅ Use managed environment variable services
- ✅ Set appropriate log levels
- ✅ Disable development features
- ✅ Use production-grade secrets

### Environment Variable Usage Examples

#### In Components
```tsx
// components/FeatureFlag.tsx
'use client';

import { isFeatureEnabled } from '@/lib/env-helpers';

interface FeatureFlagProps {
  feature: string;
  children: React.ReactNode;
  fallback?: React.ReactNode;
}

export function FeatureFlag({ feature, children, fallback = null }: FeatureFlagProps) {
  if (!isFeatureEnabled(feature)) {
    return <>{fallback}</>;
  }
  
  return <>{children}</>;
}

// Usage
<FeatureFlag feature="comments">
  <CommentsSection />
</FeatureFlag>
```

#### In API Routes
```typescript
// app/api/posts/route.ts
import { env } from '@/lib/env';
import { isProduction } from '@/lib/env-helpers';

export async function GET() {
  try {
    // Use environment-specific configuration
    const posts = await fetchPosts({
      cache: isProduction() ? 'force-cache' : 'no-store',
      timeout: env.DATABASE_TIMEOUT,
    });
    
    return Response.json(posts);
  } catch (error) {
    if (isProduction()) {
      // Log to external service in production
      console.error('API Error:', error);
    } else {
      // Detailed logging in development
      console.error('API Error:', error);
    }
    
    return Response.json({ error: 'Internal Server Error' }, { status: 500 });
  }
}
```

#### In Configuration Files
```typescript
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  env: {
    CUSTOM_KEY: process.env.CUSTOM_KEY,
  },
  images: {
    domains: process.env.NODE_ENV === 'production' 
      ? ['images.unsplash.com', 'cdn.devlog.com']
      : ['images.unsplash.com'],
  },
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
};

export default nextConfig;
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
