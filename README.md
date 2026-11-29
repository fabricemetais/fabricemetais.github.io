# Jekyll portfolio

A lightweight, responsive portfolio built with Jekyll and plain CSS.

## Customize

- Update the site title, name, headline, introduction, and email in `_config.yml`.
- Add projects to `_data/projects.yml`. Each project can have `name`, `category`,
  `year`, `description`, and `url` fields.
- Edit the links in `_data/navigation.yml` to change the page navigation.
- Change the visual theme in `assets/css/style.css`.

The projects section displays an editing hint until at least one project is added.

## Preview locally

Install Ruby and Jekyll, then run:

```sh
gem install jekyll
jekyll serve
```

Open the local URL printed by Jekyll (normally `http://localhost:4000`). For
GitHub Pages, publish this repository as a Pages site; it builds the Jekyll
source automatically.