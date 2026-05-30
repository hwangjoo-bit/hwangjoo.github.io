# Hwangjoo's AI Notes

A GitHub Pages blog for writing clear learning notes about NLP, AI robotics, papers, and projects.

## Repository name

For a GitHub user site, the repository needs to match the account name:

```text
hwangjoo-bit/hwangjoo-bit.github.io
```

This site is configured for:

```text
https://hwangjoo-bit.github.io/
```

For that setup, `_config.yml` uses:

```yaml
baseurl: ""
```

After renaming the repository on GitHub, make sure the local remote points to:

```text
https://github.com/hwangjoo-bit/hwangjoo-bit.github.io.git
```

## Local preview

```bash
bundle install
bundle exec jekyll serve
```

Then open:

```text
http://127.0.0.1:4000
```

## Add a post

Copy `_drafts/post-template.md` into `_posts/` and rename it:

```text
YYYY-MM-DD-short-title.md
```

Use one of these categories:

```text
nlp
ai-robotics
deep-learning
paper-reviews
projects
notes
```

## Publish

```bash
git add .
git commit -m "Scaffold blog"
git branch -M main
git push -u origin main
```

Then enable GitHub Pages from the repository settings if it is not enabled automatically.
