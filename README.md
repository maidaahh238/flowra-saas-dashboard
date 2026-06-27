# Flowra — SaaS Product Landing Page & Customer Onboarding Portal

**Teyzix Core Internship | Task ID: FE-4**

A modern, responsive SaaS product website built with React + Vite + Tailwind CSS. Unique beige/plum color palette with Playfair Display typography.

## Pages

| Route | Description |
|---|---|
| `/` | Full landing page (Hero, Overview, Features, Testimonials, Pricing, FAQ, Contact, Footer) |
| `/onboarding` | 3-step onboarding wizard with form validation + success page |
| `/dashboard` | Frontend-only analytics dashboard with charts, activity feed, profile |

## Features

- **Landing page**: 8 sections covering all task requirements
- **Pricing toggle**: Monthly/annual with 20% discount calculation
- **FAQ accordion**: Expand/collapse with animation
- **Contact form**: Full validation with success state
- **Onboarding wizard**: Multi-step with progress bar, validation, preference selection
- **Dashboard**: Area chart, bar chart, donut chart (Recharts), live activity search, responsive sidebar
- **Mobile-first**: Fully responsive at 375px → 1440px+
- **Smooth animations**: Floating hero, fade-up reveals, hover lift effects

## Tech Stack

- **Framework**: React 18 + Vite 5
- **Styling**: Tailwind CSS 3 (custom beige/plum palette)
- **Routing**: React Router DOM v6
- **Charts**: Recharts 2
- **Icons**: Lucide React
- **Fonts**: Playfair Display (display) + DM Sans (body) + DM Mono (captions)

## Local Development

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

## Build for Production

```bash
npm run build
npm run preview
```

## Deploy to Vercel

1. Push repo to GitHub
2. Import at [vercel.com](https://vercel.com)
3. Framework: Vite (auto-detected)
4. Deploy — live in ~30 seconds

## Design System

| Token | Value |
|---|---|
| Primary | Plum `#7040aa` |
| Accent | Beige/Gold `#c8923a` |
| Background | Cream `#fdf6ec` |
| Display font | Playfair Display |
| Body font | DM Sans |

## Project Structure

```
src/
├── components/   # Navbar, Button, Badge, SectionWrapper, SectionHeading
├── data/         # All mock data (features, testimonials, plans, charts)
├── pages/        # Landing, Onboarding, Dashboard
├── sections/     # Hero, ProductOverview, Features, Testimonials, Pricing, FAQ, Contact, Footer
├── App.jsx       # Routes
├── main.jsx      # Entry
└── index.css     # Tailwind + custom utilities
```

---

Built by Maidah Iqbal | Teyzix Core Internship June 2026
