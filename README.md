# Vipra Pooja Stores

A modern, high-performance e-commerce and catalog web application for divine essentials, built with React, Vite, and Tailwind CSS. The interface is crafted utilizing Shadcn UI components and Radix primitives for optimal accessibility and aesthetic experience.

## 🚀 Features

- **Modern UI/UX:** Built with a "New York" styling ethos utilizing customized `shadcn/ui` design systems and fluid layouts.
- **Dynamic Styling & Themes:** Powered by Tailwind CSS, featuring global light/dark adaptive layout controls via `next-themes`.
- **Fluid Animations:** Interface enhancements orchestrated using `framer-motion` and custom CSS timing mechanisms (`tw-animate-css`).
- **Interactive Carousel Modules:** Seamless element slides managed by `embla-carousel-react`.
- **Robust Form Lifecycle Management:** Client-side input validation powered by React Hook Form seamlessly coupled with Zod validation schemas.
- **Client Server Synchronization:** State-managed API synchronization handled efficiently by `@tanstack/react-query`.

## 🛠️ Tech Stack

- **Frontend Core:** [React 18+](https://react.dev/), [TypeScript](https://www.typescriptlang.org/)
- **Build Tool:** [Vite](https://vitejs.dev/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **UI & Components:** [Shadcn UI](https://ui.shadcn.com/), [Radix UI Primitives](https://www.radix-ui.com/), [Lucide React](https://lucide.dev/) (Icons)
- **Routing:** [Wouter](https://github.com/molecula-com/wouter)
- **Data Fetching:** [TanStack React Query](https://tanstack.com/query/latest)

## 📁 Repository Structure

```text
artifacts/vipra-pooja/
├── public/                 # Static assets (Favicons, Logos, Robots.txt)
├── src/
│   ├── components/         # Reusable UI component modules
│   │   └── ui/             # Underlying Shadcn component templates
│   ├── hooks/              # Custom application lifecycle React Hooks
│   ├── lib/                # Utility definitions (e.g., clsx styling merger)
│   ├── main.tsx            # DOM initialization entrypoint
│   └── index.css           # Core Tailwind and variable definitions
├── components.json         # Shadcn layout configuration mapping
├── package.json            # Script dependencies definition file
├── tsconfig.json           # Type checking system rules configuration
└── vite.config.ts          # Build environment compiler logic configuration
