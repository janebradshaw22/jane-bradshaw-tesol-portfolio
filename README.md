# TESOL Teaching Portfolio

This is a multi-page static portfolio for Jane Bradshaw, a TESOL educator with three years of experience. It uses HTML and CSS only, so it does not need a build command, server, database, account system, or JavaScript library.

## Preview locally

Open `index.html` in a current browser. For a local web preview, start a simple static server from this folder and open its local address. All page and image links use relative paths for GitHub Pages project sites.

## Site pages

- `index.html` — Home
- `about.html` — About
- `teaching-philosophy.html` — Teaching Philosophy
- `resume.html` — CV
- `portfolio.html` — Portfolio index
- `syllabus-calendar.html` — Syllabus and course calendar
- `lesson-plans.html` — Sample lesson plans
- `teaching-video.html` — Teaching video
- `materials.html` — Additional teaching materials
- `contact.html` — Contact
- `styles.css` — Shared design and responsive styles
- `assets/images/study-still-life.png` — Word-free academic still life used in the homepage hero
- `assets/images/jane-headshot.jpg` — Cropped web-sized portrait used on Home and About

## Replacing placeholders

Search the HTML pages for square-bracketed text. Use the checklist below; keep contact details and student information private unless you intend to publish them.

| Placeholder | File | Page or section | Replace with |
| --- | --- | --- | --- |
| `Teaching philosophy statement coming soon.` | `teaching-philosophy.html` | Teaching Philosophy | Your own philosophy statement |
| Forthcoming notices | `portfolio.html`, `syllabus-calendar.html`, `lesson-plans.html`, `teaching-video.html`, `materials.html` | Portfolio pages | Your materials and summaries |
| `[Professional email]` | `contact.html` | Contact | A professional email address |
| `[LinkedIn profile URL and display name]` | `contact.html` | Contact | Your profile URL and display name, or remove the line |

The homepage and About page use the supplied portrait at `assets/images/jane-headshot.jpg`. The original photo file remains unchanged in its source location; the website uses a cropped, web-sized copy focused on the face and shoulders. Replace the image file and update its alternative text if you use a different portrait. Do not publish identifiable learner photos or confidential classroom materials without permission.

### Placeholder messages to replace

These exact status messages are intentionally visible until you add content:

| Placeholder text | File | Page or section | Replace with |
| --- | --- | --- | --- |
| `Teaching philosophy statement coming soon.` | `teaching-philosophy.html` | Teaching Philosophy | Your own statement |
| `Portfolio materials are being developed.` | `portfolio.html` | Portfolio | A short portfolio introduction when artifacts are ready |
| `Syllabus and calendar forthcoming.` | `syllabus-calendar.html` | Syllabus and Course Calendar | Course outline and calendar |
| `Lesson plans forthcoming.` | `lesson-plans.html` | Sample Lesson Plans | Your lesson plan(s) |
| `Teaching video forthcoming.` | `teaching-video.html` | Teaching Video | Video link or file, context, reflection, and captions/transcript |
| `Additional materials forthcoming.` | `materials.html` | Additional Teaching Materials | Artifact titles, descriptions, purposes, and links |
| `Contact details coming soon.` | `contact.html` | Contact | Professional contact information you want to publish |

The square-bracketed prompts on Contact should be replaced with professional details you are comfortable sharing, or removed. `teaching-video.html` includes a privacy reminder; keep it when sharing video materials.

## Publishing

This site can be uploaded to a GitHub repository and published with GitHub Pages or Cloudflare Pages. For GitHub Pages, keep `index.html` at the root of the selected publishing folder and select the `main` branch with `/ (root)`. A plain static HTML site has no build step. Published websites are public; repository privacy settings do not make a public Pages site private. If Cloudflare Pages is selected, connect the same repository and set the output directory to the folder containing `index.html`, usually the repository root.

## Accessibility and privacy

The pages include semantic landmarks, skip links, consistent keyboard-accessible navigation, visible focus outlines, responsive layouts, descriptive page titles, reduced-motion handling, and useful placeholder text. The supplied portrait has descriptive alternative text. The hero still life is a decorative background image and does not contain essential information.

Initial checks performed against the [W3C WCAG 2.2 Recommendation](https://www.w3.org/TR/WCAG22/):

- Static checks across all 10 HTML pages found one page title and one main heading per page, skip links, named navigation landmarks, and no missing local page, CSS, or image paths.
- The homepage and Teaching Philosophy page were inspected in a browser, including their accessibility trees. At a narrow viewport, navigation wraps and content reflows without visible horizontal overflow. Keyboard Tab reached the skip link and main navigation in a logical order, and the focus indicator was visible.
- Calculated contrast ratios for representative text and button pairs were at least 4.65:1; body text on cream was 12.69:1. These calculations do not cover every possible rendered state or every image.

Remaining checks: a full screen-reader review, enlarged text/reflow review at several sizes, and review of documents, video captions/transcript, and any added content. This is an initial accessibility review, not a claim of full WCAG 2.2 AA conformance.

Before publishing, replace or remove all placeholders, review every shared document for private information and metadata, confirm permission for any learner work or images, and add captions or a transcript for any video. The portfolio-owner portrait is included and will be public on a public site; remove it if you do not want it published.

The résumé source contained a home address, personal email address, and phone number. Those details are not included on this website, and the original résumé PDF is not copied into the site. A privacy-safe downloadable CV can be added when one is ready.

Future edits can be requested in the same chat. Provide the site folder or GitHub repository link if the working copy is not already available here.
