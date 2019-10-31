# Front Matter (Metadata)

Any file that contains a YAML front matter block will be processed by Jekyll as a special file. The front matter must be the first thing in the file and must take the form of valid YAML set between triple-dashed lines. Here is a basic example:

```yaml
---
layout: post
title: Blogging Like a Hacker
---
```

Between these triple-dashed lines, you can set predefined variables (see [Jekyll Docs - Front Matter](https://jekyllrb.com/docs/front-matter/) or [Jekyll - Builtins](Jekyll-Builtins.md) for a reference) or  create custom ones of your own. These variables will then be available to you to access using Liquid tags both further down in the file and also in any layouts or includes that the page or post in question relies on.

## Examples

Front Matter is used for a variety of applications for the site

1. Author Files:

```yaml
---
name: Hope Kroog
gravatar_name: hope
email: hope@openhumans.org
---
```

2. Pages & Layouts

```yaml
---
layout: blog
class: blog-feed
title: Blog
permalink: /blog/
---
```

The `class` field above is automatically appended to certain areas in the code, defined by the `blog.html` layout

## Redirects

You can setup page redirects via `redirect_from: /alternate-url/`

For example, we want the url for the main Categories page to be `http://personalgenomes.org/category`, but we suspect the users might try to type `/categories` or `/archive` instead. So in `category.md`, we've set up the following:

```yaml
---
layout: categories
class: categories-main
title: Categories
permalink: /category/
redirect_from:
  - /categories/
  - /archive/
---
```

