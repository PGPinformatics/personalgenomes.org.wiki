# Using-Git

## Secondary Config File

Sometimes when developing locally you'll want to use a second
config file to specify things like the `url`, `baseurl`, `plugins`, etc.
If this is the case, simply type `bundle exec jekyll serve --config _config.yml _config_local.yml`, etc as necessary.

This is especially useful if you want to disable plugins to speed up your build time. Anything you put in your second config file will override the settings in the first.

Example local config file:

```yaml
url: "http://localhost:4000"
baseurl: /PGPGlobal

plugins:
  - github-pages
  - jekyll-admin
  - jekyll-include-cache
  # - jekyll-feed
  - jekyll-redirect-from
  # - jekyll-seo-tag
  # - jekyll-sitemap
  - jekyll-titles-from-headings
```

