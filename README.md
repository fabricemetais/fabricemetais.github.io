# Jekyll site for amour vécu

A lightweight, responsive research site built with Jekyll and plain CSS.

## Customize

- Update the site title, name, French and English headline and bio, and email in
  `_config.yml`.
- Add French projects to `_data/projects.yml` and English translations to
  `_data/projects_en.yml`. Each project can have `name`, `category`, `year`,
  `description`, and `url` fields.
- Edit `_data/navigation.yml` and `_data/navigation_en.yml` to change the
  French and English page navigation.
- Change the visual theme in `assets/css/style.css`.

The projects section displays an editing hint until at least one project is added.
The French site is at `/`; its English version is at `/en/`.

## Preview locally

Install Ruby and Jekyll, then run:

```sh
gem install jekyll
jekyll serve
```

Open the local URL printed by Jekyll (normally `http://localhost:4000`). For
GitHub Pages, publish this repository as a Pages site; it builds the Jekyll
source automatically.