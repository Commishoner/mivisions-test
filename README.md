# Mivisions Frontend

A server-side rendered React application built with React Router v7, Vite, and Tailwind CSS.

## Tech Stack

| Category | Technology | Version |
|----------|-----------|---------|
| Framework | React | 19 |
| Routing | React Router | 7.5.0 |
| Build | Vite | 5.4.11 |
| Styling | Tailwind CSS | 4.0.0 |
| State Management | Redux Toolkit | 2.6.1 |
| Forms | React Hook Form | 7.55.0 |
| Validation | Zod | 3.24.2 |
| HTTP Client | Axios | 1.8.4 |
| UI Components | shadcn/ui (Radix) | — |
| Icons | Lucide React | 0.487.0 |
| Carousel | Swiper | 12.0.3 |
| Language | TypeScript | 5.7.2 |

## Prerequisites

- Node.js >= 20
- npm

## Getting Started

1. Install dependencies:

```bash
npm install
```

2. Set up environment variables:

```bash
cp .env.example .env
```

Edit `.env` and configure:

| Variable | Description | Default |
|----------|-------------|---------|
| `VITE_API_URL` | Backend API base URL | `http://localhost:3000/api` |

3. Start the development server:

```bash
npm run dev
```

The app will be available at `http://localhost:5173`.

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start dev server with HMR |
| `npm run build` | Create production build (SSR) |
| `npm start` | Serve production build |
| `npm run typecheck` | Run TypeScript type checking |

## Project Structure

```
app/
├── assets/             # Static images and media files
├── components/
│   ├── atoms/          # Smallest reusable UI pieces
│   ├── ui/             # Base UI components (button, input, form, card, label)
│   ├── common/         # Shared sections (Resources, Testimonials, TabNavigation)
│   ├── layout/         # Header, Footer, NewsletterModal, MegaMenus
│   └── pages/          # Page-specific component bundles (organized by feature)
├── hooks/
│   └── providers/      # Redux Provider setup
├── lib/                # Utility functions (cn() helper)
├── pages/              # Route page components
├── redux/
│   ├── features/       # Redux slices (userSlice, counterSlice)
│   └── store/          # Store config, root reducer, typed hooks
├── routes/
│   ├── public.routes.ts  # Public route definitions (31 routes)
│   └── auth.routes.ts    # Auth route definitions
├── services/
│   ├── httpService.ts    # Axios wrapper with interceptors
│   └── httpServices/     # API service implementations
├── styles/
│   ├── app.css           # Main stylesheet with Tailwind directives
│   ├── theme.css         # CSS custom properties for theming
│   └── typography.css    # Typography definitions
├── types/              # TypeScript type definitions
├── utils/
│   ├── validations/    # Zod schemas (auth, newsletter, helping-hands, etc.)
│   ├── actions/        # Server-side actions
│   └── errorHandler.ts # Error response handling
├── root.tsx            # Root layout (HTML structure, fonts, error boundary)
└── routes.ts           # Route configuration entry point
```

## Routing

React Router v7 with SSR enabled. Routes are configured in `app/routes.ts` which imports from `app/routes/public.routes.ts`.

**Route modules (31 public routes):**

- **Company** — About, Meet the Team, Join Now, Partner With Us, Community Events
- **Services** — MaaS Consulting, Market Access, Business Development, IT & Digital, Financial & Investment, Import/Export, Internationalization, R&D, Tailored Solution Consulting
- **Strategic Recruitment** — Overview, Employers, Distributors, Job Applicants
- **Career Integration** — Overview, Training
- **Other** — Job Portal, Business Tool

All public routes are wrapped by `app/pages/layout.tsx` which provides the Header, Footer, and NewsletterModal (auto-opens after 3 minutes).

## Key Patterns & Conventions

### Component Hierarchy

`atoms` → `ui` → `common` → `layout` → `pages`

### Page Components

Each page exports metadata and a default component:

```tsx
export function meta({}: Route.MetaArgs) {
  return [{ title: "Page Title" }, { name: "description", content: "..." }];
}

export default function PageName() {
  return (
    <>
      <HeroSection />
      <ContentSection />
    </>
  );
}
```

### Forms

React Hook Form with Zod validation. Schemas live in `app/utils/validations/`:

```tsx
import { zodResolver } from "@hookform/resolvers/zod";
import { useForm } from "react-hook-form";
import { schema, type FormData } from "~/utils/validations/example";

const form = useForm<FormData>({ resolver: zodResolver(schema) });
```

Available schemas: `auth`, `newsletter`, `helping-hands`, `job-application`, `community-events`, `consultation`.

### API Service Layer

`app/services/httpService.ts` provides a typed Axios wrapper:

- Auto-attaches Bearer token from `localStorage` via request interceptor
- Transforms errors into typed `ApiErrorResponse` via response interceptor
- Generic methods: `get<T>()`, `post<T>()`, `put<T>()`, `delete<T>()`

### Styling

- **Tailwind CSS** utility classes as the primary styling approach
- **`cn()` helper** from `app/lib/utils.ts` — combines `clsx` + `tailwind-merge` for conditional class merging
- **CSS variables** in `app/styles/theme.css` for theming
- **class-variance-authority** for component variant definitions

### State Management

Redux Toolkit with typed hooks:

- Slices in `app/redux/features/`
- Store config in `app/redux/store/store.ts`
- Typed `useAppDispatch` and `useAppSelector` hooks in `app/redux/store/hooks.ts`

### Path Alias

`~` maps to `./app`. Use it in imports:

```tsx
import { Button } from "~/components/ui/button";
```

## Adding UI Components (shadcn/ui)

The project uses shadcn/ui configured with the **new-york** style. To add a new component:

```bash
npx shadcn@latest add <component-name>
```

Components are installed to `app/components/ui/`.


## Building & Deployment

### Production Build

```bash
npm run build
```

Outputs to:

```
build/
├── client/    # Static assets
└── server/    # Server-side code
```