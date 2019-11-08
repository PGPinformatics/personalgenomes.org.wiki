The following snippets and techniques may be relevant or helpful when working on posts:

<!-- MarkdownTOC -->

* [Writing Markdown in HTML Files](#writing-markdown-in-html-files)
* [Writing HTML in Markdown Files](#writing-html-in-markdown-files)
* [Linking to other local posts](#linking-to-other-local-posts)

<!-- /MarkdownTOC -->

<a id="writing-markdown-in-html-files"></a>
## Writing Markdown in HTML Files

Note: If you write Markdown code in a `.html` file (or an HTML section in a `.md` file), you'll have to run it through the `markdownify` filter. If you write HTML code in a `.md` file, you'll have to be careful about code indentation.

In the example below, a Markdown formatted link (`[Link Name](https://url.com)`) is run through the `markdownify filter`:

```html
<p>Vist our {{ "[About page](http://somesite.org/about)" | markdownify }}</p>
```

Becomes:

Vist our [About page](http://somesite.org/about)

<a id="writing-html-in-markdown-files"></a>
## Writing HTML in Markdown Files

Normally when writing HTML, one would write something like the following:

```html
<div class="entries">
  <ul class="entry-list">
    {%- for author in site.authors -%}
    <li><a class="post-link" href="{{ author.url | relative_url }}">{{ author.name }}</a></li>
    {%- endfor -%}
  </ul>
</div>
```

When writing in Markdown, you might have to collapse the indentation, so that the Markdown parser doesn't think you're rendering `code` sections.

**Add Example Here**

<a id="linking-to-other-local-posts"></a>
## Linking to other local posts

Use the `post_url` tag to link to other posts without having to worry about the URLs breaking when the site permalink style changes. Example:

`[Link text]({% post_url 2011-04-14-free-million-dollar-idea-package-carriers-b2b-success %})`
