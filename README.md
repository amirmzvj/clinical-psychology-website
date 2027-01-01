# Clinical Psychology Website — Zahra Zeynali

A production website for **Zahra Zeynali (زهرا زینالی)**, a child and adolescent clinical psychologist in Tabriz, Iran. The site is built with Next.js and TypeScript, is fully in **Persian (Farsi) with right-to-left (RTL) layout**, and is deployed on Vercel.

**🌐 Live site:** [https://psych-zv.vercel.app/](https://psych-zv.vercel.app/)

> وب‌سایت فارسی و راست‌چین روانشناس کودک و نوجوان، زهرا زینالی — شامل معرفی خدمات درمانی، مقالات آموزشی برای والدین، پرسشنامه‌های غربالگری روان‌شناختی و راهنمای رزرو نوبت حضوری.

## Overview

The website presents the practice to parents of children and adolescents (ages 3–18): who the psychologist is, which therapeutic services are offered, educational articles for parents, interactive psychological screening questionnaires, and how to book an in-person appointment. All content is static and managed in code (`src/lib/content.ts`) — the project uses no database, so pages are fast, simple to deploy, and easy to maintain.

## Features

- **Persian RTL interface** — `lang="fa" dir="rtl"`, Vazirmatn font, Persian digits and copy throughout.
- **Home page** — hero, specialties, animated counters, testimonial slider, FAQ accordion, and scroll-reveal animations.
- **About page** (`/about`) — biography, credentials, and professional experience.
- **Services page** (`/services`) — eight services, each with description, session duration, and age range:
  - Child play therapy (بازی‌درمانی کودک)
  - Child anxiety and fear treatment (درمان اضطراب و ترس کودک)
  - ADHD — attention deficit and hyperactivity (بیش‌فعالی و نقص توجه)
  - Learning disorders and academic counseling (اختلالات یادگیری)
  - Bedwetting and nervous habits (شب‌ادراری و عادت‌های عصبی)
  - Parenting counseling (مشاورهٔ فرزندپروری)
  - Adolescent psychotherapy (رواندرمانی نوجوان)
  - Art and story therapy (هنردرمانی و قصه‌درمانی)
- **Blog / articles** (`/blog`, `/blog/[slug]`) — six educational articles for parents (e.g. childhood lying, bedwetting, ADHD vs. mischief, adolescents and social media), rendered from structured content data.
- **Psychological screening assessments** (`/assessment`) — three interactive questionnaires with client-side scoring, subscale breakdowns, interpretation bands, and a printable A4 clinical report (print / save as PDF):
  - **SDQ** — Strengths and Difficulties Questionnaire
  - **SNAP-IV** — attention deficit and hyperactivity–impulsivity screening
  - **SCAS-P** — Spence Children's Anxiety Scale (parent version)
- **Booking page** (`/booking`) — explains the appointment process; booking is by phone, Telegram message, or visiting the office (sessions are in-person only).
- **Contact page** (`/contact`) — phone, Telegram, email, office address, working hours, and map link.
- **SEO** — per-page metadata, Open Graph / Twitter cards (`fa_IR` locale), canonical URLs, `sitemap.ts`, `robots.ts`, and Schema.org `Psychologist` structured data (JSON-LD).
- **UX details** — sticky site header/footer, scroll-progress indicator, back-to-top button, custom 404 page, and a `/api/health` endpoint.

## Tech Stack

| Area | Technology |
| --- | --- |
| Framework | [Next.js 16](https://nextjs.org/) (App Router) |
| Language | [TypeScript 5.9](https://www.typescriptlang.org/) |
| UI library | [React 19](https://react.dev/) |
| Styling | [Tailwind CSS 4](https://tailwindcss.com/) (via PostCSS) |
| Font | Vazirmatn (Google Fonts) |
| Linting | ESLint 9 (`eslint-config-next`) |
| Hosting | [Vercel](https://vercel.com/) |

> Note: `drizzle-orm`, `pg`, and `drizzle.config.json` are present from the project template, but the site itself stores no data — `src/db/schema.ts` is intentionally empty and all content lives in `src/lib/content.ts`.

## Project Structure

```text
clinical-psychology-website/
├── public/
│   └── images/               # Site imagery (hero, office, playroom, …)
├── src/
│   ├── app/                  # Next.js App Router pages
│   │   ├── page.tsx          # Home
│   │   ├── about/            # About the psychologist
│   │   ├── services/         # Therapeutic services
│   │   ├── blog/             # Articles list + [slug] article pages
│   │   ├── assessment/       # Screening questionnaires
│   │   ├── booking/          # Appointment booking guide
│   │   ├── contact/          # Contact details
│   │   ├── api/health/       # Health-check endpoint
│   │   ├── layout.tsx        # Root layout, metadata, JSON-LD, RTL shell
│   │   ├── globals.css       # Tailwind + global styles
│   │   ├── not-found.tsx     # Custom 404
│   │   ├── robots.ts         # robots.txt
│   │   └── sitemap.ts        # sitemap.xml
│   ├── components/           # Header, footer, FAQ accordion, testimonial
│   │                         # slider, assessment quiz, counters, etc.
│   ├── lib/
│   │   ├── content.ts        # All site content (services, articles, FAQs…)
│   │   ├── assessment.ts     # SDQ / SNAP-IV / SCAS-P definitions & scoring
│   │   ├── report-export.ts  # Printable A4 assessment report builder
│   │   ├── images.ts         # Image path registry
│   │   └── utils.ts          # Helpers (e.g. Persian digit formatting)
│   └── db/
│       └── schema.ts         # Empty — no database is used
├── next.config.ts
├── postcss.config.mjs
├── eslint.config.mjs
├── tsconfig.json
└── package.json
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18.18 or newer (required by Next.js 16)
- npm

### Run locally

```bash
# Clone the repository
git clone https://github.com/amirmzvj/clinical-psychology-website.git
cd clinical-psychology-website

# Install dependencies
npm install

# Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run TypeScript type checking (`tsc --noEmit`) |

No environment variables are required to run the site — content is static and there is no database connection.

## Deployment

The site is deployed on **Vercel** and available at [https://psych-zv.vercel.app/](https://psych-zv.vercel.app/). Pushing to the `main` branch triggers a new production deployment automatically. To deploy your own copy, import the repository into Vercel — the default Next.js build settings (`npm run build`) work out of the box.

## Author

**Amir Mahdi Zeynali** — AI & Computer Vision Developer

- GitHub: [@amirmzvj](https://github.com/amirmzvj)
- LinkedIn: [amir-mahdi-zeynali](https://www.linkedin.com/in/amir-mahdi-zeynali/)

---

*This website is a client project for a child and adolescent psychology practice in Tabriz, Iran. The screening questionnaires are educational screening tools and do not replace a clinical diagnosis.*

## License

MIT — see [LICENSE](LICENSE).
