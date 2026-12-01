# Portfolio

**My personal portfolio site: who I am, what I can do and what I have built.**

**Live:** [jocke-1994.github.io/Portfolio](https://jocke-1994.github.io/Portfolio)

## What's on the page

- **About me.** Background and what I'm studying: .NET systems development at NBI/Handelsakademin in Gothenburg.
- **Skills.** The languages, frameworks and tools I work with.
- **Projects.** A selection of what I have built, with links to the live version and the code.
- **Contact.** How to reach me about LIA placements and junior roles.

The whole page switches between Swedish and English with one button.

## How it's built

| Part | Technology |
|:---|:---|
| **Page** | One static `index.html`, plain JavaScript |
| **Styling** | Tailwind CSS |
| **Hosting** | GitHub Pages, with a custom 404 page |
| **Analytics** | Google Analytics |
| **Automation** | A GitHub Actions workflow that downloads my GitHub contribution graph every night and commits it through a pull request |

There is no build step. Translations are stored next to the markup, and each text element is matched to its translation through a `data-i18n` attribute.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Structure

```
Portfolio/
├── index.html                 the whole site, including translations
├── 404.html                   custom not-found page
├── images/                    screenshots and the contribution graph
└── .github/workflows/
    ├── update-graph.yml       nightly refresh of the contribution graph
    └── dependabot-auto-merge.yml
```
