# Personal CV Website

A personal portfolio/CV site built with Next.js 15, TypeScript, TailwindCSS 4, and Radix UI components.

## Quick Start
### Prerequisites
- Node.js 18+
- npm

### Install And Run
```bash
npm install --legacy-peer-deps
npm run dev:turbo
```

Open [http://localhost:3000](http://localhost:3000).

### Production Build
```bash
npm run build
npm run start
```

## Architecture Map
### Core App Paths
- `app/layout.tsx`: root layout, global CSS imports, font variables, and `ThemeProvider`.
- `app/page.tsx`: main CV page (projects, experience, social links, modals, floating contact button).
- `contexts/ThemeContext.tsx`: app-wide theme state (`light`, `dark`, `system`) persisted in `localStorage`.
- `components/ThemeToggle.tsx`: header theme switcher used on desktop and mobile.

### Showcase/Demo Paths
- `app/new-york-demo/page.tsx`: theme showcase entry point.
- `app/terminal-ui/page.tsx`: terminal-inspired UI component showcase.
- `app/color-palette/page.tsx`: palette and CSS variable display.
- `app/typography-demo/page.tsx`: typography class showcase.
- `components/NewYorkShowcase.tsx`, `components/TerminalUIShowcase.tsx`, `components/ColorPaletteShowcase.tsx`: demo implementations.

### Avatar And Profile Identity
- `components/GitHubAvatar.tsx`: header avatar renderer (reads `avatar_url` from GitHub profile API wrapper).
- `hooks/useGitHubAvatar.ts`: calls API route and updates favicon tags in the browser head.
- `app/api/github-avatar/route.ts`: downloads avatar, writes `public/github-avatar.png` and `public/favicon.ico`.
- `lib/github.ts`: shared GitHub profile fetch utility with hourly revalidation (`revalidate: 3600`) and fallback profile.

## Public Interface
### Avatar Refresh Endpoint
```http
GET /api/github-avatar?username=<github-username>
```

Success:
```json
{
  "message": "Avatar downloaded successfully",
  "avatarUrl": "/github-avatar.png",
  "faviconUrl": "/favicon.ico"
}
```

Error behavior:
- `400`: missing `username` query parameter.
- `404`: GitHub profile did not provide `avatar_url`.
- `500`: avatar download/write failure or unexpected server error.

Side effects:
- Writes files to `public/github-avatar.png` and `public/favicon.ico`.
- Replaces existing favicon `<link rel="icon">` tags client-side.

## Developer Workflows
### Update Portfolio Content
Edit `app/page.tsx`:
- Update `projects` array for project tiles and modal content.
- Update `workExperiences` array for the experience card.
- Update `githubUsername` for avatar/favicon identity.
- Update desktop social links in the header section.

Edit `components/MobileMenu.tsx`:
- Replace placeholder links (`your.email@example.com`, `yourprofile`, `yourusername`, `yourbusinesswebsite.com`) with production values.

Project item shape used by cards/modals:
```ts
{
  id: number;
  title: string;
  category: string;
  image: string;
  description: string;
  challenge?: string;
  solution?: string;
  process?: string;
  outcome?: string;
}
```

### Theme And Styling Workflow
- Theme state is provided by `ThemeProvider` and consumed via `useTheme()`.
- Core tokens are in `app/globals.css` (`--background`, `--primary`, `--accent`, etc).
- Terminal/New York visual refinements are in `app/new-york-theme.css`.
- Typography classes and scale are in `app/typography.css`.

Useful demo routes for visual regression checks:
- `/new-york-demo`
- `/terminal-ui`
- `/color-palette`
- `/typography-demo`

## Troubleshooting Runbook
- Symptom: avatar appears as fallback/placeholder.
  - Action: verify `githubUsername` in `app/page.tsx`, then check network access to `https://api.github.com/users/<username>`.
- Symptom: favicon does not update after username change.
  - Action: open `/api/github-avatar?username=<username>` and confirm a `200` response with `faviconUrl`, then hard refresh.
- Symptom: avatar endpoint returns `500`.
  - Action: inspect server logs for `Error in GitHub avatar API`, then verify outbound access and write permissions to `public/`.
- Symptom: contact form submits but no message is received.
  - Action: expected for current code. `components/ContactFormModal.tsx` has no API submit handler yet (UI-only form).
- Symptom: theme set to `system` does not follow OS preference.
  - Action: expected for current implementation. `ThemeContext` currently applies `light` class for non-`dark` values and does not use `matchMedia`.

## Constraints And Pitfalls
- The avatar endpoint writes runtime files under `public/`; this can fail or reset on read-only/ephemeral filesystems.
- `favicon.ico` is currently written from raw avatar bytes without ICO conversion.
- `next.config.mjs` sets `eslint.ignoreDuringBuilds` and `typescript.ignoreBuildErrors` to `true`, so CI/build can pass with lint/type issues unless you run checks explicitly.

## License
[MIT](LICENSE)
