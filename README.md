# KABS Promotions

A premium African diaspora platform built with Next.js, TypeScript, and Tailwind CSS.

## Features

- **Events**: Discover and attend premium African diaspora events
- **Media**: Access exclusive media content and stories
- **TV**: Watch premium TV shows and entertainment
- **Radio**: Tune in to our radio station
- **Community**: Connect with like-minded individuals
- **TikTok**: Follow our TikTok for trending content
- **Chat with Kabs**: Direct messaging with Kabs
- **Bulk SMS**: Additional product feature for mass messaging

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Hosting**: Vercel (ready)
- **Version Control**: GitHub

## Design System

- Background: `#070A10`
- Card Background: `#0B1220`
- Borders: `rgba(255,255,255,0.08)`
- Primary Text: `#E7EAF0`
- Muted Text: `#9AA3B2`
- Primary Accent (Gold): `#F5B301`
- Secondary Accent (Orange): `#FF8A00`

## Getting Started

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
├── app/
│   ├── layout.tsx          # Root layout with navigation
│   ├── page.tsx            # Home page
│   ├── events/             # Events page
│   ├── media/              # Media page
│   ├── tv/                 # TV page
│   ├── radio/              # Radio page
│   ├── community/          # Community page
│   ├── tiktok/            # TikTok page
│   ├── chat/              # Chat with Kabs page
│   └── bulk-sms/          # Bulk SMS page
├── components/
│   ├── Navigation.tsx     # Main navigation component
│   ├── Card.tsx           # Reusable card component
│   └── Button.tsx         # Reusable button component
└── tailwind.config.ts     # Tailwind configuration with custom theme
```

## Deployment

This project is configured for deployment on Vercel. Simply connect your GitHub repository to Vercel for automatic deployments.

## License

Private - KABS Promotions

