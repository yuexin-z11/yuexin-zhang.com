# Yuexin Zhang — Personal Website

Source for **[yuexin-zhang.com](https://yuexin-zhang.com)**: projects, involvements, interests, and resume for Yuexin Zhang, focused on embedded systems, computer architecture, and full-stack development.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Welcome screen |
| `intro.html` | Home: introduction and featured projects |
| `portfolio.html` | Projects, filterable by tag |
| `activities.html` | Involvements and leadership timeline |
| `hobby.html` | Interests |
| `resume.html` | Experience, education, skills, and CV download |
| `contact.html` | Contact form and availability |
| `thankyou.html` | Shown after the contact form is sent |

Images and documents are in `pics/`.

## Built with

Plain HTML with [Tailwind CSS](https://tailwindcss.com) loaded from its CDN, so there is no build step. The site is hosted on GitHub Pages from the `main` branch, and every push to `main` goes live within a few minutes. `CNAME` sets the custom domain.

## Preview locally

From the repository folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/intro.html>.

## Adding or editing a project

Everything for the Projects page is in `portfolio.html`:

1. **Card:** copy one of the `<!-- Project N -->` blocks in the gallery and change its title, text, and `openModal('id')`.
2. **Details popup:** add an entry with the same `id` to `projectData` (title, description, specs, metrics, and links).
3. **Tags:** add the `id` to `projectTags`. To make it the star of a tag, set it in `starByTag` and give it a photo in `starLook`.

For links, use `links: { github: "https://..." }` for a public repo, `links: { comingSoon: true }` for a repo that isn't public yet, or `links: {}` to show no button.
