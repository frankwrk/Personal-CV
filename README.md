# Personal CV Website

A portfolio/CV website built with Next.js App Router, TypeScript, and Tailwind CSS.

## Stack and Architecture

- Framework: Next.js `15.2.8` (App Router)
- Language: TypeScript (strict mode enabled in `tsconfig.json`)
- Styling: Tailwind CSS v4 + custom theme files in `app/*.css`
- UI primitives: Radix UI + shadcn/ui components in `components/ui`
- Animation: Framer Motion

Core codepaths:

- `app/layout.tsx`: Root layout, global fonts, global CSS, theme provider wiring
- `app/page.tsx`: Main portfolio page and data-driven sections (projects, work experience, contact entry points)
- `app/api/github-avatar/route.ts`: Public avatar endpoint used by the client
- `lib/github.ts`: GitHub profile fetch helper used by avatar features
- `contexts/ThemeContext.tsx`: Light/dark theme state persistence and HTML class updates
- `hooks/useGitHubAvatar.ts`: Client workflow that calls avatar API and updates favicon

## Public Interfaces

### Routes

| Route | Type | Purpose | Source |
| --- | --- | --- | --- |
| `/` | Page | Main CV/portfolio UI | `app/page.tsx` |
| `/new-york-demo` | Page | Theme showcase entry | `app/new-york-demo/page.tsx` |
| `/terminal-ui` | Page | Terminal-style UI component showcase | `app/terminal-ui/page.tsx` |
| `/color-palette` | Page | Color palette showcase | `app/color-palette/page.tsx` |
| `/typography-demo` | Page | Typography system showcase | `app/typography-demo/page.tsx` |
| `/api/github-avatar?username=<github-handle>` | API `GET` | Downloads avatar and writes `public/github-avatar.png` and `public/favicon.ico` | `app/api/github-avatar/route.ts` |

### UI and Hook Contracts

`GitHubAvatar` component (`components/GitHubAvatar.tsx`):

```tsx
<GitHubAvatar username="frankwrk" className="h-12 w-12" fallback="FF" />
```

`useGitHubAvatar` hook (`hooks/useGitHubAvatar.ts`):

```ts
const { isLoading, error, avatarUrl, faviconUrl, refreshAvatar } = useGitHubAvatar("frankwrk");
```

`ThemeContext` API (`contexts/ThemeContext.tsx`):

- `theme`: `"light" | "dark" | "system"` (current implementation toggles between light and dark)
- `toggleTheme()`: switches light/dark
- `setTheme(theme)`: explicit setter

## Getting Started

### Prerequisites

- Node.js 18+
- npm

### Install and Run

```bash
npm ci
npm run dev
```

For Turbopack:

```bash
npm run dev:turbo
```

Open `http://localhost:3000`.

### Build and Start

```bash
npm run build
npm run start
```

## Common Developer Workflows

### 1. Update owner profile and social links

1. Edit header contact links and profile text in `app/page.tsx`.
2. Edit mobile links in `components/MobileMenu.tsx`.
3. Replace placeholder/fallback values (`your.email@example.com`, `yourprofile`, `yourusername`) before shipping.

### 2. Update project and work history content

1. Edit `projects` and `workExperiences` arrays in `app/page.tsx`.
2. Update image assets in `public/`.
3. Validate project modal behavior in `components/ProjectModal.tsx`.

### 3. GitHub avatar + favicon refresh

Flow:

1. `useGitHubAvatar(username)` calls `/api/github-avatar`.
2. API route fetches user profile via `fetchGitHubProfile()`.
3. API route downloads the avatar and writes:
   - `public/github-avatar.png`
   - `public/favicon.ico`
4. Hook rewrites `<link rel="icon">` in the document to force refresh.

To change the GitHub user, update:

```ts
const githubUsername = "frankwrk";
```

in `app/page.tsx`.

### 4. Theme behavior

- Theme state is stored in `localStorage` key `theme`.
- `ThemeContext` updates `<html>` classes (`light` / `dark`) and a `data-theme` attribute.
- `ThemeToggle` consumes `toggleTheme()` and is mounted in header/mobile header.

## Operational Runbook

### Dependency and Security Maintenance

Recent maintenance has focused on dependency/security updates (see `package.json` history). Recommended weekly routine:

```bash
npm outdated
npm audit
npm run build
```

When upgrading a dependency:

```bash
npm install <package>@latest
npm run build
```

### Pre-release Validation Checklist

```bash
npm run dev
npm run build
```

Manual verification:

- Main route `/` renders in light and dark mode
- Modal flows open/close: contact, project details, mobile menu
- `/api/github-avatar?username=<valid-user>` returns success JSON
- Demo routes load: `/new-york-demo`, `/terminal-ui`, `/color-palette`, `/typography-demo`

## Troubleshooting and Pitfalls

- Avatar API returns `400`: missing `username` query parameter.
- Avatar API returns `500`: upstream GitHub fetch failed or file write failed in the runtime environment.
- Contact modal has no submit handler in `components/ContactFormModal.tsx`:
  - it is currently UI-only and does not send email/store messages.
- Mobile menu uses placeholder links in `components/MobileMenu.tsx`:
  - update these to real profile/contact values.
- `next.config.mjs` currently sets:
  - `eslint.ignoreDuringBuilds = true`
  - `typescript.ignoreBuildErrors = true`
  - builds can pass with lint/type issues; run checks locally when tightening quality gates.

## Typography System

The typography utilities are defined in `app/typography.css` and demonstrated at `/typography-demo`.

Examples:

```tsx
<h1 className="display-1">Headline</h1>
<h2 className="heading-1">Section Heading</h2>
<p className="body">Standard body text</p>
<p className="body font-bold tracking-wide">Customized text</p>
```

## License

[MIT](LICENSE)
