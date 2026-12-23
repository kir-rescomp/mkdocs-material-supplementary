# `mkdocs-material` Supplementary 
This is the Research and Development space for KIR Research Computing `mkdocs-material` themes, admonitions, attributes,etc

The site is built with [Zensical](https://zensical.org/), using the existing `mkdocs.yml`.

## Local preview

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
zensical serve
```

Pushing to `main` builds the site and deploys it to GitHub Pages. The Pages source for the repository must be set to **GitHub Actions**.
