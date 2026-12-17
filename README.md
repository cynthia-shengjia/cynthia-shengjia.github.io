# Shengjia Zhang's academic homepage

A minimal Jekyll homepage with typography, spacing, and link colors inspired by [Stephen Tian's website](https://s-tian.github.io/). The site keeps the biography, interests, research, and awards on one page, with navigation to each section.

## Editing the site

- `index.html`: biography, interests, research introduction, and awards.
- `_posts/*.markdown`: publications. The homepage automatically lists posts in the `research` category, newest first. Keep titles, authors, venue, and resource links in the front matter; the first paragraph supplies the homepage summary.
- `_config.yml`: name, email, profile links, site URL, and analytics ID.
- `style.scss`: layout, typography, colors, and responsive styles.
- `_layouts/` and `_includes/`: shared page templates and publication links.

Publication pages have their own `/publications/:title/` URLs, so they do not overwrite the homepage. Use `image: /images/example.png` with a matching file at `tn/images/example.png` for the publication page's method figure.

## Preview and publishing

The local `_preview/index.html` file provides a static snapshot of the redesigned homepage. This preview requires no installation, uses local images and styles, and does not run analytics. It is excluded from Git and the published Jekyll site. The snapshot does not automatically update when source files change.

The site remains compatible with GitHub Pages' Jekyll build. Publish the source through the repository's existing GitHub Pages workflow; no local Ruby installation is required. No packages or dependencies were added to this project.

The original site was based on [Jekyll Now](https://github.com/barryclark/jekyll-now) and [Jon Barron's website](https://jonbarron.info/). Images, publications, and personal documents belong to their respective owners.
