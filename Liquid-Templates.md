# Liquid Templating

Jekyll uses the Liquid templating language to process templates.

Generally in Liquid you output content using two curly braces e.g. {{ variable }} and perform logic statements by surrounding them in a curly brace percentage sign e.g. {% if statement %}. To learn more about Liquid, check out the official Liquid Documentation.

Liquid can be used in both HTML and Markdown contexts, and there are a variety of built-in site variables to make certain tasks easier

## Comments

A comment block is any code between {% comment %} and {% endcomment %} tags. Note: if you put these in between If or For Loops, or if you try to have nested comments, you may run into issues.

[Add examples]

## Links

A Jekyll URL involves the following:
* `url` such as `personalgenomes.org`
* `baseurl` such as `/get2015`
* the rest of your link

When writing posts, there are a variety of ways to write links

```markdown
{{ site.url }}{{ author_url | relative_url }}
{{ site.baseurl }}/category/{{ category | slugify }}
[Privacy Policy]({{ site.url }}{{ site.baseurl }}/privacy-policy)
[![image]({{ site.baseurl }}/images/category/thumb/image-1-th.jpg){: .galleryThumb}]({{ site.baseurl }}/images/category/image-1.jpg){: #galleryImage}

{{ "[![Franklin Institute](assets/images/pgp-logo.png)](http://www.fi.edu/)" | markdownify | remove: '<p>' | remove: '</p>' }}

```


## Adding Classes and ID's
Adding classes
{:.classname}
{:.class1.class2}
{:#idname}
