# Fine Processors website (demo)

A demo website I built for Fine Processors Private Limited, an industrial manufacturing company. It was a first version for the client to review, with marked spaces for content they still had to supply, such as photos, contact details and certifications.

## What's on the page

Fixed navigation with active-section highlighting, a hero with an animated graphic, company pillars and financial overview, leadership profiles, operations and expansion plans, sustainability (3R principles and UN 2030 alignment), a group overview with milestones, and a contact section.

## How it's built

- Plain HTML, CSS and JavaScript, no framework. Icons come from Font Awesome on a CDN.
- `css/style.css` keeps colours, fonts and animation timing in CSS variables.
- `js/script.js` handles the mobile menu, scroll-reveal animations with `IntersectionObserver`, animated counters, active-link highlighting and a back-to-top button.
- Sections still waiting on client content are marked `TO BE UPDATED BY CLIENT` in `index.html` (7 places).

## Docs for the client

- `CLIENT_UPDATE_GUIDE.md`: where and how to change each piece of content.
- `QUICK_REFERENCE.md`: colours, icons and snippets.
- `PROJECT_SUMMARY.md`: what was delivered.

## Run it locally

Open `index.html` in a browser. No server or install is needed.

## Files

```
index.html    the whole page
css/style.css styles and animations
js/script.js  interactions
*.md          client guides
```

The design and content belong to the client.
