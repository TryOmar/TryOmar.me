# Omar Abdelrahman - Portfolio

Personal portfolio website showcasing my software engineering background, experience, projects, writings, and skills.

**Live Site:** [https://try-omar.vercel.app](https://try-omar.vercel.app) *(formerly `tryomar.me`)*

## Overview

Built with **Next.js 15** (App Router), **React 19**, **TypeScript**, and **Tailwind CSS v4**. The site supports dark and light themes, tracks page views, and includes a contact form.

## Sections

- **Navigation:** Sticky header with active-section highlighting, live view counter (`/api/view`), and theme toggle
- **Hero:** Theme-aware portrait, short bio, and social/coding profile links
- **About:** Education, competitive programming mentorship, training programs, internships, and activities
- **Experience:** Work, internship, and coaching timeline
- **Projects:** 38 projects organized across 10 categories (Web Applications, Mobile Applications, Desktop Applications, Browser Extensions, Bots & Automation, Data Science, Games, Minecraft Mods, Scripts & Tools, Documentation)
- **Writings:** 22 articles published on Medium
- **Skills:** Categorized technical skills and proficiency levels
- **Contact & Footer:** Contact form (`/api/contact`) and direct links

## Tech Stack

- **Framework:** Next.js 15 (`15.2.4`), React 19, TypeScript 5
- **Styling:** Tailwind CSS v4, `tw-animate-css`, Geist font
- **UI & Icons:** Radix UI primitives, `lucide-react`, `react-icons`, `sonner`
- **Theming & Analytics:** `next-themes`, `@vercel/analytics`
- **Forms & Validation:** `react-hook-form`, `zod`, `@hookform/resolvers`
- **Package Manager:** `pnpm`

## Project Structure

```text
app/
  api/
    contact/route.ts   # Handles contact form submissions
    view/route.ts      # Logs and returns page view count
  globals.css
  layout.tsx           # Metadata, fonts, theme provider, analytics
  page.tsx             # Main single-page portfolio layout
components/            # Section components and UI primitives (components/ui)
hooks/                 # Custom React hooks
lib/                   # Shared utilities
public/                # Portraits, favicons, and static assets
```

## Run Locally

No environment variables are required to run the site locally.

```bash
git clone https://github.com/TryOmar/TryOmar.me.git
cd TryOmar.me
pnpm install
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Start the local development server |
| `pnpm build` | Build for production |
| `pnpm start` | Run the production build locally |
| `pnpm lint` | Run ESLint checks |

## Links

- **Portfolio:** [try-omar.vercel.app](https://try-omar.vercel.app)
- **Ecosystem Hub:** [ameerjoy.tech](https://www.ameerjoy.tech/)
- **GitHub:** [github.com/TryOmar](https://github.com/TryOmar)
- **LinkedIn:** [linkedin.com/in/TryOmar](https://www.linkedin.com/in/TryOmar)
- **Codeforces:** [codeforces.com/profile/TryOmar](https://codeforces.com/profile/TryOmar)
- **LeetCode:** [leetcode.com/u/TryOmar](https://leetcode.com/u/TryOmar/)
- **Medium:** [medium.com/@TryOmar](https://medium.com/@TryOmar)
- **Discord Community:** [discord.gg/54JrhCmmNs](https://discord.gg/54JrhCmmNs)
- **Buy Me a Coffee:** [buymeacoffee.com/tryomar](https://buymeacoffee.com/tryomar)
- **Email:** TryOmarAbbas@gmail.com
