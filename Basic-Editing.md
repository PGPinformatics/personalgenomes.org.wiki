<!-- Basic Editing -->

## Creating & Writing Posts

1. Name your post in the following format: `2016-09-23-survey-about-sharing-health-data-online.html` and save it in `collections/_drafts`. You can either use `.md` for Markdown or `.html` for HTML. You will probably want to use `.md`

2.Once you're done writing the post, move it to `collections/_posts`

3. Once you've moved it, run the archives generator by typing `ruby _plugins/curii_archives_generator.rb`. Note: you must be in the top directory `pgpglobal`. If you run into any errors, or if you edited directly on GitHub, please not this in your commit message.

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
2. The Timezone Offset should reflect the region where you authored the post. For example: should New York would either be -05:00 (Standard) or -4:00 (Daylight Savings Time). You can find a list of Timezone Offsets [here](https://en.wikipedia.org/wiki/List_of_UTC_time_offsets)

### Linking to other local posts

Use the `post_url` tag to link to other posts without having to worry about the URLs breaking when the site permalink style changes. Example:

`[Link text]({% post_url 2011-04-14-free-million-dollar-idea-package-carriers-b2b-success %})`

## Author Pages

In addition to writing your posts, you must create an Author page.

1. In the `collections/_authors/` folder, name your file `firstname_lastname.md`.
2. Include the following information:

```yaml
---
name: First Last
gravatar_name: first_last
email: your@email.com
---
```

## Git Commit and Push the Changes

Once you're totally done with all your article writing, and you've generated the archive pages, you have two options.

1. Go to the [PGP Global - Staging repo](https://github.com/pgpglobal/staging) and manually add the pages with the editor there.
2. Commit locally and then push to to the [staging repo](https://github.com/pgpglobal/staging)

### Manually Adding the Pages on Github

1. Finish the post on your computer, then navigate to the the PGP Global staging repo. The relevant links are:

* Finished Posts: https://github.com/pgpglobal/staging/tree/staging/collections/_posts
* Drafts: https://github.com/pgpglobal/staging/tree/staging/collections/_drafts
* Author Page: https://github.com/pgpglobal/staging/tree/staging/collections/_authors
https://github.com/pgpglobal/staging/tree/staging

**Note**: You must be on the `staging` branch. This has been accounted for in the above links already.

2. Click create new file, then edit or copy & paste your post into the editor there. Scroll down to the bottom fill out the fields under `Commit New File`. Your commit message can be as simple as "My name: finished post 'post_name'". **Note**: Remember to include in your commit message that you didn't regenerate the archive pages.

3. Select "Create a new branch" and name it `your-name-finished-post`.  Then click "Propose new file". On the next screen, include any relevant notes, and then click `Create Pull Request`.

4. Repeat this process for the Author page

That's it - you're done!!
