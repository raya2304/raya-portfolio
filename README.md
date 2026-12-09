# Raya SB — Portfolio V3
React, Vite, Tailwind CSS. No backend or secrets needed.

## Run on Windows
Install Node.js 22 LTS, extract ZIP, open the folder containing package.json in VS Code. In Terminal run `npm install`, then `npm run dev`. Open the displayed localhost URL. Run `npm run build` and `npm run preview` to check the production build.

## Deploy to Vercel
Create a GitHub repository and upload the contents of this folder (including src and public). Do not upload node_modules. Sign in to Vercel, Add New > Project, import the repository, select Vite, use `npm run build` and output directory `dist`, then Deploy. No environment variables needed. The free subdomain is assigned by Vercel. Subsequent Git pushes redeploy.

## Customize
Edit `src/data.js`: profile photo, email, phone, GitHub, LinkedIn, resume, project image paths, demo and repo URLs, status and skills. Put your photograph and screenshots in `public/images/`, and resume PDF in `public/`. Example photo path `/images/raya.jpg`, resume `/resume.pdf`. Set contactIsPlaceholder to false only after replacing all dummy contact information. Empty project links intentionally show pending rather than broken links. Change planned projects to Completed only when actually finished. All included SVGs are original illustrative mockups, not screenshots of completed applications. Replace them and update the sample screenshot labels in `src/app.js` when ready. Update About and project count in app.js when your experience changes.

## Verification
Node syntax check passed. Chromium offline component harness (locally available React 16, CSS without Tailwind import, inline image data) passed: six project cards, seven filters, details expand/collapse, theme toggle, seven images, mobile menu, no horizontal overflow at 390/768/1440 px, no uncaught page errors. This is not a production Vite build test. npm registry DNS and browser navigation are blocked in the authoring environment; React 19/Tailwind build, theme persistence across reloads, actual Vercel deployment and cross-browser testing remain unverified. Run the production commands above before publishing.
