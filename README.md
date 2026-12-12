# Decode – Free Next.js Admin Dashboard Template

A free, dark-themed **Next.js 14 admin dashboard template** (App Router, React 18, TypeScript 5) with 34 pages, 100+ UI components and Chart.js charts. The download is the compiled static export, so it runs on any web server with no Node.js install.

![Decode – Free Next.js Admin Dashboard Template](screenshots/cover.webp)

**[Live demo](https://demo.mycreativetemplates.com/free-templates/decode/)** · **[Download free](https://mycreativetemplates.com/template/free-next-js-admin-template/?utm_source=github&utm_medium=readme&utm_campaign=decode)** · **[Upgrade to ApexSuite (Next.js source)](https://mycreativetemplates.com/template/next-js-14-admin-dashboard/?utm_source=github&utm_medium=readme&utm_campaign=decode-upgrade)**

## Screenshots

![Decode Next.js admin dashboard – analytics screen](screenshots/dashboard.png)

Click through every page in the **[live demo](https://demo.mycreativetemplates.com/free-templates/decode/)**.

## Quick start

The free download is the static export of the Next.js app: plain HTML, CSS and JavaScript files. There is no `npm install` step.

1. [Download the zip](https://mycreativetemplates.com/template/free-next-js-admin-template/?utm_source=github&utm_medium=readme&utm_campaign=decode) and unzip it.
2. The build uses the base path `/free-templates/decode/`, so serve the files from a folder with that path:

   ```bash
   mkdir -p site/free-templates
   cp -r decode site/free-templates/decode
   npx serve site          # or: cd site && python -m http.server 8080
   ```

3. Open `http://localhost:3000/free-templates/decode/` (or port 8080 for Python).
4. Change the colour tokens in `css/style.css`, then connect the forms and tables to your API.

Want to edit the React components and build it yourself? That needs the Next.js source code, which comes with [ApexSuite](https://mycreativetemplates.com/template/next-js-14-admin-dashboard/?utm_source=github&utm_medium=readme&utm_campaign=decode-upgrade) (see the comparison below).

## Folder structure

```text
decode/
├── index.html          # Analytics dashboard
├── elements/           # 10 UI element pages (buttons, cards, modals, forms, tables…)
├── charts/             # Bar & line, pie & doughnut charts
├── pages/              # 16 app pages (calendar, mail, chat, invoice, file manager…)
├── auth/               # Login, register, forgot password
├── error/              # 404 and 500 pages
├── css/style.css       # Colour tokens and theme
├── js/main.js          # Dropdowns, modals, tabs, form validation
├── _next/              # Compiled Next.js assets
└── icon.svg
```

Each route is its own folder with an `index.html`, so you can copy single pages into another project.

## Features

- 34 pages: dashboard, 10 element pages, 2 chart pages, 16 application pages, 3 auth pages, 2 error pages
- 100+ reusable UI components and 15 Chart.js charts
- Dark theme with a light sidebar and 7 accent colours
- Working dropdowns, modals (backdrop close and Escape), tabs, accordions, live form validation and a password strength meter
- Apps: todo list, mail read/unread and star, chat with typing indicator, gallery lightbox, notifications
- Responsive from 1920px down to 320px; deploys to Netlify, Vercel, S3, Apache or Nginx

## Free vs Pro

| | **Decode** (free) | **[ApexSuite](https://mycreativetemplates.com/template/next-js-14-admin-dashboard/?utm_source=github&utm_medium=readme&utm_campaign=decode-upgrade)** (from $24) | **[Liner](https://mycreativetemplates.com/template/liner-vue-admin-template/?utm_source=github&utm_medium=readme&utm_campaign=decode-upgrade)** (from $49) |
|---|---|---|---|
| Stack | Next.js 14 static export | Next.js 14 App Router, React 18, TypeScript | React 18, Next.js 16, Vue 3 and Bootstrap 5 HTML versions |
| Pages | 34 | 98 routes | 60+ in every version |
| Editable source code | No (compiled files) | Yes | Yes |
| Light and dark mode | Dark only | Toggle, URL parameter and saved choice | Yes, plus settings panel |
| SaaS, CRM and ecommerce screens | Sample dashboard | Dedicated screens | Dedicated screens |
| Documentation | Product page | Included | Included |
| Updates | Free | Free lifetime updates | Free lifetime updates |
| Support | – | 6 months email support | 6 months email support |
| Licence | Free licence | Single, Multiple, Extended or Business | Single, Multiple, Extended or Business |
| Money-back guarantee | – | 30 days | 30 days |

Paid templates get 10% off automatically at checkout, or 15% off when you buy two or more different templates.

## Who it's for

Developers who want a free **Next.js admin template**, **React admin dashboard**, **dark mode dashboard UI**, **TypeScript admin panel** or **Chart.js dashboard** to prototype a SaaS app, CRM, analytics tool or internal tool.

## Licence

The template files are in this repository's [Releases](https://github.com/mycreativetemplates29/decode-nextjs-admin-dashboard/releases/latest) as a zip, and are also a free download from the product page. They are free to use under the MyCreativeTemplates licence: https://mycreativetemplates.com/license-agreement/ (see [LICENSE.md](LICENSE.md)). It is not open source.

## More templates

- [Free admin templates](https://mycreativetemplates.com/free-templates/admin/?utm_source=github&utm_medium=readme&utm_campaign=decode)
- [Next.js admin templates](https://mycreativetemplates.com/templates/admin/nextjs/?utm_source=github&utm_medium=readme&utm_campaign=decode)

Made by Codeflicks Technology, Jaipur – [mycreativetemplates.com](https://mycreativetemplates.com/)
