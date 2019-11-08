<!-- Basic Editing -->

<!-- MarkdownTOC -->

* [Writing Posts or Pages](#writing-posts-or-pages)
  * [Drafting Posts or Pages](#drafting-posts-or-pages)
  * [Metadata](#metadata)
* [Publishing Posts or Pages](#publishing-posts-or-pages)
  * [Posts](#posts)
  * [Pages](#pages)
  * [Author Pages](#author-pages)
  * [Regenerating the Post Archives](#regenerating-the-post-archives)
* [Updating the Repo](#updating-the-repo)
  * [Manually Adding the Pages on Github](#manually-adding-the-pages-on-github)
  * [Git Commit and Push the Changes](#git-commit-and-push-the-changes)

<!-- /MarkdownTOC -->

<a id="writing-posts-or-pages"></a>
## Writing Posts or Pages

Jekyll lets you write posts in either Markdown or HTML. You will probably find it easier to write posts in Markdown, unless you are already familiar with HTML, . While HTML allows for greater control, it requires greater proficiency. Feel free to consult this [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet), or this [HTML Cheatsheet](https://web.stanford.edu/group/csp/cs21/htmlcheatsheet.pdf).

You can use HTML in Markdown files, and vice-versa. The file extension determines what your main mode of writing will be. See [Editing Techniques](Editing-Techniques) below for more info.

<a id="drafting-posts-or-pages"></a>
### Drafting Posts or Pages

While drafting your post, if you'd like for people to be able to preview your post, you can keep it in `collections/_drafts`, and add it to the repo. Otherwise, you may keep it anywhere on your computer that you'd like. Posts in `collections/_drafts`may be previewed by adding `--drafts` to `bundle exec jekyll serve` in your terminal (see [Building & Serving the Site](Building-&-Serving-the-Site)).

<a id="metadata"></a>
### Metadata

Your blog post should have the following metadata at the top of the file. (Note: leave out the word yaml):

```yaml
---
layout: post
title: Participant directory
date: 2012-03-07 13:59:23.000000000 -05:00
categories:
- PGP
- Tapestry
author: Tom Clegg
gravatar_
permalink: "/2012/03/07/participant-directory/"
```

1. The `date` field is optional. If left out, the post will just use the date in the filename. The Date field is in the following format: `YYYY-MM-DD HH:MM:SS.MS -TZ Offset`. `Year, Month, Day, Hours, Minutes, Seconds, Timezone Offset`.
2. The Timezone Offset should reflect the region where you authored the post. For example: should New York would either be `-05:00 (Standard)` or `-4:00 (Daylight Savings Time)`. For a full list, see [Wikipedia - List of UTC Time Offsets](https://en.wikipedia.org/wiki/List_of_UTC_time_offsets)


<a id="publishing-posts-or-pages"></a>
## Publishing Posts or Pages

<a id="posts"></a>
### Posts
1. Once you've finished your posts, add it to `collections/_posts`. The easiest way to do this is to https://github.com/pgpglobal/staging/tree/gh-pages/collections/_posts Finished posts live in the `collections/_posts` folder, and musts be named in the following format: `2016-09-23-your-really-awesome-post-name.md` (or `.html` for HTML files).

2. Once you're done writing the post, move it to `collections/_posts`.

3. Optionally [regenerate the post archives](regenerating-the-post-archives) (see below). Otherwise an admin will take care of it.

<a id="pages"></a>
### Pages

If you've written a page (instead of a blog post), move it to the top directory of the repo (you will see other files like `blog.md`, `category.md`, `index.md`, etc in this directory). Then follow the instructions in [Updating the Repo](Updating-the-Repo)

<a id="author-pages"></a>
### Author Pages

Once you've finished writing your post and moved it into `collections/_posts`, please create an author page for yourself (if you don't already have one).

1. In the `collections/_authors/` folder, create a file named `firstname_lastname.md`.
2. Include the following information:

```yaml
---
name: First Last
gravatar_name: first_last
email: your@email.com
---
```

<a id="regenerating-the-post-archives"></a>
### Regenerating the Post Archives

Note: This section is primarily intended for site admins (or other particularly tech-savvy individuals):

Once a post has been moved to `collections/_posts`, the archives must be regenerated. This is done typing by running `ruby _plugins/curii_archives_generator.rb` from the top directory of the repo. If you run into any errors, or if you edited directly on GitHub, please note this in your commit message.

<a id="updating-the-repo"></a>
## Updating the Repo

Once you're totally done with all your article or page writing, you have two options:

1. Go to the [PGP Global - Staging repo](https://github.com/pgpglobal/staging) and manually add the pages with the editor there.
2. Commit locally and then push to to the [staging repo](https://github.com/pgpglobal/staging)

<a id="manually-adding-the-pages-on-github"></a>
### Manually Adding the Pages on Github

1. Finish the post on your computer, then navigate to the the PGP Global staging repo. The relevant links are:

* Finished Posts: https://github.com/pgpglobal/staging/tree/staging/collections/_posts
* Drafts: https://github.com/pgpglobal/staging/tree/staging/collections/_drafts
* Author Page: https://github.com/pgpglobal/staging/tree/staging/collections/_authors
https://github.com/pgpglobal/staging/tree/staging

**Note**: You **must** be on the `staging` branch. This has been accounted for in the above links already. Please make sure you see `Branch: staging`, as shown in the image below: Please do not add new posts to the `gh-pages` or `master` branches without prior permission.

![GitHub Repo - Staging Branch Example](assets/staging-branch-example.png)

2. Click create new file, then edit or copy & paste your post into the editor there. Scroll down to the bottom fill out the fields under `Commit New File`. Your commit message can be as simple as "My name: finished post 'post_name'". **Note**: Remember to include in your commit message that you didn't regenerate the archive pages.

3. Select "Create a new branch" and name it `your-name-finished-post`.  Then click "Propose new file". On the next screen, include any relevant notes, and then click `Create Pull Request`.

4. Repeat this process for the Author page

That's it - you're done!!

<a id="git-commit-and-push-the-changes"></a>
### Git Commit and Push the Changes

See the [Installation & Setup](Installation-&-Setup) and [Using Git](Using-Git) docs
