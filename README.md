# Prestige Estates

Luxury real estate website with property search, detail pages, a mortgage calculator and a blog.

**[View the live demo](https://real-estate-website-topaz-mu.vercel.app)**

![Prestige Estates home page](docs/screenshot.jpg)

## What's in it

- Property listings with search and filters, and a detail page for each property
- Mortgage calculator
- Agent profiles and blog posts
- Viewing and contact forms, validated on the server with Zod
- GSAP and Framer Motion scroll animation

## Built with

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, GSAP, Framer Motion, Zod

## Run it locally

You need Node.js 20.9 or later.

```bash
git clone https://github.com/saadrehman04/FUll-Stack-Real-Estate-Website.git
cd FUll-Stack-Real-Estate-Website
npm install
npm run dev
```

Open http://localhost:3000. No environment variables are needed.

## Status

This is a demo for a fictional agency:

- Listings, agents and blog posts are sample data in `lib/data/properties.ts`.
- Form submissions are validated and logged on the server, but not stored or emailed.
- The chat assistant gives scripted replies.

Supabase client helpers are in `lib/supabase`, ready for real listings and bookings.
