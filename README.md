# Chirag Patel: portfolio

Single-page portfolio in plain HTML, CSS and JavaScript. No build step and no dependencies.

```
index.html          all text and links
css/style.css       design (colors and fonts are at the top)
js/main.js          mobile menu, scroll reveal, active nav link
assets/fonts        self-hosted fonts (Open Font License)
assets/images       favicon and link preview image
assets/resume       resume PDF behind the download buttons
```

## Edit

- Text, links and projects: `index.html`. Look for the `EDIT` comments.
- Resume: replace `assets/resume/Chirag-Patel-Resume.pdf` and keep the same file name.
- Colors and fonts: the top of `css/style.css`.

## Switch between light and dark

Near the top of `index.html` is `<html lang="en" data-theme="light">`. Remove `data-theme="light"` for the dark
theme, or add it back for light. Both sets of colors are at the top of `css/style.css`.

## Preview locally

`python3 -m http.server`, then open http://localhost:8000

## Publish

In the repository, open Settings > Pages, choose "Deploy from a branch", then select the branch and `/ (root)`.

The address is `https://chirag101.github.io/portfolio/`. All asset paths are relative, so if the repository is
renamed again, only the four absolute addresses at the top of `index.html` need updating.
