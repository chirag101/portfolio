# Chirag Patel: portfolio

Single-page portfolio in plain HTML, CSS and JavaScript. No build step and no dependencies.

```
index.html          all text and links
css/style.css       design (colors and fonts are at the top)
js/main.js          mobile menu, scroll reveal, active nav link
assets/fonts        self-hosted fonts (Open Font License)
assets/images       favicon and link preview image
assets/resume       put the resume PDF here
```

## Still to fill in

Search `index.html` for `EDIT` and `is-pending`. Each inactive item has the finished line in a comment above it.

- [ ] Resume: save as `assets/resume/Chirag-Patel-Resume.pdf` and switch on both resume links
- [ ] Store links and descriptions for projects

## Preview locally

`python3 -m http.server`, then open http://localhost:8000

## Publish

In the repository, open Settings > Pages, choose "Deploy from a branch", then select the branch and `/ (root)`.

The address is `https://chirag101.github.io/chiragpatel.github.io/`. If the repository is renamed to
`chirag101.github.io`, it becomes `https://chirag101.github.io/`. All asset paths are relative, so only the four
absolute addresses at the top of `index.html` need updating.
