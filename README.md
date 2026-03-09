# Personal CV Website

A portfolio/CV website built with Next.js App Router, TypeScript, Tailwind CSS, Radix UI, and Framer Motion.

## Stack At A Glance

- Next.js `15.2.8`
- React `19`
- TypeScript `5`
- Tailwind CSS `4`
- Radix UI component primitives
- Framer Motion for transitions and motion states

## Quick Start

### Prerequisites

- Node.js `18+` (Node.js `20+` recommended)
- npm

### Install And Run

```bash
npm install --legacy-peer-deps
npm run dev:turbo
```

Open [http://localhost:3000](http://localhost:3000).

### Build And Serve

```bash
npm run build
npm run start
```

## Project Layout

- `app/layout.tsx`: root layout, global CSS imports, and `ThemeProvider` wiring.
- `app/page.tsx`: main portfolio page (header, project spotlight, work experience, testimonials, modals).
- `contexts/ThemeContext.tsx`: light/dark theme state, persistence (`localStorage`), and HTML class updates.
- `components/ProjectModal.tsx`: case-study modal and "Next Project" flow.
- `components/TestimonialCarousel.tsx`: testimonial rotation controls and animation.
- `components/MobileMenu.tsx`: slide-in mobile nav panel.
- `components/ContactFormModal.tsx`: contact modal UI (no backend submission yet).
- `components/GitHubAvatar.tsx`: avatar rendering from GitHub profile data.
- `hooks/useGitHubAvatar.ts`: client workflow that calls avatar API and refreshes favicon.
- `app/api/github-avatar/route.ts`: server route that fetches avatar and writes files to `public/`.
- `lib/github.ts`: GitHub profile fetch utility (`/users/:username`).

## Core Workflows

### 1) Theme Switching

Codepaths: `contexts/ThemeContext.tsx`, `components/ThemeToggle.tsx`, `app/layout.tsx`

- `ThemeProvider` persists theme in `localStorage` (`"theme"` key).
- It updates `document.documentElement` classes (`light` or `dark`) and `data-theme`.
- `ThemeToggle` flips between light and dark.

Constraint:
- Although the type includes `"system"`, the current provider logic treats any non-`"dark"` value as light styling.

### 2) GitHub Avatar + Favicon Sync

Codepaths: `components/GitHubAvatar.tsx`, `hooks/useGitHubAvatar.ts`, `app/api/github-avatar/route.ts`, `lib/github.ts`

Flow:
1. `app/page.tsx` defines `githubUsername`.
2. `GitHubAvatar` fetches profile data for displayed avatar image.
3. `useGitHubAvatar` calls `/api/github-avatar?username=<name>`.
4. API route downloads `avatar_url` and writes:
   - `public/github-avatar.png`
   - `public/favicon.ico`
5. Hook injects a cache-busted favicon link into `document.head`.

Constraints:
- The API route writes to disk at runtime; this requires a writable filesystem.
- If GitHub API fetch fails, `lib/github.ts` returns a placeholder profile object.

### 3) Main Portfolio Interactions

Codepaths: `app/page.tsx`, `components/ProjectModal.tsx`, `components/TestimonialCarousel.tsx`, `components/MobileMenu.tsx`

- Project spotlight card updates with animated transitions.
- `View Details` opens `ProjectModal`.
- `Next Project` in modal rotates through project list.
- Testimonials are client-side state driven (`prev`/`next` controls).
- Mobile header opens a right-side drawer menu.

Known content gap:
- Mobile menu links in `components/MobileMenu.tsx` still use placeholder values (for example `yourprofile`, `yourusername`).

## Customization Checklist

### Identity And Contact

Update these values in `app/page.tsx`:
- `githubUsername`
- Personal name/title text in the header
- Social/contact links

Update placeholder links in `components/MobileMenu.tsx`:
- `mailto:your.email@example.com`
- `tel:+11234567890`
- `https://www.linkedin.com/in/yourprofile`
- `https://www.instagram.com/yourprofile`
- `https://github.com/yourusername`
- `https://www.yourbusinesswebsite.com`

### Portfolio Content

Update project and experience arrays in `app/page.tsx`:
- `projects`
- `workExperiences`

Recommended:
- Fill optional project fields (`challenge`, `solution`, `process`, `outcome`) so modal sections render meaningful case-study content.

## Demo/Style Routes

- `/new-york-demo`: New York + terminal style showcase.
- `/terminal-ui`: terminal-inspired component examples.
- `/color-palette`: palette and CSS variable visualization.
- `/typography-demo`: typography class demonstrations.

## Operational Notes And Troubleshooting

### Avatar Does Not Refresh

1. Confirm `githubUsername` in `app/page.tsx`.
2. Hit `/api/github-avatar?username=<username>` directly and check JSON response.
3. Verify `public/github-avatar.png` and `public/favicon.ico` are updated.
4. Hard refresh browser (favicon updates are cache-busted, but browser cache can still delay visible changes).

### Avatar Route Fails In Production

Symptom:
- API returns `500` when attempting to write files.

Cause:
- Runtime filesystem is read-only on some hosts/serverless targets.

Mitigation:
- Persist avatar in object storage or skip runtime file writes and use external avatar URL directly.

### Contact Modal Submits But No Message Is Sent

Codepath: `components/ContactFormModal.tsx`

The modal currently renders form fields only. There is no submit handler or API integration yet.

### Build Succeeds Despite Lint/Type Errors

Codepath: `next.config.mjs`

Current config intentionally disables build blocking:
- `eslint.ignoreDuringBuilds = true`
- `typescript.ignoreBuildErrors = true`

If you want CI to enforce correctness, set both flags to `false`.

## License

[MIT](LICENSE)
