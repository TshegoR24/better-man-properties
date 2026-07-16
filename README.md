# 🚀 AI Portfolio — Next.js Production Project

A blazing-fast, production-ready portfolio for AI Engineers and Cloud Architects.

---

## 📁 Project Structure

```
portfolio/
├── app/
│   ├── layout.tsx                    # Root layout with metadata, fonts, providers
│   ├── page.tsx                      # Home page (all sections)
│   ├── globals.css                   # Global CSS + CSS variables
│   └── opengraph-image.tsx           # Dynamic OG image
│
├── components/
│   ├── layout/
│   │   ├── Navbar.tsx                # Sticky nav with active link tracking
│   │   ├── Footer.tsx                # Footer with links
│   │   └── MobileMenu.tsx            # Mobile slide-out nav
│   │
│   ├── sections/
│   │   ├── Hero.tsx                  # Hero with animated code block
│   │   ├── About.tsx                 # Two-column about + skill cards
│   │   ├── AIProjects.tsx            # Animated project cards grid
│   │   ├── CloudArchitecture.tsx     # Architecture cards with metrics
│   │   ├── TechStack.tsx             # Skill categories with progress bars
│   │   ├── Experience.tsx            # Vertical timeline
│   │   └── Contact.tsx               # Contact cards + CTAs
│   │
│   ├── ui/
│   │   ├── Button.tsx                # Reusable button variants
│   │   ├── Card.tsx                  # Base glassmorphism card
│   │   ├── SectionHeader.tsx         # Tag + Title + Description
│   │   ├── Badge.tsx                 # Status/label badges
│   │   ├── Tag.tsx                   # Tech stack tags
│   │   ├── CodeBlock.tsx             # Syntax-highlighted code
│   │   ├── ScrollProgress.tsx        # Top scroll progress bar
│   │   ├── CursorGlow.tsx            # Mouse-following glow
│   │   └── BackToTop.tsx             # Back to top button
│   │
│   └── animations/
│       ├── FadeInUp.tsx              # Reusable reveal animation
│       ├── StaggerChildren.tsx       # Staggered list animations
│       └── FloatingOrb.tsx           # Ambient background orbs
│
├── lib/
│   ├── data/
│   │   ├── projects.ts               # AI project data
│   │   ├── cloudProjects.ts          # Cloud architecture data
│   │   ├── techStack.ts              # Stack categories + skills
│   │   └── experience.ts             # Timeline data
│   ├── hooks/
│   │   ├── useScrollProgress.ts      # Scroll progress tracking
│   │   ├── useIntersectionObserver.ts # Visibility detection
│   │   └── useActiveSection.ts       # Active nav section
│   └── utils.ts                      # cn(), formatDate(), etc.
│
├── public/
│   ├── cv.pdf                        # Downloadable CV
│   ├── og-image.png                  # Open Graph image
│   └── icons/                        # Favicons
│
├── types/
│   └── index.ts                      # Shared TypeScript types
│
├── next.config.js                    # Next.js config (image domains, etc.)
├── tailwind.config.ts                # Tailwind + custom colors/fonts
├── tsconfig.json                     # TypeScript config
└── package.json
```

---

## ⚡ Quick Start

```bash
npx create-next-app@latest portfolio --typescript --tailwind --app
cd portfolio
npm install framer-motion lucide-react @radix-ui/react-slot clsx tailwind-merge
npm run dev
```

---

## 📦 Key Dependencies

```json
{
  "dependencies": {
    "next": "14.x",
    "react": "18.x",
    "framer-motion": "^11.0",
    "lucide-react": "^0.400",
    "clsx": "^2.1",
    "tailwind-merge": "^2.3"
  },
  "devDependencies": {
    "typescript": "^5",
    "@types/node": "^20",
    "@types/react": "^18",
    "tailwindcss": "^3.4",
    "autoprefixer": "^10"
  }
}
```

---

## 🎨 Design Tokens (tailwind.config.ts)

```ts
import type { Config } from 'tailwindcss'

const config: Config = {
  content: ['./app/**/*.{ts,tsx}', './components/**/*.{ts,tsx}'],
  theme: {
    extend: {
      colors: {
        bg: {
          primary:   '#060a14',
          secondary: '#0d1424',
          card:      'rgba(13, 20, 36, 0.8)',
        },
        accent: {
          blue:   '#63b3ed',
          cyan:   '#4fd1c5',
          purple: '#9f7aea',
        },
        text: {
          primary:   '#f0f4ff',
          secondary: '#8892aa',
          muted:     '#4a5568',
        },
        border: {
          DEFAULT: 'rgba(255,255,255,0.06)',
          hover:   'rgba(99,179,237,0.3)',
        }
      },
      fontFamily: {
        display: ['Syne', 'sans-serif'],
        body:    ['DM Sans', 'sans-serif'],
        mono:    ['DM Mono', 'monospace'],
      },
      backdropBlur: {
        glass: '20px',
      },
      animation: {
        'float': 'float 8s ease-in-out infinite',
        'pulse-dot': 'pulse-dot 2s ease-in-out infinite',
        'blink': 'blink 1s step-end infinite',
      },
    },
  },
  plugins: [],
}

export default config
```

---

## 🔧 app/layout.tsx

```tsx
import type { Metadata } from 'next'
import { Syne, DM_Sans, DM_Mono } from 'next/font/google'
import './globals.css'

const syne = Syne({
  subsets: ['latin'],
  variable: '--font-display',
  display: 'swap',
})

const dmSans = DM_Sans({
  subsets: ['latin'],
  variable: '--font-body',
  display: 'swap',
})

const dmMono = DM_Mono({
  subsets: ['latin'],
  weight: ['300', '400', '500'],
  variable: '--font-mono',
  display: 'swap',
})

export const metadata: Metadata = {
  title: 'Alex Mercer · AI Systems Engineer & Cloud Architect',
  description: 'AI Systems Engineer building intelligent, scalable cloud-native products. Specializing in LLM integrations, AWS architecture, and production automation systems.',
  keywords: ['AI Engineer', 'Cloud Engineer', 'AWS', 'LLM', 'Next.js', 'OpenAI'],
  openGraph: {
    title: 'Alex Mercer · AI Systems Engineer',
    description: 'Building intelligent, scalable cloud-native products.',
    url: 'https://alexmercer.dev',
    siteName: 'Alex Mercer Portfolio',
    type: 'website',
  },
  twitter: {
    card: 'summary_large_image',
    title: 'Alex Mercer · AI Systems Engineer',
  },
  robots: { index: true, follow: true },
}

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={`${syne.variable} ${dmSans.variable} ${dmMono.variable}`}>
      <body className="bg-bg-primary text-text-primary font-body antialiased">
        {children}
      </body>
    </html>
  )
}
```

---

## 🧱 Component Example: Card.tsx

```tsx
import { cn } from '@/lib/utils'
import { forwardRef } from 'react'

interface CardProps extends React.HTMLAttributes<HTMLDivElement> {
  glow?: 'blue' | 'purple' | 'green' | 'orange'
  hover?: boolean
}

const glowColors = {
  blue:   'hover:border-accent-blue/20 hover:[box-shadow:0_0_60px_rgba(99,179,237,0.06)]',
  purple: 'hover:border-accent-purple/20',
  green:  'hover:border-green-400/20',
  orange: 'hover:border-orange-400/20',
}

export const Card = forwardRef<HTMLDivElement, CardProps>(
  ({ className, glow = 'blue', hover = true, children, ...props }, ref) => (
    <div
      ref={ref}
      className={cn(
        'rounded-2xl border border-border bg-bg-card backdrop-blur-glass p-7',
        'transition-all duration-300',
        hover && [
          '-translate-y-0 hover:-translate-y-1.5',
          glowColors[glow],
        ],
        className
      )}
      {...props}
    >
      {children}
    </div>
  )
)

Card.displayName = 'Card'
```

---

## 🎬 Animation Example: FadeInUp.tsx

```tsx
'use client'
import { motion } from 'framer-motion'

interface FadeInUpProps {
  children: React.ReactNode
  delay?: number
  className?: string
}

export function FadeInUp({ children, delay = 0, className }: FadeInUpProps) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 24 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true, margin: '-60px' }}
      transition={{ duration: 0.7, delay, ease: [0.22, 1, 0.36, 1] }}
      className={className}
    >
      {children}
    </motion.div>
  )
}
```

---

## 📊 Data Layer Example: projects.ts

```ts
export interface Project {
  id: string
  title: string
  description: string
  tags: string[]
  githubUrl: string
  demoUrl?: string
  color: string
  icon: string // lucide icon name
}

export const aiProjects: Project[] = [
  {
    id: 'ai-automation-agent',
    title: 'AI Automation Agent',
    description: 'Event-driven multi-agent system with dynamic task orchestration, tool use, and real-time streaming — built with OpenAI function calling.',
    tags: ['OpenAI API', 'LangChain', 'Node.js', 'Redis', 'Event-driven'],
    githubUrl: 'https://github.com/alexmercer/ai-agent',
    demoUrl: 'https://agent.alexmercer.dev',
    color: 'blue',
    icon: 'Bot',
  },
  // ...more projects
]
```

---

## 🚀 Performance Checklist

- [x] `next/font` for zero-FOUT font loading
- [x] `next/image` with proper `sizes` and `priority` for hero images
- [x] Dynamic imports for heavy sections (`dynamic(() => import(...), { ssr: false })`)
- [x] CSS animations preferred over JS where possible
- [x] `viewport={{ once: true }}` on all Framer Motion components
- [x] Semantic HTML (`<section>`, `<article>`, `<nav>`, `<main>`)
- [x] ARIA labels on icon-only buttons
- [x] Color contrast ≥ 4.5:1 for all text
- [x] `prefers-reduced-motion` media query support

---

## 🌐 Deployment

```bash
# Vercel (recommended)
vercel deploy --prod

# Or self-host
npm run build
npm start
```

**Environment Variables:**
```env
NEXT_PUBLIC_SITE_URL=https://alexmercer.dev
NEXT_PUBLIC_CALENDLY_URL=https://calendly.com/alexmercer
```
