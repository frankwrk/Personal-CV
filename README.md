# Personal CV Website

A modern, responsive personal CV/resume website built with Next.js, TypeScript, and TailwindCSS.

## Features

- Clean, responsive design
- Built with Next.js 15
- Styled with TailwindCSS
- UI components from Radix UI
- TypeScript for type safety
- GitHub Avatar integration that automatically updates with your GitHub profile
- Apple-inspired typography system with responsive text scaling

## Getting Started

### Prerequisites

- Node.js (version 18 or higher recommended)
- npm or yarn

### Installation

1. Clone the repository
```bash
git clone https://github.com/your-username/personal-cv.git
cd personal-cv
```

2. Install dependencies
```bash
npm install --legacy-peer-deps
# or
yarn install
```

3. Run the development server
```bash
# Standard development server
npm run dev
# or
yarn dev

# With Turbopack for faster development (recommended)
npm run dev:turbo
# or
yarn dev:turbo
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser to view the website.

## Building for Production

```bash
npm run build
# or
yarn build
```

## Development with Turbopack

This project supports Turbopack, a new incremental bundler optimized for JavaScript and TypeScript, written in Rust, and built into Next.js. Turbopack offers significantly faster refresh and build times during development.

To use Turbopack:

```bash
npm run dev:turbo
# or
yarn dev:turbo
```

Benefits of Turbopack:
- Up to 10x faster startup times compared to webpack
- Significantly faster refresh rates during development
- More efficient hot module replacement (HMR)
- Lower memory usage

## Deployment

The project can be easily deployed to Vercel, Netlify, or any other platform that supports Next.js.

## GitHub Avatar Integration

The site has a dedicated avatar workflow that updates both the visible avatar and the favicon.

### Intent

- Keep profile identity in sync with GitHub without manually replacing image assets.
- Reuse the same source image for header avatar and browser favicon.

### Architecture

- `app/page.tsx`: defines `githubUsername` and initializes `useGitHubAvatar(githubUsername)` on page load.
- `components/GitHubAvatar.tsx`: renders the header avatar by calling `fetchGitHubProfile(username)` and using `avatar_url`.
- `lib/github.ts`: calls `https://api.github.com/users/${username}` with `next: { revalidate: 3600 }` and returns a fallback profile (`/placeholder.svg?height=48&width=48`) on API failure.
- `app/api/github-avatar/route.ts`: downloads the avatar, writes `public/github-avatar.png` and `public/favicon.ico`, then returns JSON containing `avatarUrl` and `faviconUrl`.
- `hooks/useGitHubAvatar.ts`: calls `/api/github-avatar?username=<username>` and updates favicon link elements in `document.head`.

### Public Interface

Endpoint:

```http
GET /api/github-avatar?username=<github-username>
```

Success response:

```json
{
  "message": "Avatar downloaded successfully",
  "avatarUrl": "/github-avatar.png",
  "faviconUrl": "/favicon.ico"
}
```

Error responses:

- `400` when `username` query param is missing.
- `404` when no avatar URL is available.
- `500` for avatar download/write failures or internal errors.

### Configuration

To set your GitHub identity:

1. Open `app/page.tsx`.
2. Find `const githubUsername = "frankwrk";`.
3. Replace `"frankwrk"` with your GitHub username.

### Operational Constraints And Pitfalls

- The API route writes files to `public/` at runtime. In environments with ephemeral filesystems, generated `favicon.ico` and `github-avatar.png` may not persist across deploys/restarts.
- `GitHubAvatar` and `useGitHubAvatar` are separate flows: `GitHubAvatar` reads `profile.avatar_url` directly, while `useGitHubAvatar` primarily handles favicon refresh plus local file generation through the API route.
- GitHub profile fetches are cached/revalidated hourly (`revalidate: 3600`), so upstream avatar changes may not appear immediately in all paths.

### Troubleshooting Runbook

- Symptom: avatar does not appear in the header. Action: verify `githubUsername` in `app/page.tsx` and check browser console for `Failed to load GitHub profile` from `components/GitHubAvatar.tsx`.
- Symptom: favicon does not update. Action: call `/api/github-avatar?username=<username>` directly, confirm `200` with `faviconUrl`, then hard refresh.
- Symptom: API route returns `500`. Action: inspect server logs for `Error in GitHub avatar API`, then validate outbound access to `api.github.com` and the returned `avatar_url` host.
- Symptom: placeholder avatar is shown. Action: treat as GitHub fetch fallback from `lib/github.ts` and verify network access plus GitHub API rate-limit status.

## Typography System

This website features an Apple-inspired typography system designed for optimal readability and aesthetics across all devices:

### Features

- Responsive font sizes using CSS clamp() for fluid typography
- Consistent type hierarchy modeled after Apple's design language
- Display, Heading, Body, and UI text styles
- Font weight and letter spacing utilities
- Optimized for readability on all screen sizes

### Usage

The typography system provides ready-to-use CSS classes:

```jsx
// Display Typography (for large headlines)
<h1 className="display-1">Headline</h1>
<h2 className="display-2">Headline</h2>
<h3 className="display-3">Headline</h3>

// Heading Typography
<h2 className="heading-1">Section Heading</h2>
<h3 className="heading-2">Subsection Heading</h3>
<h4 className="heading-3">Minor Heading</h4>

// Body Typography
<p className="body-lg">Larger body text</p>
<p className="body">Standard body text</p>
<p className="body-sm">Smaller body text</p>

// UI Typography
<label className="ui-label">Form Label</label>
<button className="ui-button">Button</button>
<figcaption className="ui-caption">Image Caption</figcaption>
```

You can also use utility classes for font weights and letter spacing:

```jsx
<p className="body font-bold tracking-wide">Customized paragraph text</p>
```

Visit `/typography-demo` in your browser to see the complete typography system showcase.

## License

[MIT](LICENSE)
