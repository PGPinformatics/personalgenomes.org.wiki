# Gravatars

The Contributors box on the sidebar uses what's known as [Gravatar API](https://en.gravatar.com/site/implement/) (short for Global Avatar). This is a service that Automattic came up with that allows you to grab a user or author's most up-to-date avatar, instead of having to always update it manually.

This requires the following elements:

1. A post with the `author` defined
2. An individual author page in `/authors/` with the author's `email` defined
3. The code that calls the script and renders the gravatar.

works via a magical script in `scripts/gravatar.js`

Example:

1. A post with the relevant Front Matter metadata

_posts/2016-09-23-survey-about-sharing-health-data-online.html:

```yaml
---
layout: post
title: Survey about sharing health data online
date: 2016-09-23 12:35:34.000000000 -04:00
categories: ["Uncategorized"]
display_name: hk
first_name: Hope
last_name: Kroog
permalink: "/2016/09/23/survey-about-sharing-health-data-online/"
---
```

2. An Author's file with required metadata

_authors/hopekroog.md:

```yaml
---
name: Hope Kroog
gravatar_name: hope
email: hope@openhumans.org
---
```

Note: may of the author files contain the `image` and `src_original` fields. These are deprecated, and no longer necessary.

3. The code that renders the Gravatar in the Blog sidebar
_includes/sidebar.html:

```html
<div id="author_grid-2" class="widget widget_author_grid">
  <h2 class="widget-title">Contributors</h2>
  <ul>
    {% for author in site.authors %}
    {% if author.email %}
      <script>
        document.write('<li><a id="{{ author.gravatar_name }}" href="{{ site.url }}{{ site.baseurl }}{{ author.url }}">')
        document.write('<img src="' + get_gravatar('{{ author.email }}', 48) + '" alt="Author thumbnail for {{ author.name }}" class="avatar avatar-48 grav-hased" height="48" width="48" /></a></li>');
      </script>

    {% endif %}

    {% endfor%}
  </ul>
</div>
```

