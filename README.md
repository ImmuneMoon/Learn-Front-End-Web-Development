# 🎨 Learn Front-End Web Development

![Core: HTML, CSS, JavaScript](https://img.shields.io/badge/Core-HTML%20%7C%20CSS%20%7C%20JavaScript-E34F26?logo=html5&logoColor=white)
![Frameworks: React, Next.js, Vue, Angular](https://img.shields.io/badge/Frameworks-React%20%7C%20Next.js%20%7C%20Vue%20%7C%20Angular-61DAFB?logo=react&logoColor=black)
![TypeScript 7](https://img.shields.io/badge/TypeScript-7.0-3178C6?logo=typescript&logoColor=white)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/Learn-Front-End-Web-Development?label=updated)](https://github.com/ImmuneMoon/Learn-Front-End-Web-Development/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](Learn-Front-End-Web-Development.pdf)**

## 📖 Overview
**Learn Front-End Web Development** is a learning path for the part of the web that runs in the browser: what people see, click and read. It follows one order: HTML, then CSS, then a CSS framework once plain CSS feels comfortable, then JavaScript, then the tools and frameworks built on top of it (Node.js, Vite, TypeScript, React, Next.js, Vue and Angular).

For each step, you'll find what it is, when to learn it, and where to learn it, with official links and current version facts. It also covers what beginners often skip: accessibility, responsive design, browser developer tools, and web performance. It finishes with design resources and places to find projects.

## ⚠️ Important Notes
* **Versions move fast.** Version numbers here are current as of November 2026. Before you install anything, check the project's own site, and prefer its docs over older videos and blog posts.
* **Older tutorials still work for the basics, but not always for setup.** HTML, CSS and JavaScript fundamentals age well. Setup steps for Tailwind CSS, React and Next.js have changed a lot since 2023, so follow the current official docs for those.
* **Don't take on too much at once.** Learn one thing to a basic level, build something with it, then move on.
* **Keep your frameworks updated.** React Server Components had a critical security flaw in December 2025 that was fixed in patched releases (Section 11). Updating your dependencies is part of the job.

## 🚀 How to Use
Download the PDF above, or read on below. If you're brand new, read Sections 1 and 2, then work through Sections 3 to 9 in order. Sections 10 and 11 are for when you've started React. Dip into Sections 12 to 16 at any point; they apply from your very first page.

This guide works alongside the other web development guides:
* [Learn Web Development: Start Here](https://github.com/ImmuneMoon/Learn-Web-Development-Start-Here) - How web apps work, choosing a path, free courses, editors, and the five steps in full.
* [Learn Back-End Web Development](https://github.com/ImmuneMoon/Learn-Back-End-Web-Development) - Servers, databases, APIs and back-end languages.
* [Full-Stack Web Development and Stacks](https://github.com/ImmuneMoon/Full-Stack-Web-Development-and-Stacks) - Putting front end and back end together, and stacks such as MERN, MEAN and T3.
* [Web Developer Careers, Portfolio and Freelancing](https://github.com/ImmuneMoon/Web-Developer-Careers-Portfolio-and-Freelancing) - Portfolios, job hunting and freelancing, and [projects that show real skill](https://github.com/ImmuneMoon/Web-Developer-Careers-Portfolio-and-Freelancing#2-projects-that-show-real-skill).
* [Learning How to Learn Programming](https://github.com/ImmuneMoon/Learning-How-to-Learn-Programming) - Study habits, escaping tutorial hell, and planning projects.
* [Computer Science Fundamentals](https://github.com/ImmuneMoon/Computer-Science-Fundamentals) - Data structures, algorithms and Big O.
* [Coding Practice and Interview Prep](https://github.com/ImmuneMoon/Coding-Practice-and-Interview-Prep) - Challenge sites such as CSS Battle, Frontend Mentor and devChallenges, and interview prep.
* [Open Source and Developer Communities](https://github.com/ImmuneMoon/Open-Source-and-Developer-Communities) - Contributing to open source, communities, and using AI assistants responsibly.

And these tool guides:
* [Python and Node Tool Environments](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments) - Installing and managing Node.js and npm.
* [Safer Package Installs with npm and pip](https://github.com/ImmuneMoon/Safer-Package-Installs-npm-and-pip) - Installing packages without inviting trouble.
* [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) - Terminal basics, Git, and installing Node.js, Git and VS Code with winget.
* [Building Firebase Apps in Google Antigravity IDE](https://github.com/ImmuneMoon/Building-Firebase-Apps-in-Google-Antigravity-IDE) - A real Next.js project, from setup to deployment.

---

<!-- guide:start -->

## Contents

1. [What Front-End Development Is](#1-what-front-end-development-is)
2. [The Five Steps](#2-the-five-steps)
3. [HTML](#3-html)
4. [CSS](#4-css)
5. [CSS Frameworks: Bootstrap and Tailwind](#5-css-frameworks-bootstrap-and-tailwind)
6. [JavaScript](#6-javascript)
7. [Node.js, npm and Vite: Your Tooling](#7-nodejs-npm-and-vite-your-tooling)
8. [TypeScript](#8-typescript)
9. [React, Next.js, Vue and Angular](#9-react-nextjs-vue-and-angular)
10. [State Management in React Today](#10-state-management-in-react-today)
11. [Server Components: Where React's New Direction Ended Up](#11-server-components-where-reacts-new-direction-ended-up)
12. [Accessibility](#12-accessibility)
13. [Responsive Design and Browser DevTools](#13-responsive-design-and-browser-devtools)
14. [Web Performance](#14-web-performance)
15. [Design Resources](#15-design-resources)
16. [Projects to Build](#16-projects-to-build)
17. [Common Mistakes](#17-common-mistakes)
18. [Sources](#18-sources)

---

## 1. What Front-End Development Is

The front end is everything that runs in the user's browser. Three languages do the work, each with its own job:

| Language | Its job | Think of it as |
|---|---|---|
| **HTML** | The content and its structure: headings, paragraphs, links, images, forms | The skeleton |
| **CSS** | How it looks: colors, fonts, spacing, layout, and how it adapts to screen sizes | The skin and clothes |
| **JavaScript** | What it does: reacting to clicks, loading data, updating the page | The muscles |

Everything else in this guide (frameworks, TypeScript, build tools) is built on those three. That's why the path starts with them.

The back end is the part that runs on a server: databases, accounts, payments. To see how the two halves fit together, watch [Everything You NEED to Know About WEB APP Architecture](https://youtu.be/sDlCSIDwpDs) (ForrestKnight), or read [Start Here](https://github.com/ImmuneMoon/Learn-Web-Development-Start-Here). The video follows one click on YouTube from the browser (client) to the server and database and back, then sorts architectures into comparable groups: client-server versus peer-to-peer; one-, two-, three- and n-tier setups, depending on how many machines the pieces live on; and monoliths versus microservices versus serverless functions, using an online shop as the example. It's hard on monoliths. In practice, many experienced developers suggest starting with one and splitting it up only when you need to (see Martin Fowler's [MonolithFirst](https://martinfowler.com/bliki/MonolithFirst.html)), and a single app is exactly right for your first projects.

### The path at a glance

| Stage | Learn | Move on when |
|---|---|---|
| 1 | **HTML** | You can mark up a page with the right elements, without styling |
| 2 | **CSS** | You can lay out a page with Flexbox and Grid that works on a phone and a laptop |
| 3 | **A CSS framework** (Bootstrap or Tailwind) | Optional. Once plain CSS is comfortable |
| 4 | **JavaScript** | You can change the page in response to clicks and load data with `fetch` |
| 5 | **Node.js, npm and Vite** | You can create a project and run it locally |
| 6 | **TypeScript** | You can add types to your own JavaScript |
| 7 | **One framework** (React, then Next.js, or Vue or Angular) | You've built a few small apps with it |

HTML and CSS are where you start. For front-end roles in 2026, plan on JavaScript, Git and one framework too: [roadmap.sh's front-end roadmap](https://roadmap.sh/frontend) lists HTML, CSS and JavaScript first, followed by accessibility, Git, responsive design, frameworks, performance and TypeScript.

---

## 2. The Five Steps

These apply to every language and tool in this guide:

1. **Learn a language to a basic proficiency.**
2. **Build basic applications and projects** with it.
3. **Learn the libraries, frameworks and runtime environments** related to the language.
4. **Build more complex projects** that use frameworks and more than one language. By now you should be familiar with Git and GitHub, and keep each project in its own repository.
5. **Create a portfolio website** that shows your work, and pursue your career.

Two pieces of advice apply everywhere:

* **You can learn in any order,** but don't take on too many things at once.
* **Build, don't just watch.** Each step ends in a project, not a finished video.

[Start Here](https://github.com/ImmuneMoon/Learn-Web-Development-Start-Here#3-the-five-recommended-steps) covers the five steps in more depth, with [free curricula compared](https://github.com/ImmuneMoon/Learn-Web-Development-Start-Here#4-free-curricula-compared) so you can pick a main course, and [Learning How to Learn Programming](https://github.com/ImmuneMoon/Learning-How-to-Learn-Programming) covers how to study without getting stuck in tutorials.

---

## 3. HTML

**What it is:** HyperText Markup Language, the structure of every web page. HTML is a "living standard", maintained by the WHATWG and updated continuously rather than in numbered versions. When people say "HTML5", they just mean modern HTML.

**When to learn it:** First. It's quick to start, and everything else depends on it.

**What to focus on:**
1. The page skeleton: `<!doctype html>`, `<html lang="en">`, `<head>` and `<body>`.
2. Text: headings `<h1>` to `<h6>` in order, paragraphs and lists.
3. Links and images, including `alt` text.
4. **Semantic elements:** `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`. They tell browsers, search engines and screen readers what each part is. This matters for accessibility (Section 12).
5. Forms: `<form>`, `<label>`, `<input>` and `<button>`.

A minimal page:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My first page</title>
</head>
<body>
  <header>
    <nav><a href="/">Home</a></nav>
  </header>
  <main>
    <h1>Hello</h1>
    <p>This is my first page.</p>
  </main>
</body>
</html>
```

The `viewport` line tells phones not to shrink the page to a tiny desktop view. You'll need it for responsive design (Section 13).

**Where to learn it:**
* [MDN: Structuring content with HTML](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content), part of MDN's free [Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development) course. MDN is the most trusted reference for HTML, CSS and JavaScript.
* [web.dev: Learn HTML](https://web.dev/learn/html), Google's free course.
* [The Odin Project: Foundations](https://www.theodinproject.com/paths/foundations/courses/foundations), free, with HTML, CSS and JavaScript basics and projects.
* [freeCodeCamp](https://www.freecodecamp.org/learn), a free nonprofit curriculum with certifications.

---

## 4. CSS

**What it is:** Cascading Style Sheets, which control how HTML looks and how it's laid out.

**When to learn it:** Right after (or alongside) HTML. Spend real time here. Good CSS is what makes a project look professional, and it's where many beginners rush.

**What to focus on:**
1. Selectors, the cascade and specificity: why one rule wins over another.
2. The **box model**: content, padding, border and margin.
3. Units: `rem`, `%`, `vw` and `vh`, not just `px`.
4. **Flexbox** for rows and columns, and **Grid** for two-dimensional layouts.
5. Media queries, for changing the layout at different screen widths.
6. Custom properties (CSS variables), such as `--brand-color: #1d4ed8;`.

**Where to learn it:**
* [MDN: CSS styling basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics) and [MDN: CSS layout](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout).
* [web.dev: Learn CSS](https://web.dev/learn/css).
* [Kevin Powell on YouTube](https://www.youtube.com/@KevinPowell), whose channel focuses on CSS.
* **Pratham's thread, "18 threads covering a wide range of topics in CSS, JavaScript, and React"** (September 2022). It links to his threads on CSS positioning, z-index, Flexbox, Grid, media queries, responsive sites and animations, plus JavaScript and React basics. Read it [on X](https://x.com/Prathkum/status/1575538923060723713) or on [Thread Reader App](https://threadreaderapp.com/thread/1575538923060723713). It's from 2022, so treat its React posts as background and check setup steps against react.dev.

---

## 5. CSS Frameworks: Bootstrap and Tailwind

**What they are:** Ready-made CSS that saves you writing the same styles again and again.

**When to learn them:** Once you're comfortable with plain ("vanilla") CSS. A framework speeds you up, but when something looks wrong, you'll still need real CSS to fix it. You don't need both. Pick one.

| | Bootstrap | Tailwind CSS |
|---|---|---|
| **Style** | Ready-made components: add `class="btn btn-primary"` and get a styled button | Small utility classes you combine: `class="px-4 py-2 rounded bg-blue-600 text-white"` |
| **Good for** | Getting a consistent, decent-looking site quickly | Custom designs without writing separate CSS files |
| **Current version** | **5.3.x** for production (5.3.8, August 2025). **Bootstrap 6** is in alpha (October 2026) | **v4**, currently 4.3 (May 2026) |
| **Docs** | [getbootstrap.com](https://getbootstrap.com/docs/5.3/getting-started/introduction/) | [tailwindcss.com](https://tailwindcss.com/docs/installation/using-vite) |

### Bootstrap: what to know now
* **Use 5.3 for real projects.** Bootstrap 5 doesn't need jQuery.
* **Bootstrap 6 is an alpha,** released on October 8, 2026. Its announcement warns that things can still change meaningfully before beta. It needs newer browsers (Chrome and Edge 130, Firefox 132, Safari 18), its JavaScript plugins are ES modules only, and some class names change: responsive classes move to a prefix, so `.d-md-none` becomes `.md:d-none`. The Bootstrap team says Bootstrap 5 remains supported, with a 5.4 release still to come.

### Tailwind CSS v4: what changed
Tailwind v4.0 came out on January 22, 2025 as a ground-up rewrite. Many tutorials still show the v3 setup, so this is the part most likely to trip you up:

| Then (v3) | Now (v4) |
|---|---|
| Three lines: `@tailwind base;`, `@tailwind components;`, `@tailwind utilities;` | One line: `@import "tailwindcss";` |
| Configuration in `tailwind.config.js` | Configuration in your CSS, with `@theme`. A JavaScript config only loads if you point to it with `@config` |
| A `content` list of files to scan | Your files are found automatically. Add extra sources with `@source` |
| Usually set up through PostCSS | A first-party Vite plugin, `@tailwindcss/vite`, is the fastest option. PostCSS still works |
| Supported older browsers | Needs Safari 16.4+, Chrome 111+ and Firefox 128+. For older browsers, Tailwind says to stay on v3.4 |

Your design tokens now live in your CSS, and they're also available as normal CSS variables:

```css
@import "tailwindcss";

@theme {
  --color-brand: #1d4ed8;
  --font-display: "Inter", sans-serif;
}
```

That gives you classes like `bg-brand` and `font-display`. To move an existing v3 project, Tailwind provides an upgrade tool, which needs Node.js 20 or newer. Run it in a new Git branch and review the changes:

```powershell
npx @tailwindcss/upgrade
```

Run it in PowerShell opened in your project's folder: in File Explorer, open the folder that holds `package.json`, click in the address bar at the top, type `powershell`, and press **Enter**. `npx` downloads a package's tool for this one run and starts it; `@tailwindcss/upgrade` is Tailwind's upgrade tool.
- **The first question:** npx asks `Need to install the following packages:`, names the package, then `Ok to proceed? (y)`. Type `y` and press **Enter** to download and run it; anything else cancels.
- **Went well:** it lists the files it changes and finishes back at the prompt (unsure of the exact wording). Review the changes in your editor or with Git before you keep them.
- **If you see** a message that the Git directory isn't clean: you have unsaved changes in Git. Commit or stash them first, as the step above says, then run it again.
- **The window:** it can be closed once you're back at the prompt.

---

## 6. JavaScript

**What it is:** The programming language of the browser. It makes pages interactive, and with Node.js (Section 7) it also runs outside the browser.

**When to learn it:** Once you can build and style a static page. JavaScript is a full programming language, so expect this stage to take the longest.

**What to focus on, in order:**
1. Variables, types, conditions, loops, functions, arrays and objects.
2. **The DOM:** finding elements and changing them, such as `document.querySelector('button')`.
3. **Events:** responding to clicks, typing and form submits.
4. **Fetching data:** `fetch()`, JSON, and `async` / `await`.
5. **Modules:** `import` and `export`, which every framework uses.
6. Debugging with the browser's **Console** and **Sources** panels (Section 13).

**Where to learn it:**
* [MDN: Dynamic scripting with JavaScript](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting).
* [web.dev: Learn JavaScript](https://web.dev/learn/javascript).
* [The Odin Project: Foundations](https://www.theodinproject.com/paths/foundations/courses/foundations), whose JavaScript projects include Rock Paper Scissors, Etch-a-Sketch and a calculator.

> **Learn vanilla JavaScript before a framework.** React, Vue and Angular are all JavaScript underneath. If you don't know what a function, an array method or a promise does, framework errors will be very hard to read.

---

## 7. Node.js, npm and Vite: Your Tooling

### Node.js
**What it is:** A runtime that runs JavaScript outside the browser. As a front-end developer, you mostly use it for **tools**: installing packages, running a local development server, and building your site for production. (On the back end, Node.js also runs servers. See the [back-end guide](https://github.com/ImmuneMoon/Learn-Back-End-Web-Development).)

**When to learn it:** As soon as you want to use a framework, a package or Tailwind's build tools. You don't need it for plain HTML, CSS and JavaScript.

**Which version:** Always use an **LTS** (long-term support) release. In November 2026, **Node.js 26 ("Lithium")** is the latest LTS, and Node.js 24 is still supported. From Node.js 27, there'll be one major release a year, and every release will become LTS.

**npm** (the Node package manager) is installed with Node.js. It downloads packages and runs your project's scripts from `package.json`. npm's own docs recommend installing Node.js with a **version manager**, so you can switch versions without permission errors. The [Python and Node Tool Environments](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments) guide walks you through it, and the [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) covers installing Node.js with winget.

> **Packages are other people's code running on your PC.** Before installing anything, read [Safer Package Installs with npm and pip](https://github.com/ImmuneMoon/Safer-Package-Installs-npm-and-pip). Check names carefully, since look-alike packages are a common attack.

### Vite
**What it is:** A fast build tool and development server. It creates a project, serves it locally with instant reloads while you work, and bundles it for production. It's currently **Vite 8**, and it needs Node.js 20.19+ or 22.12+.

**When to learn it:** When you start your first project with npm packages, TypeScript or a framework. Vite has templates for plain JavaScript (`vanilla`), TypeScript (`vanilla-ts`), React (`react`, `react-ts`), Vue (`vue`, `vue-ts`), Svelte and more.

Open PowerShell first: press the **Windows key**, type `powershell`, and press **Enter**. It opens in your user folder, so the project is made there. To make it somewhere else, open that folder in File Explorer, click in the address bar at the top, type `powershell`, and press **Enter** instead. Use the same window for every step below.

1. Check that Node.js and npm are installed:
   ```powershell
   node --version
   npm --version
   ```
   Each prints the installed version number.
   - **Went well:** `node --version` prints a version starting with `v`, such as `v26` and more digits; `npm --version` prints a number such as `11` and more digits.
   - **If you see** "The term 'node' is not recognized" (or `npm`): Node.js isn't installed, or this window opened before it was. Install it (see the guides above), close PowerShell, open a new window, and try again.
   - **If you see** "npm.ps1 cannot be loaded because running scripts is disabled": see [Section 7 of the Python and Node Tool Environments guide](https://github.com/ImmuneMoon/Python-and-Node-Tool-Environments#7-activate-a-venv-and-the-powershell-script-error) for PowerShell's script setting.
2. Create a project. This one uses plain TypeScript, with no framework:
   ```powershell
   npm create vite@latest my-site -- --template vanilla-ts
   ```
   `npm create vite@latest` downloads and runs Vite's project creator. `my-site` is the new project's folder name, and everything after the lone `--` is passed to the creator: `--template vanilla-ts` picks the plain TypeScript template, so it doesn't ask you to choose one.
   - **The questions:** npm may first ask `Need to install the following packages:`, then `Ok to proceed? (y)`. Type `y` and press **Enter**. The creator may then ask whether to install and start the project now (unsure of the exact wording and of any other questions in your version). Yes means it runs step 3 for you; no means you run step 3 yourself.
   - **Went well:** it says it's scaffolding the project in your `my-site` folder, then `Done. Now run:` with the step 3 commands listed (unsure of the exact wording).
   - **The window:** keep it open for step 3.
3. Install its packages and start the development server:
   ```powershell
   cd my-site
   npm install
   npm run dev
   ```
   If the create step offered to install and start the project for you and you said yes, it's already running.

   `cd my-site` moves into the new project's folder. `npm install` downloads the packages listed in its `package.json` into a `node_modules` folder. `npm run dev` runs the project's `dev` script, which starts Vite's development server.
   - **Went well:** `npm install` ends with `added` and a number of packages, then `found 0 vulnerabilities`. `npm run dev` prints `VITE` with its version and `ready in` a few hundred milliseconds, then a `Local:` line with an address such as `http://localhost:5173/`.
   - **If you see** `Cannot find path` after `cd my-site`: step 2 didn't make the folder here. Check which folder the prompt shows, and run step 2 again.
   - **If you see** `Missing script: "dev"`: you're not in the project's folder. Run `cd my-site` first.
   - **The window:** keep it open while you work. Closing it stops the server.
4. Open the local address it prints in your browser. Edit a file and save it, and the page updates.

   Copy the `Local:` address from PowerShell (select it and press **Enter**, or hold **Ctrl** and click it), open your web browser, click in the address bar, paste it, and press **Enter**.
5. When you're done, press `Ctrl` + `C` in the terminal to stop the server.

   PowerShell may ask `Terminate batch job (Y/N)?`: type `Y` and press **Enter**. Once you're back at the prompt, the window can be closed. Next time, open PowerShell, `cd` into `my-site`, and run `npm run dev` again.

On macOS and Linux, the commands are the same in Terminal.

---

## 8. TypeScript

**What it is:** In its own words, "JavaScript with syntax for types". You describe what shape your data has, and TypeScript catches mistakes before your code runs:

```ts
type Product = { name: string; price: number };

function total(items: Product[]): number {
  return items.reduce((sum, item) => sum + item.price, 0);
}

total([{ name: 'Mug', price: '12' }]); // Error: '12' is a string, not a number
```

Browsers don't run TypeScript directly. Your tools (Vite, Next.js, Angular) turn it into JavaScript.

**Why it's now standard for front-end work:**
* **It's the most-used language on GitHub.** GitHub's Octoverse 2025 report says TypeScript overtook both Python and JavaScript by monthly contributors in August 2025. GitHub also notes that nearly every major front-end framework now sets up new projects with TypeScript by default.
* **The tools default to it.** `create-next-app`'s recommended defaults turn TypeScript on. Angular's own docs expect you to know TypeScript. Vite offers a `-ts` version of every template. Bootstrap 6's source has moved to TypeScript.
* **It's much faster now.** **TypeScript 7.0** (July 8, 2026) is a native rewrite in Go. Microsoft reports full builds typically 8 to 12 times faster than TypeScript 6. It also turns on `strict` checking by default. TypeScript 7.1 is in beta. A few editor integrations for Vue, Svelte, Astro and Angular templates were still catching up with 7.0 at launch, so if your editor misbehaves, check your framework's notes.

**When to learn it:** After you're comfortable with JavaScript basics, and before or alongside your first framework. You don't need to learn everything first. Start by adding types to function parameters and objects.

**Where to learn it:** The [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html), on the official site.

---

## 9. React, Next.js, Vue and Angular

**When to learn them:** Only once you're proficient in vanilla JavaScript. **Pick one and stick with it** for a few projects. The ideas (components, props, state) carry over to the others.

**Which one first?** If you don't have a reason to pick another, React is a sensible default. It's what [MDN's frameworks module](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Frameworks_libraries) teaches, and Next.js builds on it. If a job or team you're aiming for uses Vue or Angular, learn that instead.

| | What it is | Current version (Nov 2026) | Learn it at |
|---|---|---|---|
| **React** | A library for building interfaces from components | **19.3** (September 9, 2026) | [react.dev/learn](https://react.dev/learn) |
| **Next.js** | A full framework built on React: routing, server rendering, data loading | **16.4** (October 6, 2026) | [nextjs.org/learn](https://nextjs.org/learn) |
| **Vue** | "The Progressive JavaScript Framework", easy to add to a page bit by bit | **3.5** (3.6 is a release candidate) | [vuejs.org/guide](https://vuejs.org/guide/introduction.html) |
| **Angular** | Google's full framework, built around TypeScript | **22** (June 3, 2026) | [angular.dev/tutorials](https://angular.dev/tutorials) |

### React
* **React now recommends starting with a framework,** such as Next.js or React Router, or Expo for mobile apps. To build without one, it suggests a build tool such as Vite (`npm create vite@latest`, then pick React).
* **Create React App is gone.** The React team sunset it in February 2025, so skip tutorials that start with `create-react-app`.
* **React Compiler 1.0** (October 2025) automatically handles many of the performance tweaks people used to write by hand.
* **React now has its own foundation.** Since February 2026, it's hosted by the React Foundation under the Linux Foundation.

### Next.js
* Next.js 16 (October 2025) made **Turbopack** the default bundler, and 16.4 is the latest release.
* It needs **Node.js 20.9** or newer. Create a project with its recommended defaults (TypeScript, Tailwind CSS, ESLint and the App Router):
  ```powershell
  npx create-next-app@latest my-app --yes
  cd my-app
  npm run dev
  ```
  Then open `http://localhost:3000`.

  Run these in PowerShell, opened the same way as for Vite in Section 7. `npx create-next-app@latest` downloads and runs Next.js's project creator; `my-app` is the new folder's name, and `--yes` takes the recommended defaults instead of asking each setup question. `cd my-app` moves into it, and `npm run dev` starts the development server.
  - **The first question:** npx may ask `Need to install the following packages:`, then `Ok to proceed? (y)`. Type `y` and press **Enter**.
  - **Went well:** the creator ends with a line starting `Success! Created my-app`. `npm run dev` prints a `Local:` line with `http://localhost:3000`, then `Ready in` and a time, such as `✓ Ready in 2.2s`. Open your web browser, type `localhost:3000` in the address bar, and press **Enter** to see the starter page.
  - **If you see** a message that the Node.js version is too old: install a current LTS release (Section 7) and try again.
  - **If you see** that port 3000 is in use: Next.js picks another port and prints it on the `Local:` line. Use that address instead.
  - **The window:** keep it open while you work; closing it, or pressing **Ctrl+C**, stops the server.
* The **App Router** is how Next.js uses React Server Components. Section 11 explains them.
* **A real project:** [Building Firebase Apps in Google Antigravity IDE](https://github.com/ImmuneMoon/Building-Firebase-Apps-in-Google-Antigravity-IDE) builds and deploys an actual Next.js app with Firebase.

### Vue
* Vue 3 is the only supported version. **Vue 2 reached end of life on December 31, 2023**, so skip Vue 2 tutorials.
* Start with Vite's `vue-ts` template, or follow the official guide.

### Angular (with TypeScript)
* Angular uses TypeScript throughout. Its docs say they expect you to be familiar with HTML, CSS and TypeScript, so learn TypeScript first.
* Modern Angular uses **signals** for reactivity, so prefer recent tutorials that teach them.
* From version 22, Angular releases a **major version every 12 months** (it used to be every 6). Each version gets active support, then long-term support (LTS). Check the [releases page](https://angular.dev/reference/releases) for dates.
* The MEAN stack (MongoDB, Express, Angular and Node.js) is covered in [Full-Stack Web Development and Stacks, Section 4](https://github.com/ImmuneMoon/Full-Stack-Web-Development-and-Stacks#4-mean-and-mern).

---

## 10. State Management in React Today

"State" is any data that changes while your app runs: what's typed in a form, which tab is open, the signed-in user, a list loaded from a server.

In 2022, many teams added **Redux** to every React app by default. That's changed. Today, most apps start with what React has built in and add a library only for a specific problem.

| What you're storing | Use | Example |
|---|---|---|
| Data one component needs | **`useState`**, or **`useReducer`** for complex update logic | Whether a menu is open |
| Data a few nearby components share | **Lift state up** to their closest shared parent, and pass it down as props | Which accordion panel is open |
| Data many components read, which changes rarely | **Context** (`createContext` and `useContext`), combined with a reducer as it grows | Theme, language, signed-in user |
| Data that comes from a server | **TanStack Query**, or in Next.js's App Router, load it in a Server Component (Section 11) | A product list, search results |
| Large, frequently changing app-wide data with complex rules | **Redux Toolkit** | A big editor or dashboard worked on by a team |

### Built-in state and context
React's own [Managing State](https://react.dev/learn/managing-state) chapter teaches all of this using only built-in features, and no external libraries. Start there.

### Server data: TanStack Query
Data from a server behaves differently from data you create in the browser. It's stored remotely, other people can change it, and your copy can go out of date. TanStack Query (currently v5) handles fetching, caching, refreshing and updating it for you, which removes a lot of hand-written loading code:

```tsx
import { useQuery } from '@tanstack/react-query';

function Todos() {
  const { data, isPending, error } = useQuery({
    queryKey: ['todos'],
    queryFn: () => fetch('/api/todos').then((res) => res.json()),
  });
  if (isPending) return <p>Loading…</p>;
  if (error) return <p>Something went wrong.</p>;
  return <ul>{data.map((t) => <li key={t.id}>{t.title}</li>)}</ul>;
}
```

It also has versions for Vue, Solid and Svelte. (The example needs a `QueryClientProvider` around your app. See the [TanStack Query docs](https://tanstack.com/query/latest/docs/framework/react/overview).)

### Redux Toolkit, when it's warranted
Redux still has a place. Its own FAQ says "Not all apps need Redux", and it's most useful when you have:
* lots of state needed in many places,
* state that updates often,
* complex update logic,
* a medium or large codebase that many people work on, or
* a need to see how state changed over time.

The Redux FAQ also advises learning React first, and waiting to learn Redux until you're comfortable with it. When you do use Redux, use **[Redux Toolkit](https://redux-toolkit.js.org/)**, which the Redux team calls its official recommended approach. Older tutorials that hand-write action types and use `createStore` are teaching the legacy style. Redux Toolkit also includes **RTK Query** for server data, if your app already uses Redux.

---

## 11. Server Components: Where React's New Direction Ended Up

In 2023, Academind's video [Why React.js is taking a new direction](https://www.youtube.com/watch?v=1LkOa7Ky2ak) explained a big shift: React was moving some components off the browser and onto the server. At the time, React Server Components were new, and most people met them through Next.js's then-new App Router. Here's where that ended up.

### What the video said, and what happened
| In 2023, the video said | Since then |
|---|---|
| Hooks are the standard way to write components; class components still work | Still true |
| React 18's concurrent features, `useTransition` and `useDeferredValue`, help the page stay responsive, but are hard to use well in small teams | Both are still part of React. Frameworks now use them for you behind the scenes, for example during navigation |
| Suspense for data fetching and Server Components are experimental, not ready for production | Both became stable in **React 19** (below) |
| Learn a "meta-framework": Next.js or Remix for React, Nuxt for Vue, AnalogJS for Angular | Still good advice. React's own docs now recommend starting with a framework. Remix has since **merged into React Router**: version 7 (December 2024) is the framework Remix was becoming |
| Moving work to the server means less `useState`, less `useEffect` and less Redux | Largely true for data loading, as Section 10 shows. You still need client state for anything interactive |

Its conclusion, that React wasn't going anywhere and was a foundation worth learning, has held up.

### React 19 made it official
**React 19** (December 5, 2024) made Server Components stable. In React's words, they "will not break between minor versions".

* **Server Components render ahead of time,** either once when you build the site or on the server for each request. Their code never goes to the browser, so it can't add to what your users download.
* **They can be `async`** and load data directly, such as reading a database or calling an API with a secret key, without a separate API route.
* **Client Components** are the interactive parts, using state, effects and event handlers. You mark them with `'use client'` at the top of the file.
* **`'use server'` is not for Server Components.** It marks **Server Functions** (also called Server Actions), which the browser can call to run code on the server, for example when a form is submitted.
* React 19 also added **Actions** for forms and data updates, with `useActionState`, `useFormStatus` and `useOptimistic` for pending states and instant feedback.

React 19.3 (September 2026) has since made **View Transitions** stable, for animating between states using the browser's built-in View Transition API.

### How Next.js's App Router uses them
In the App Router, **every page and layout is a Server Component by default.** You add `'use client'` only to the pieces that need interactivity:

```tsx
// app/page.tsx: a Server Component (the default)
import LikeButton from './like-button';
import { getPost } from '@/lib/data'; // your own data function

export default async function Page() {
  const post = await getPost(); // runs on the server only
  return (
    <main>
      <h1>{post.title}</h1>
      <LikeButton likes={post.likes} />
    </main>
  );
}
```

```tsx
// app/like-button.tsx: a Client Component
'use client';

import { useState } from 'react';

export default function LikeButton({ likes }: { likes: number }) {
  const [count, setCount] = useState(likes);
  return <button onClick={() => setCount(count + 1)}>{count} likes</button>;
}
```

The Next.js docs suggest:
* **Server Components** for loading data, using secrets such as API keys, and sending less JavaScript to the browser.
* **Client Components** for state, event handlers like `onClick`, effects, and browser-only features like `localStorage`.
* **Keep `'use client'` as low in the tree as you can.** Everything a client file imports becomes part of the browser download.
* **Keep secrets on the server.** Only environment variables that start with `NEXT_PUBLIC_` are sent to the browser. You can import the `server-only` package in a file to make the build fail if it's ever imported into client code.

### Do you have to use them?
No. React frameworks still support single-page apps and static sites, and a React app built with Vite runs entirely in the browser. Server Components are a tool for loading data and shipping less JavaScript, not a requirement.

### A security lesson
On December 3, 2025, React disclosed **CVE-2025-55182**, a critical flaw (rated 10.0) in React Server Components that let an attacker run code on the server. Patched versions of React, Next.js and other frameworks were released, followed by fixes for further, less severe issues that month. Apps whose React code doesn't use a server weren't affected. Next.js now publishes regular scheduled security releases. The lesson for learners: **when your framework announces a security release, update.** Running `npx next upgrade` updates a Next.js project. Run it in PowerShell opened in the project's folder (the one holding `package.json`), with the development server stopped. It updates Next.js and its React packages to the latest release and installs them (unsure of exactly what it prints or asks). When it's back at the prompt, run `npm run dev` and check the site still works; the window can then be closed.

---

## 12. Accessibility

**What it is:** Making sites usable by everyone, including people who use screen readers, keyboards instead of a mouse, zoom, or captions. It's part of doing the job properly, not an extra.

**When to learn it:** From your first HTML page. Most of it comes free with correct HTML, and it's much harder to add later.

### WCAG basics
The **Web Content Accessibility Guidelines (WCAG)** are the standard. The current version is **WCAG 2.2** (October 2023, updated December 2024). WCAG 3 is an early draft, so don't target it yet.
* WCAG is built on **four principles: perceivable, operable, understandable and robust.**
* Each rule (a "success criterion") has a level: **A**, **AA** or **AAA**. The [WCAG 2.2 quick reference](https://www.w3.org/WAI/WCAG22/quickref/) lets you filter by level and topic.
* A common example is **color contrast** (1.4.3, level AA): normal text needs a contrast ratio of at least **4.5:1** against its background, and large text needs **3:1**.

### Semantic HTML does most of the work
From MDN's [HTML: A good basis for accessibility](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML):

1. **Use a real `<button>` for actions, not a clickable `<div>`.** Buttons work with the keyboard (`Tab`, then `Enter` or `Space`) for free.
2. **Use headings in order** (`<h1>`, then `<h2>`...). Screen reader users jump between them like a table of contents.
3. **Give images `alt` text** that says what the image conveys. Decorative images get an empty `alt=""` so they're skipped.
4. **Label every form field** with a `<label for="...">` that matches the input's `id`.
5. **Write link text that makes sense on its own.** "Find out more about whales", not "click here".

### Test it yourself
* **Unplug your mouse** and use the page with `Tab`, `Shift` + `Tab`, `Enter` and `Space`. Can you reach and see everything?
* Run **Lighthouse** in Chrome DevTools for an automated accessibility check. Open your page in Chrome, press `F12`, and click the **Lighthouse** tab along the top of DevTools (if you can't see it, click **>>** for more tabs). Then click **Analyze page load** (unsure of the label in your Chrome version) and wait for the report to appear in that panel. Automated tools catch only some problems, so keep testing by hand.

**Where to learn it:** [MDN: Accessibility](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility), [web.dev: Learn Accessibility](https://web.dev/learn/accessibility), and the W3C's [Introduction to Web Accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/).

---

## 13. Responsive Design and Browser DevTools

### Responsive design
A responsive site works on any screen, from a small phone to a wide monitor. The basics:

1. Add the **viewport** `<meta>` tag to every page (Section 3).
2. **Design for small screens first,** then add media queries for wider screens.
3. Use **Flexbox and Grid** with relative units (`rem`, `%`, `fr`) instead of fixed pixel widths.
4. Make images flexible, with `max-width: 100%`, and serve smaller files to smaller screens (Section 14).

Learn more at [MDN: Responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design) and [web.dev: Learn Design](https://web.dev/learn/design).

### Testing at different screen sizes
Both major browsers can show your page at phone and tablet sizes:

| | Firefox | Chrome (and Edge) |
|---|---|---|
| **Open DevTools** | `F12` | `F12` or `Ctrl` + `Shift` + `I` (macOS: `Cmd` + `Option` + `I`) |
| **Tool** | [Responsive Design Mode](https://firefox-source-docs.mozilla.org/devtools-user/responsive_design_mode/) | [Device mode](https://developer.chrome.com/docs/devtools/device-mode) (**Toggle device toolbar**) |
| **Shortcut** | `Ctrl` + `Shift` + `M` (macOS: `Cmd` + `Option` + `M`) | With DevTools open: `Ctrl` + `Shift` + `M` (macOS: `Cmd` + `Shift` + `M`) |

These are approximations. Chrome's own docs call device mode a "first-order approximation", since your page still runs on your computer's processor. Before you call something finished, test it on a real phone. Chrome's [remote debugging](https://developer.chrome.com/docs/devtools/remote-debugging) lets you inspect a page on an Android phone from your PC.

### Browser DevTools: the panels you'll use most
DevTools is built into every browser, and it's the tool you'll use most after your editor.

| Panel (Chrome / Firefox) | Use it to |
|---|---|
| **Elements** / **Inspector** | See the HTML and CSS for anything on the page. Right-click an element and choose **Inspect**. Edit styles live to try fixes |
| **Console** | Read JavaScript errors and `console.log()` output, and run JavaScript |
| **Sources** / **Debugger** | Pause your JavaScript on a line and step through it |
| **Network** | See every file and API request, how long each took, and what came back |
| **Performance** | Record what slows a page down |
| **Lighthouse** (Chrome) | Run automated checks on performance, accessibility, best practices and SEO |

Docs: [Chrome DevTools](https://developer.chrome.com/docs/devtools) and [Firefox DevTools](https://firefox-source-docs.mozilla.org/devtools-user/).

---

## 14. Web Performance

**Why it matters:** Slow, jumpy pages frustrate visitors, especially on phones and slow connections. Performance is also where front-end developers can stand out.

### Core Web Vitals
Google's **Core Web Vitals** are three measurements of real users' experience. A page passes when at least 75% of visits (the 75th percentile) are "good":

| Metric | What it measures | Good |
|---|---|---|
| **LCP** (Largest Contentful Paint) | Loading: when the main content appears | 2.5 seconds or less |
| **INP** (Interaction to Next Paint) | Responsiveness: how fast the page reacts to clicks, taps and keys | 200 milliseconds or less |
| **CLS** (Cumulative Layout Shift) | Visual stability: how much things jump around while loading | 0.1 or less |

INP replaced the older FID metric in 2024, so ignore tutorials that still talk about FID. Read more at [web.dev: Web Vitals](https://web.dev/articles/vitals).

### Measure, then fix
* **[PageSpeed Insights](https://pagespeed.web.dev/)** shows real-user Core Web Vitals for public sites, plus a Lighthouse test.
* **Lighthouse** and the **Performance** panel in Chrome DevTools test your own pages, including local ones.

### The fixes that matter most
1. **Images.** They're usually the heaviest part of a page. Steve (Builder.io)'s short [Are you optimally loading your images?](https://youtu.be/-zzmfjIiC3M) makes the case for the HTML `<img>` tag over CSS background images, because the tag can do far more for you:
   * **`srcset` with `w` widths, plus `sizes`,** lets the browser pick the right file for both the screen size and its pixel density, before the page has even laid out. CSS can't do that well.
   * **`<picture>` with `<source>`** offers AVIF or WebP to browsers that support them, with a JPEG or PNG fallback.
   * **`loading="lazy"`** skips images until they're about to scroll into view, with no JavaScript.
   * **`decoding="async"`** and **`fetchpriority`** fine-tune when the image is decoded and how urgently it's downloaded.
   * **`alt` text,** or an empty `alt=""` for purely decorative images (Section 12).

   Put together:
   ```html
   <picture>
     <source type="image/avif" sizes="(min-width: 800px) 50vw, 100vw"
             srcset="photo-400.avif 400w, photo-800.avif 800w">
     <source type="image/webp" sizes="(min-width: 800px) 50vw, 100vw"
             srcset="photo-400.webp 400w, photo-800.webp 800w">
     <img src="photo-800.jpg" alt="Our team at the spring meetup"
          srcset="photo-400.jpg 400w, photo-800.jpg 800w"
          sizes="(min-width: 800px) 50vw, 100vw"
          width="800" height="533" loading="lazy" decoding="async">
   </picture>
   ```
   The `width` and `height` stop the page jumping (CLS). One rule the short doesn't mention: **never lazy-load the main image at the top of the page.** web.dev says to load in-view images, especially the LCP image, normally, and to give the LCP image `fetchpriority="high"` instead. As the video says, framework image components, such as Next.js's `<Image>`, do most of this for you. Then try [web.dev: Learn Images](https://web.dev/learn/images).
2. **Send less JavaScript.** Every script has to download, parse and run. This is a big reason for Server Components (Section 11).
3. **Fonts.** Load only the weights you use, or use a system font stack (Section 15), which needs no download at all.

### Beyond Fireship's performance guide
Beyond Fireship's [The ultimate guide to web performance](https://youtu.be/0fONene3OIA) (2023) is a quick tour of the Core Web Vitals and how to fix each one:
* **LCP:** read the **Network** panel's waterfall to find slow assets; compress images and use modern formats; use as few fonts as possible; serve files from a CDN (hosts like Firebase and Vercel do this for you); avoid JavaScript that has to run before the main content shows; and use `<link rel="preload">` and `fetchpriority` so important files load first.
* **Responsiveness:** run less JavaScript on the main thread, for example by lazy-loading code or moving work into a web worker.
* **CLS:** give images dimensions (or use CSS `aspect-ratio`), and watch out for injected ads and over-the-top animations.

Two things have changed since. The video measures responsiveness with **First Input Delay**, which INP replaced in 2024 (above). And the **Web Vitals Chrome extension** it demonstrates is no longer supported: since Chrome 132 (January 2025), its features live in the **Performance** panel's live metrics in Chrome DevTools. The other tool it shows, **Unlighthouse**, still runs a Lighthouse test on every page of a site at once, which is handy for larger sites. Its docs give this command (it needs Node.js 22.18 or newer):

```powershell
npx unlighthouse --site example.com
```

Only run it against sites you own or have permission to test.

Run it in PowerShell (press the **Windows key**, type `powershell`, press **Enter**), with your own site's address in place of `example.com`. `npx unlighthouse` downloads and starts the tool, and `--site` tells it which site to scan.
- **The first question:** npx may ask `Need to install the following packages:`, then `Ok to proceed? (y)`. Type `y` and press **Enter**.
- **Went well:** it starts scanning page by page and shows the results in a report in your web browser (unsure of the exact output and of how the report opens).
- **If you see** a message about the Node.js version: it needs Node.js 22.18 or newer, as above. Update Node.js and try again.
- **The window:** keep it open while the scan and report are in use. Press **Ctrl+C** to stop it; then the window can be closed. For a structured course, take [web.dev: Learn Performance](https://web.dev/learn/performance). For what the server, the database and caching can add, see [Web Performance Across the Stack](https://github.com/ImmuneMoon/Full-Stack-Web-Development-and-Stacks#9-web-performance-across-the-stack) in the full-stack guide.

---

## 15. Design Resources

You don't need to be a designer, but a few good tools make your projects look far more professional.

### Fonts
* **[Google Fonts](https://fonts.google.com/):** a large library of free fonts. Google's FAQ says they're all open source and can be used commercially. Each font's license (usually the SIL Open Font License) sets the exact terms.
* **[Modern Font Stacks](https://modernfontstacks.com/):** ready-to-copy CSS `font-family` stacks that use fonts already installed on every modern operating system, grouped by style (System UI, Humanist, Geometric Humanist, Monospace Code and more). Nothing to download, so text appears instantly. It's free (CC0), made by Dan Klammer.

### Icons
* **[Icônes](https://icones.js.org/):** search a huge collection of open-source icon sets in one place and copy or download what you need. It's powered by Iconify, and made by Anthony Fu.
* **[Heroicons](https://heroicons.com/):** a set of hand-crafted SVG icons from the makers of Tailwind CSS, in outline, solid, mini and micro styles. They're MIT licensed, with React and Vue packages.

### Color
* Kevin Powell's short, [Create a nice color scheme for your website the easy way](https://youtube.com/shorts/7PRSqUwAuis), skips color theory altogether: use black, white and grays, plus **one accent color** for the things that should stand out. It's easier to get right than a palette from a color wheel, and he points out that many polished designs work this way.
* If you want more than one color, try **[ColorSpace (mycolor.space)](https://mycolor.space/)**: enter one color, and it generates matching palettes and gradients.
* Whatever palette you choose, check that text meets the contrast ratios in Section 12. Chrome DevTools' color picker shows the contrast ratio when you inspect a text color.

### Mockups and design tools
Sketch a page before you build it. It's much faster to rearrange boxes than code.

| Tool | Best for | Notes |
|---|---|---|
| **[Excalidraw](https://excalidraw.com/)** | Quick, hand-drawn-style wireframes | Free, in the browser. Less detailed than the others, but the easiest to start with |
| **[Figma](https://www.figma.com/)** | Detailed designs and prototypes, and the designs most teams hand to developers | The industry standard: UX Tools' Design Tools Survey (2024) gave it the "Design Standard" award, with an 82.3% share of interface design tools. The free **Starter** plan is enough to learn on. **Dev Mode** is the developer hand-off view |
| **[Webflow](https://webflow.com/)** | Designing and publishing real websites visually, without writing all the code | Free to start. Code export needs a paid Workspace plan |

**Kevin Powell tries Webflow.** In [Front-End Dev tries Webflow for the first time](https://www.youtube.com/watch?v=iOol3OxZPpE) (about an hour, sponsored by Webflow with no say over his opinion), a CSS teacher rebuilds one of his own designs with no tutorial. It's a good demonstration that visual builders don't replace CSS knowledge: Webflow's panels are Flexbox, Grid, padding and classes under another name, and he works things out because he knows what the CSS should be. Jump to:
* [Publishing the site](https://youtu.be/iOol3OxZPpE?t=2569) (42:49)
* [Scroll-triggered animations](https://youtu.be/iOol3OxZPpE?t=2654) (44:14), the feature he'd heard most about
* [Exporting and reading the code](https://youtu.be/iOol3OxZPpE?t=3026) (50:26)

His verdict on the export: clean, readable HTML and CSS, with responsive `srcset` images generated automatically. One catch he found: pressing Enter in a text block makes `<br>` line breaks, not new paragraphs, so use real paragraph elements.

---

## 16. Projects to Build

Projects are steps 2 and 4 of the five steps, and they're what a portfolio is made of.

### Where to find project ideas
* **[roadmap.sh front-end projects](https://roadmap.sh/frontend/projects):** free project briefs sorted by difficulty, starting with a single-page CV, a basic HTML website and a personal portfolio. The [front-end roadmap](https://roadmap.sh/frontend) shows what to learn next.
* **[Frontend Mentor](https://www.frontendmentor.io/challenges):** build real projects from professional designs, with a community that reviews your code. Many challenges are free. The Pro plan adds Figma design files, premium challenges and more AI code reviews.
* **[The Odin Project](https://www.theodinproject.com/paths/foundations/courses/foundations):** each section ends in a project, from a recipe site to a calculator.
* **Coder Coder's short,** [Free website project ideas for your portfolio](https://www.youtube.com/watch?v=YO8irkHwZ84) (2021), names three sources: Frontend Mentor's free and paid challenges (and its community), [Codementor's project ideas](https://www.codementor.io/projects) for websites and mobile apps, listed by difficulty, and building your own clone of a popular app such as Netflix, Trello or Instagram.
* **Kevin Powell's** [Step up your front-end skills with these 5 resources](https://youtu.be/QqDH5sYzDS8) (2021) is about breaking away from tutorials and building things. It covers:
  * [Frontend Mentor](https://www.frontendmentor.io/): finished designs, so you can skip the design step, sorted from newbie to guru, with solutions you share through GitHub for feedback. He stresses the free challenges are plenty to start with.
  * [Style Stage](https://stylestage.dev/), by Stephanie Eckles: restyle the same HTML page using only your own CSS, like the classic CSS Zen Garden. Submissions go in as a GitHub pull request and must meet accessibility guidelines, which is good practice for real team work.
  * [CSS Battle](https://cssbattle.dev/) (recreate target images in as little CSS as possible) and [Codewars](https://www.codewars.com/) (coding puzzles in many languages): unrealistic on purpose, but they stretch your creativity.
  * [Frontend Practice](https://www.frontendpractice.com/), by Kyle Shook: recreate pages from real companies' websites. Copying a real site exactly, like an art student copying a painting, shows you every breakpoint and interaction, and you can inspect the original afterwards to compare.
  * [First Timers Only](https://www.firsttimersonly.com/): how to find and make your first open-source contribution, which you can then list in your portfolio.

**More practice sites**, including [devChallenges](https://devchallenges.io/), which has responsive web, JavaScript, front-end and full-stack paths, are covered in [Coding Practice and Interview Prep](https://github.com/ImmuneMoon/Coding-Practice-and-Interview-Prep#2-practice-and-challenge-sites-compared), alongside Frontend Mentor and CSS Battle. For what makes a project worth showing an employer, see [Projects That Show Real Skill](https://github.com/ImmuneMoon/Web-Developer-Careers-Portfolio-and-Freelancing#2-projects-that-show-real-skill) in the careers guide. For contributing to open source, see [Open Source and Developer Communities](https://github.com/ImmuneMoon/Open-Source-and-Developer-Communities).

### Two more videos
* FryingPanLIVE's [How To Get Started in Web Development](https://www.youtube.com/watch?v=7_5XcVsP0D8) (2021): a casual clip from a live stream, sketching a learning order on a notepad. First, get a high-level idea of how the web works; then HTML, CSS and JavaScript (and TypeScript); then a framework such as Bootstrap, React or Angular; then a back end, starting with a simple REST API for a to-do list, in any of Node.js, PHP, Java with Spring, C# with ASP.NET, or Python with Django, Flask or FastAPI. After that: deploying, testing (unit, integration and end-to-end), Docker and CI/CD, and architecture and design ideas such as monoliths, microservices, dependency injection and composition. One part is out of date: it suggests deploying on Heroku's free plan, which Heroku ended on November 28, 2022. See the [back-end guide's deployment section](https://github.com/ImmuneMoon/Learn-Back-End-Web-Development#13-deployment-basics) for current options.
* Coding with Lewis's short [Software I use as a programmer](https://youtube.com/shorts/TBXZNx4S8vk) (2022): Visual Studio Code as a light, extensible editor; the Warp terminal; Notion, for a kanban board of each project's tasks; and GitHub, so no code is ever lost. Treat it as ideas, not a required list. Code editors and other essential tools are covered in [Start Here's beginner's toolkit](https://github.com/ImmuneMoon/Learn-Web-Development-Start-Here#6-your-beginners-toolkit).

### From projects to a career
1. **Put every project on GitHub,** in its own repository, with a short README and a live link. The [CLI Cheat Sheet](https://github.com/ImmuneMoon/CLI-Cheat-Sheet) covers Git basics.
2. **Build one bigger project** with a framework and real data. [Building Firebase Apps in Google Antigravity IDE](https://github.com/ImmuneMoon/Building-Firebase-Apps-in-Google-Antigravity-IDE) walks through a real Next.js app, and [Connecting a Custom Domain to Firebase App Hosting](https://github.com/ImmuneMoon/Connecting-a-Custom-Domain-to-Firebase-App-Hosting) puts it online under your own domain.
3. **Build a portfolio site** and start applying. [Web Developer Careers, Portfolio and Freelancing](https://github.com/ImmuneMoon/Web-Developer-Careers-Portfolio-and-Freelancing) covers portfolios, job hunting and freelancing, and [Coding Practice and Interview Prep](https://github.com/ImmuneMoon/Coding-Practice-and-Interview-Prep) covers interviews.

---

## 17. Common Mistakes

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| Jumping into React before JavaScript | Framework errors make no sense without the basics | Build two or three vanilla JavaScript projects first |
| Following a 2022 or 2023 setup tutorial | Tailwind v3 config, `create-react-app` and Vue 2 are all outdated | Learn concepts from any good video, but follow the current official docs for setup |
| Adding Redux to every React app | Extra code for problems you may not have | Start with built-in state and context, use TanStack Query for server data, and add Redux Toolkit only when you need it |
| Clickable `<div>`s and missing `alt` text | Keyboard and screen reader users can't use the page | Use semantic HTML (Section 12) |
| Testing only at desktop width | Most problems show up on phones | Use Responsive Design Mode or device mode, then a real phone |
| Putting API keys in client code | Anything sent to the browser can be read by anyone | Keep secrets in Server Components or server code, and never use `NEXT_PUBLIC_` for them |
| Ignoring framework security releases | Known flaws get exploited quickly | Update when your framework announces a security release |
| Learning everything at once | You end up knowing a little of everything and building nothing | One thing at a time: learn it, build with it, then move on |

---

## 18. Sources

**Learning resources**
- [MDN: Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development)
- [web.dev: Learn](https://web.dev/learn)
- [The Odin Project](https://www.theodinproject.com/) and its [Foundations course](https://www.theodinproject.com/paths/foundations/courses/foundations)
- [freeCodeCamp](https://www.freecodecamp.org/learn)
- [roadmap.sh: Frontend roadmap](https://roadmap.sh/frontend) and [frontend projects](https://roadmap.sh/frontend/projects)
- [Frontend Mentor](https://www.frontendmentor.io/), [devChallenges](https://devchallenges.io/), [CSS Battle](https://cssbattle.dev/), [Style Stage](https://stylestage.dev/), [Frontend Practice](https://www.frontendpractice.com/)
- [HTML Living Standard (WHATWG)](https://html.spec.whatwg.org/multipage/)

**CSS frameworks**
- [Bootstrap 5.3 docs](https://getbootstrap.com/docs/5.3/getting-started/introduction/), [Bootstrap 5.3.8](https://blog.getbootstrap.com/2025/08/25/bootstrap-5-3-8/), [Bootstrap 6 Alpha](https://blog.getbootstrap.com/2026/10/08/bootstrap-6-alpha/)
- [Tailwind CSS v4.0 announcement](https://tailwindcss.com/blog/tailwindcss-v4), [Tailwind upgrade guide](https://tailwindcss.com/docs/upgrade-guide), [Tailwind blog (v4.3)](https://tailwindcss.com/blog), [Installing with Vite](https://tailwindcss.com/docs/installation/using-vite)

**Tooling and TypeScript**
- [Node.js releases](https://nodejs.org/en/about/previous-releases)
- [npm: Downloading and installing Node.js and npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)
- [Vite: Getting Started](https://vite.dev/guide/)
- [TypeScript](https://www.typescriptlang.org/), [Announcing TypeScript 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/), [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [GitHub Octoverse 2025: TypeScript to #1](https://github.blog/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/)

**React and Next.js**
- [React versions](https://react.dev/versions), [React v19](https://react.dev/blog/2024/12/05/react-19), [React 19.3](https://react.dev/blog/2026/09/09/react-19-3), [React blog](https://react.dev/blog)
- [Creating a React App](https://react.dev/learn/creating-a-react-app), [Sunsetting Create React App](https://react.dev/blog/2025/02/14/sunsetting-create-react-app), [React Compiler v1.0](https://react.dev/blog/2025/10/07/react-compiler-1)
- [Server Components](https://react.dev/reference/rsc/server-components), [Managing State](https://react.dev/learn/managing-state)
- [Critical Security Vulnerability in React Server Components](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)
- [Next.js blog](https://nextjs.org/blog), [Next.js 16](https://nextjs.org/blog/next-16), [Next.js 16.4](https://nextjs.org/blog/next-16-4), [Next.js security release program](https://nextjs.org/blog/next-security-release-program)
- [Next.js: Installation](https://nextjs.org/docs/app/getting-started/installation), [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)

**Vue and Angular**
- [Vue.js](https://vuejs.org/), [Vue core releases](https://github.com/vuejs/core/releases), [Vue 2 end of life](https://v2.vuejs.org/eol/)
- [Angular releases and support](https://angular.dev/reference/releases), [Angular essentials](https://angular.dev/essentials)

**State management**
- [Redux FAQ: General](https://redux.js.org/faq/general), [Why Redux Toolkit is how to use Redux today](https://redux.js.org/introduction/why-rtk-is-redux-today)
- [TanStack Query overview](https://tanstack.com/query/latest/docs/framework/react/overview)

**Accessibility, responsive design and performance**
- [WCAG overview (W3C)](https://www.w3.org/WAI/standards-guidelines/wcag/), [WCAG 2.2 quick reference](https://www.w3.org/WAI/WCAG22/quickref/)
- [MDN: HTML, a good basis for accessibility](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML)
- [MDN: viewport meta tag](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/viewport)
- [Firefox Responsive Design Mode](https://firefox-source-docs.mozilla.org/devtools-user/responsive_design_mode/), [Chrome device mode](https://developer.chrome.com/docs/devtools/device-mode), [Chrome DevTools keyboard shortcuts](https://developer.chrome.com/docs/devtools/shortcuts)
- [web.dev: Web Vitals](https://web.dev/articles/vitals), [Lighthouse overview](https://developer.chrome.com/docs/lighthouse/overview)
- [web.dev: Browser-level image lazy loading](https://web.dev/articles/browser-level-image-lazy-loading)
- [Chrome for Developers: Support for the Web Vitals extension has ended](https://developer.chrome.com/blog/web-vitals-extension-merged)
- [Unlighthouse CLI](https://unlighthouse.dev/guide/getting-started/unlighthouse-cli)

**Architecture, frameworks and hosting history**
- Martin Fowler, [MonolithFirst](https://martinfowler.com/bliki/MonolithFirst.html)
- Remix, [Merging Remix and React Router](https://remix.run/blog/merging-remix-and-react-router)
- Heroku, [Removal of Heroku free product plans FAQ](https://help.heroku.com/RSBRUH58/removal-of-heroku-free-product-plans-faq)
- Webflow, [How do I export my Webflow site code?](https://help.webflow.com/hc/en-us/articles/33961386739347)
- [Codementor projects](https://www.codementor.io/projects)

**Design resources**
- [Google Fonts FAQ](https://developers.google.com/fonts/faq), [Modern Font Stacks](https://modernfontstacks.com/)
- [Icônes on GitHub](https://github.com/antfu-collective/icones), [Heroicons](https://heroicons.com/)
- [Figma pricing](https://www.figma.com/pricing/), [UX Tools: Design Standard award](https://www.uxtools.co/survey/design-tools-awards/design-standard)

**Videos and threads**
- ForrestKnight, [Everything You NEED to Know About WEB APP Architecture](https://youtu.be/sDlCSIDwpDs)
- Academind, [Why React.js is taking a new direction](https://www.youtube.com/watch?v=1LkOa7Ky2ak)
- Steve (Builder.io), [Are you optimally loading your images?](https://youtu.be/-zzmfjIiC3M)
- Beyond Fireship, [The ultimate guide to web performance](https://youtu.be/0fONene3OIA)
- Kevin Powell, [Create a nice color scheme for your website the easy way](https://youtube.com/shorts/7PRSqUwAuis), [Front-End Dev tries Webflow for the first time](https://www.youtube.com/watch?v=iOol3OxZPpE), and [Step up your front-end skills with these 5 resources](https://youtu.be/QqDH5sYzDS8)
- Coder Coder, [Free website project ideas for your portfolio](https://www.youtube.com/watch?v=YO8irkHwZ84)
- FryingPanLIVE, [How To Get Started in Web Development](https://www.youtube.com/watch?v=7_5XcVsP0D8)
- Coding with Lewis, [Software I use as a programmer](https://youtube.com/shorts/TBXZNx4S8vk)
- Pratham, [18 threads covering CSS, JavaScript, and React](https://x.com/Prathkum/status/1575538923060723713) (X), or the [Thread Reader App copy](https://threadreaderapp.com/thread/1575538923060723713)

<!-- guide:end -->

## ☕ Support the Project

If you find this project helpful and want to support further development by Fulllion Creative Works, consider leaving a tip!

* [Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=LCDZX75HR4CLC)
* [Support on Ko-fi](https://ko-fi.com/fulllion)

---
© 2026 Fulllion Creative Works. All rights reserved.
