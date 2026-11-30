# Umer Karachiwala, portfolio

Source for my personal site, live at https://umer-karachiwala.com/.

The site has five pages: Home, Work, Experience, About and Contact. Most of the copy (projects, roles, links) lives in `src/content.ts`, so updating the site usually means editing that one file.

## Stack

- React 18 and TypeScript, built with Vite
- Tailwind CSS
- A small client-side router in `src/pages.ts` (clean paths like `/work`; old `/#/work` links still resolve)
- Vercel Analytics
- One Vercel serverless function, `api/notify.ts`, which sends an email through Gmail SMTP with Nodemailer when it receives a POST

## Project layout

```
src/
  App.tsx          page switching and history handling
  pages.ts         page list and path-to-page mapping
  content.ts       site copy and links
  components/      Hero, Work, Experience, About/Contact, Topbar, shared UI
api/
  notify.ts        Vercel function (needs EMAIL_USER and EMAIL_PASS)
public/            favicons, Open Graph image, CV PDF
vercel.json        rewrites every non-API path to index.html
```

## Run locally

You need Node.js 18 or newer.

```sh
git clone git@github.com:Umer-2612/Umer_Portfolio.git
cd Umer_Portfolio
npm install
npm run dev        # http://localhost:8080
```

Other scripts:

```sh
npm run build      # production build into dist/
npm run preview    # serve the production build
npm run lint       # ESLint
```

`npm run dev` only serves the frontend. To run the `api/` function locally, use `vercel dev` with `EMAIL_USER` and `EMAIL_PASS` set.

## Deployment

The site is hosted on Vercel, which is connected to this repository and deploys `main` to production on every push. `vercel.json` rewrites every path except `/api/`, `/assets/` and `/_vercel/` to `index.html`, so a direct link to `/work` or `/contact` loads the right page.

`EMAIL_USER` and `EMAIL_PASS` are set as Vercel environment variables and are not committed.
