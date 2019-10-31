# Creating New Blog Posts and Authors

<!-- MarkdownTOC -->

* [Blog Posts](#blog-posts)
  * [Name & Location](#name--location)
  * [Metadata](#metadata)
  * [Post Excerpts & Read More](#post-excerpts--read-more)
* [Authors](#authors)

<!-- /MarkdownTOC -->

<a id="blog-posts"></a>
## Blog Posts

<a id="name--location"></a>
### Name & Location

All blog posts must be in the `_posts` directory (or the `_drafts` directory, if unfinished). The file names must look like `YEAR-MONTH-DAY-title.MARKUP`. Ex: `2011-12-31-new-years-eve-is-awesome.md` or `2012-09-12-how-to-write-a-blog.html`

<a id="metadata"></a>
### Metadata

At a minimum, a blog post needs the `layout` and `title` and `categories ` fields defined in its front matter. Here is a full list of useful metadata variables (with sample values), as of the time of writing:

```yaml
layout: post
title: Participant directory
date: 2012-03-07 13:59:23.000000000 -05:00
categories:
- PGP
- Tapestry
tags:
- public profiles
author: Tom Clegg
display_name: Tom Clegg
permalink: "/2012/03/07/participant-directory/"
```

Notes:
* The order of the metadata fields at the top of the file doesn't matter
* `layout` should always be `post`
* The `date` field doesn't need anything beyond `YYYY-MM-DD`, but otherwise can include the following: `YYYY-MM-DD HH:MM:SS.MS TIMEZONE-OFFSET`
* `tags` is actually useless in the current implementation of the site. This can be changed if needed, but based on the setup, it seemed redundant
* `categories` can also be specified as such: [`"Uncatagorized", "PGP", "Etc"`]
  * If you're unsure what to categorize a new post as, you should set it as `["Uncatagorized"]`. The site isn't currently set up to handle posts with no specified categories. Regardless: [Explicit is better than implicit](https://www.python.org/dev/peps/pep-0020/).
* The previously imported posts have a lot of extra data that was created and utilized by WordPress, but not useful in the current implementation. Feel free to ignore it

<a id="post-excerpts--read-more"></a>
### Post Excerpts & Read More

If you have a long post (or even a medium-length) post, you should add an excerpt seperator `<!--more-->` to the post. This allows the main blog page to display the excerpt, instead of the full post. This saves load time and reader frustration.

You can pull the post excerpt elsewhere on the site via the `post.excerpt` tag. Example:

```html
<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url }}">{{ post.title }}</a>
      {{ post.excerpt }}
    </li>
  {% endfor %}
</ul>
```

<a id="authors"></a>
## Authors

Author files are very straightforward and should have the following front matter data:

```yaml
---
name: Hope Kroog
gravatar_name: hope
email: hope@openhumans.org
---
```

In theory, they can also have an `image` field, or other custom fields; but the site isn't currently set up to process or utilize those tags in anwyay.


