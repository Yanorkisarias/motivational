# Daily Motivation

A beautiful, minimal Next.js application that displays random motivational quotes.

## Features

- 🎯 Random motivational quotes on page load
- 🔄 "New Quote" button to fetch another quote
- 📱 Fully responsive design
- 🎨 Clean, minimal UI with Tailwind CSS
- ⚡ Static export ready for Netlify deployment

## Getting Started

### Install Dependencies

```bash
npm install
```

### Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
npm run build
```

This will create an optimized static export in the `out` directory.

## Deploy to Netlify

1. Push your code to a Git repository (GitHub, GitLab, or Bitbucket)
2. Log in to [Netlify](https://www.netlify.com/)
3. Click "Add new site" → "Import an existing project"
4. Connect your repository
5. Configure build settings:
   - **Build command:** `npm run build`
   - **Publish directory:** `out`
6. Click "Deploy site"

Alternatively, you can drag and drop the `out` folder directly to Netlify for manual deployment.

## Tech Stack

- **Framework:** Next.js 14
- **UI Library:** React 18
- **Styling:** Tailwind CSS
- **Language:** TypeScript
- **Deployment:** Static export (Netlify-ready)

## License

MIT
