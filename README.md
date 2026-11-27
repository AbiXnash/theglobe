# The Globe

The business website for **The Globe Enterprises** (The Globe MYD), built with React 18 and Tailwind CSS on Create
React App, starting from a Tailwind agency template.

## Pages

| Route | What it shows |
|-------|---------------|
| `/` | Landing page: hero, services (web, mobile, UI/UX), portfolio, advantages, testimonials, and a call to discuss a project |
| `/discuss-project` | A project enquiry form (name, company, email, phone, idea) sent with [EmailJS](https://www.emailjs.com), with toast messages |
| anything else | Not-found page |

The project, project-detail and team pages are in `src/pages/` but their routes are commented out in `App.js`.
Content (services, portfolio, testimonials, team) lives in `src/json/landingPageData.js`.

## Run it

```bash
npm install
npm start       # http://localhost:3000
npm run build   # production build in build/
```

`public/_redirects` sends every path to `index.html`, so client-side routes work on Netlify-style static hosts.

## Layout

| Path | What it is |
|------|------------|
| `src/pages/` | Landing, DiscussProject, Project, ProjectDetail, Team, NotFound |
| `src/parts/` | Page sections: Header, Hero, Service, Portfolio, Advantage, Testimonial, Discuss, Footer, ... |
| `src/elements/` | Button and Form components |
| `src/json/landingPageData.js` | Site content |
