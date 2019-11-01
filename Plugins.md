<!-- # Jekyll Plugins -->

Jekyll works with plugins that handle things like Caching, Sitemaps, SEO, Redirection, etc.

<!-- MarkdownTOC -->

* [GitHub Pages](#github-pages)
* [Local Development](#local-development)
* [Jekyll Without Plugins](#jekyll-without-plugins)
* [Plugin Docs](#plugin-docs)

<!-- /MarkdownTOC -->

<a id="github-pages"></a>
## GitHub Pages

GitHub Pages restricts what plugins it will allow to run. While you can run other plugins locally, their effects might not show up on GH Pages - so it's best to stick with what's on the Approved list. I've made an exception for the [jekyll-admin](https://github.com/jekyll/jekyll-admin) plugin.

GitHub Pages Default Plugins:

* jekyll-coffeescript
* jekyll-gist
* jekyll-github-metadata
* jekyll-paginate
* jekyll-relative-links
* jekyll-optional-front-matter
* jekyll-readme-index
* jekyll-default-layout
* jekyll-titles-from-headings

GitHub Pages Optional Plugins:

* jekyll-feed
* jekyll-redirect-from
* jekyll-seo-tag
* jekyll-sitemap
* jekyll-avatar
* jemoji
* jekyll-mentions
* jekyll-include-cache

<a id="local-development"></a>
## Local Development

FOr local development, you might not want to have all the plugins running, as they may slow things down. Example: there's no reason you'd need `jekyll-feed` or `jekyll-seo-tag` off. A good way to deal with this is to have an untracked secondary config file (see [Using Git](Using-Git.md)).

I'd recommend setting your local plugins in `config_dev.yml` to the following:

```yaml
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

<a id="jekyll-without-plugins"></a>
## Jekyll Without Plugins

While plugins are super useful for most things, sometimes a plugin-less solution ends up being better. For example, the Search Bar was implemented using [Simple Jekyll Search](https://github.com/christian-fei/Simple-Jekyll-Search)

<a id="plugin-docs"></a>
## Plugin Docs

Here are links to the Plugins' documentation pages

* https://github.com/jekyll/jekyll-admin
* https://github.com/jekyll/jekyll-feed
* https://github.com/benbalter/jekyll-include-cache
* https://github.com/jekyll/jekyll-redirect-from
* https://github.com/jekyll/jekyll-seo-tag
* https://github.com/jekyll/jekyll-sitemap
* https://github.com/benbalter/jekyll-titles-from-headings
