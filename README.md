# Maria Adams — Portfolio

A static portfolio website built with HTML and Tailwind CSS via the Tailwind CDN.

## Deploy to Vercel

1. In Vercel, choose **Add New → Project** and import this repository.
2. Select **Other** as the Framework Preset.
3. Leave the Build Command and Install Command empty. Set the Output Directory to `.` (the repository root) if Vercel asks for one.
4. Deploy.

`vercel.json` routes the site root (`/`) to the portfolio page, so no build step or package manager is required. The site uses Google Fonts and the Tailwind CDN, which are loaded from external services in the visitor’s browser.
