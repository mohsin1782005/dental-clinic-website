# SmileCare Dental Clinic Website - Project Plan

## 1. About the Project

| | |
|---|---|
| **Course** | Web Engineering (PBD323), UCP |
| **Instructor** | Rubab Javaid |
| **Team** | Muhammad Mohsin, Hadia, Sarmad |
| **Progress check** | 30 Dec 2026 (progress is marked relative to other students) |
| **Presentation and viva** | Second last week of the semester |
| **Repository** | `dental-clinic-website` (GitHub, private) |

**What we are building:** a 12-page website for a dental clinic called SmileCare. Patients can read about the clinic, see services and prices, meet the doctors, book an appointment, read FAQs and reviews, view a gallery, read dental tips and contact the clinic.

**Stack:** HTML5, CSS3 and JavaScript only. No frameworks and no libraries (no Bootstrap, no Tailwind, no React). We stay inside the course outline.

**Viva rule:** the instructor can ask any of us to change anything on any page, in front of her (a colour, a size, a width, hide a section). Every member must know the whole project, not only their own pages.

---

## 2. Course Outline We Must Stay Within

| Area | Topics we use |
|---|---|
| **HTML** | Semantic tags, headings, lists, links, images, audio, video, iframe, tables (rowspan, colspan), forms, input types, built-in validation |
| **CSS** | Selectors, box model, display, positioning, pseudo-classes, flexbox, grid, media queries, responsive design |
| **JavaScript** | Variables, data types, operators, if/else, loops, arrays, functions, scope, objects, JSON, DOM, events, form validation, fetch, promises, async/await, try...catch |

---

## 3. Design

All 12 screens are designed in Google Stitch (project: SmileCare Dental Clinic Website). Screenshots are in the `design/` folder. Every page is built to match its screenshot.

### Colours (CSS colour names)

| Use | Colour |
|---|---|
| Primary (navbar, main buttons, banners) | `teal` |
| Secondary (accents, icons, hover) | `lightseagreen` |
| Dark (headings, footer) | `darkslategray` |
| Body text | `dimgray` |
| Page background | `white` |
| Light section background | `azure` |
| Text on buttons and on teal areas | `white` |

### Font
**Montserrat** for the whole site, with Arial as a backup. Add this line in the `<head>` of every page:

```html
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700&display=swap" rel="stylesheet">
```

### CSS variables (in `css/style.css`)
All colours and the font are defined once, so any colour or font change is a one-line change.

```css
:root {
  --primary: teal;
  --secondary: lightseagreen;
  --dark: darkslategray;
  --text: dimgray;
  --page-bg: white;
  --light-bg: azure;
  --button-text: white;
  --font-main: "Montserrat", Arial, sans-serif;
}
```

Use these variables everywhere, for example `color: var(--primary);`. Do not type colour names directly in other places.

### Navbar and footer (same on every page)
- **Navbar:** logo on the left. Links: Home, About, Services, Doctors, Gallery, Tips, FAQ, Contact. On the right: Login button and Book Appointment button.
- **Footer:** clinic address, phone, email, opening hours, quick links.
- Copy the exact same navbar and footer HTML into every page.

---

## 4. Pages and Owners

### Mohsin

| Page | File | Shows | Does (JavaScript later) |
|---|---|---|---|
| Services and Pricing | `services.html` | 8 service cards, price table with merged cells, "Estimate Your Cost" box | Cost calculator (tick treatments, total price) |
| Book Appointment | `appointment.html` | Full booking form, clinic hours box | Custom validation, live feedback, go to Thank You page |
| Thank You | `thankyou.html` | Success message, booking summary, next steps | Show the submitted booking details |
| Dental Tips (optional) | `tips.html` | 6 tip cards, sidebar with categories and popular tips | Fetch tips from an API or JSON, loading and error messages |

### Hadia

| Page | File | Shows | Does (JavaScript later) |
|---|---|---|---|
| About Us | `about.html` | Story, mission and vision, stats, timeline, facilities | Read More / Read Less button |
| FAQ and Reviews | `faq.html` | 8 FAQ questions, 6 review cards, Add Review form | Accordion open and close, add a new review card |
| Sign Up | `signup.html` | Registration card | Password match check, password strength, live errors |
| Gallery (optional) | `gallery.html` | Image grid, video tour, audio player | Category filter, click image to open pop-up |

### Sarmad

| Page | File | Shows | Does (JavaScript later) |
|---|---|---|---|
| Home | `index.html` | Hero, service cards, why choose us, doctors preview | Greeting by time of day |
| Doctors | `doctors.html` | Filter buttons, 6 doctor cards | Load doctors from `data/doctors.json` with fetch, filter by specialty, error message |
| Login | `login.html` | Login card | Validation, show/hide password |
| Contact (optional) | `contact.html` | Contact form, hours table, map | Validation, character counter, success message |

---

## 5. Optional Pages

Each member has one optional page. Build all core pages first, then the JavaScript on them. Only then start the optional page.

| Optional page | Owner | If skipped, keep the topic covered by |
|---|---|---|
| Dental Tips | Mohsin | Doctors page already covers `fetch` with a JSON file |
| Gallery | Hadia | Move the video and audio into the About Us "Facilities" section |
| Contact | Sarmad | Move the map (`<iframe>`) and the opening hours table into the Home page |

If an optional page is skipped, remove its link from the navbar, the footer and any buttons on every page, so there are no broken links.

---

## 6. Folder Structure

```
dental-clinic-website/
|-- index.html
|-- about.html
|-- services.html
|-- doctors.html
|-- gallery.html
|-- tips.html
|-- faq.html
|-- contact.html
|-- appointment.html
|-- thankyou.html
|-- login.html
|-- signup.html
|-- css/
|   |-- style.css        (global: variables, navbar, footer, buttons, responsive)
|   |-- forms.css        (shared form styles)
|   |-- home.css, services.css, ... (one CSS file per page for page-specific styles)
|-- js/                  (one JS file per page, added in the JavaScript phase)
|-- images/
|-- data/
|   |-- doctors.json
|-- design/              (Stitch screenshots)
|-- README.md
|-- PROJECT_PLAN.md
```

**Shared files**
- `css/style.css`: Mohsin pushes the first version (skeleton). After that, Sarmad owns it.
- `css/forms.css`: owned by Hadia. Used by the Contact, Appointment, Login and Sign Up pages.
- Page CSS and JS files belong to the owner of that page.
- If you need a change in a shared file, ask its owner in the group.

Each page links `style.css`, then its own CSS file. Forms pages also link `forms.css`.

---

## 7. Coding Rules

- File and folder names: lowercase, no spaces (`thankyou.html`, `home.css`).
- Class names: lowercase with hyphens (`service-card`, `hero-title`).
- Indent with 2 spaces.
- No inline styles. All styling goes in CSS files.
- Use the CSS variables for every colour and the font.
- Use semantic tags (`header`, `nav`, `main`, `section`, `footer`).
- Images go in `images/`, with lowercase names. Always add `alt` text.
- Use relative paths (`images/hero.jpg`, not a full computer path).
- JavaScript goes in an external file at the end of `<body>`.
- Test every page on desktop width and phone width (browser DevTools).

---

## 8. Git Rules

**Branches:** `main`, `mohsin`, `hadia`, `sarmad`.

1. Work only on your own branch. Never code directly on `main`.
2. Edit only your own files. Do not change someone else's page.
3. Commit often with a clear message, for example `Add services page HTML and CSS`.
4. After you push your branch, you also merge it into `main` and push `main`. The person who merges checks that the whole site still works.
5. Always pull the latest `main` before you merge or push.
6. Never use `git push --force`.
7. If there is a merge conflict, do not guess. Tell the group and fix it together.
8. Changes to the navbar or footer must be applied to every page. Tell the group first.

**Start of each work session**
```
git checkout main
git pull origin main
git checkout yourbranch
git merge main
```

**Save and push your work**
```
git add .
git commit -m "Your message"
git push origin yourbranch
```

**Merge into main**
```
git checkout main
git pull origin main
git merge yourbranch
```
Now open `index.html` and click every link and every page. If everything works:
```
git push origin main
git checkout yourbranch
```

---

## 9. Timeline

| When | What |
|---|---|
| 28 Dec | Add Hadia and Sarmad to the repo. Everyone clones it and creates their branch. Mohsin pushes the skeleton to `main`: folders, `css/style.css` with variables, navbar and footer. Everyone merges `main` into their branch. |
| 28 to 30 Dec | Build your core pages with **HTML and CSS only**. Make sure the navbar links work. |
| 30 Dec | Show progress to Ma'am: all 9 core pages visible, with working navigation. |
| After 30 Dec | Add JavaScript to your core pages. Then build your optional page if time allows. |
| Before presentations | Merge everything into `main`. Test every page and every link. Fix responsive layout. Remove links to any skipped optional pages. |
| Viva preparation | Everyone reads all pages and all CSS files. Practise live changes (see below). |

---

## 10. Page Checklist (done means all ticked)

- [ ] Matches its screenshot in `design/`
- [ ] Same navbar and footer as every other page
- [ ] Uses the CSS variables, no colour names typed directly
- [ ] All links and buttons go to the right page
- [ ] Works on desktop and phone width
- [ ] Images have `alt` text
- [ ] Pushed to your branch and merged into `main`
- [ ] Tested from `main` after the merge

---

## 11. Viva Preparation

The instructor may ask for a live change on any page. Everyone practises these:

1. Change the primary colour of the whole site (one variable).
2. Change the font size of a heading or paragraph.
3. Change the width of a card or an image.
4. Add or change the border radius of a card.
5. Hide or show a section.
6. Find a specific element: know which file and which line.

Also know:
- The folder structure and which file does what.
- How the git flow works: branch, push, merge.
- What each page shows and what its JavaScript does, for all 12 pages, not only yours.
