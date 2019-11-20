<!-- # Files and Directories -->

<!-- MarkdownTOC -->

* [General Overview](#general-overview)
* [Directory Explanations](#directory-explanations)
  * [Important Directories](#important-directories)
  * [Important Files](#important-files)
* [Scripts & Styles](#scripts--styles)
  * [Scripts Directory](#scripts-directory)
  * [SASS \(Styling the Site\)](#sass-styling-the-site)

<!-- /MarkdownTOC -->

<a id="general-overview"></a>
## General Overview

Once you've finished installing and setting up the website on your computer, the directory structure in the project's top directory (aka the `root` directory) will look something like this:

```bash
├── _data
├── _includes
├── _layouts
├── _plugins
├── _sass
│   └── partials
├── _site
├── 2012
├── 2013
├── 2014
├── 2015
├── 2016
├── assets
│   ├── fonts
│   └── images
├── collections
│   ├── _authors
│   ├── _drafts
│   ├── _category
│   ├── _news
│   ├── _posts
│   ├── _projects
│   └── _social-links
├── docs
├── favicon
├── scripts
├── styles
└── webfonts
```

The `root` directory will also contain some important files, such as:

```bash
# Important files
├── _config.yml
├── _config_plugins_local.yml
├── Gemfile
├── index.md
```

The `root` directory will be the folder set-up when you ran the initial `git clone`. So if your project is stored in `/username/sites/PGPGlobal/`, it's the `PGPGlobal` directory.

<a id="directory-explanations"></a>
## Directory Explanations

* `assets` is where media files such as images, videos, etc live
* `collections` contains the various collections directories
  * `_authors` contains the files for the Contributors sidebar
  * `_category` contains the files with the metadata for the main Category page
  * `_news` contains the files for the `News` page. Each year has been seperated into its own markdown file.
  * `_projects` contains the project listings used on the Homepage
  * `_social-links` contains the social media images and links for the blog sidebar
  * `_posts` and `_drafts` have also been moved to here
* `_data` contains `navigation.yml`. This is where you edit the nav menu
* `_docs` contains all the documentation for the repo
  * Note: this is managed in the Wiki Repo
* `_drafts` is for any incomplete blog posts
  * Moved to `_collections`
* `favicon` contains relevant files for the favicon
* `_includes` contains template files for things like the header, footer, nav menu, etc. These can be mixed in with differen layouts.
* `_layouts`
* `_plugins` contains the archives generator. Not terribly useful otherwise
* `_posts` contains all the blog posts from.
  * Moved to `collections`
* `_sass` is where the styles for the site live. Sass ([Syntactically Awesome Style Sheets](https://sass-lang.com/)) is a pre-processor for CSS.  The central file is `minima.scss`, and the actual code is found in the various files in the `partials` directory. See below for more info.
* `_site` is the compiled version of the site. You can basically ignore this. Always make sure this is listed in your `.gitignore` file. You *do not* want to commit this to the repo.
* `scripts` contains javascript files essential for different site features
* `styles` contains any extra styles that needed to be incorporated, such as [Bootstrap](https://getbootstrap.com/) or other css files that are loaded separately from the main scss files
* `webfonts` contains the font files used by FontAwesome (important for Mobile Menu and possible other icons)
* `2012-2016` auto-generated archive folders and files.

<a id="important-directories"></a>
### Important Directories

Most of these should be pretty self explanatory. You'll notice that many of the files are in Markdown. Jekyll magically builds these files into the html files in the `_site` directory. If you want to exclude a file (say for example the readme or docs files), go to the `exclude` section of `_config.yml`.

**Top/Root Directory**

The top directory will be whatever you named the folder locally or what you see when you go to the [Staging Repo](https://github.com/pgpglobal/staging/tree/staging). For example, if I've cloned or downloaded the folder into the `/username/sites/` folder on my computer, then the root directory would be something like `/username/sites/PGPGlobal`. You can tell you're in the root folder, if it looks like the directory structure at the top of this doc.

**Data**

Right now the only file in `_data` is `navigation.yml`. This allows you to modify the main nav menu, and could also be used to create additional menus.

**Layouts**

The html files in the `_layouts` directory allow you to create custom templates for different page/post types.
  * Right now almost everything is using the `default.html` layout.
  * A cool feature of layouts is that they can extend other layouts. Pretty much all of the layouts currently inherit the `default.html` layout - as it sets the basic scaffolding for the pages on the site.

**Includes**

The `_includes` directory contains the various building blocks of the site (such as page head, footer, header and nav menu, etc).
* `head.html` is where all the javascript and css files are loaded, as well as where SEO and other relevant info is traditionally defined (though that's mostly being handled by jekyll plugins in our case)
* `footer` and `nav.html` are exactly what they sound like. There isn't a separate header file, since the header essentially is the nav menu.

**Posts**

Posts must be named in `yyyy-mm-dd-postname.md` format (otherwise Jekyll will ignore them). Additionally, there is a variety of metadata that posts can have - which we can make use of via Jekyll's `Liquid` templating language. See the [Liquid](#liquid) section for more info.


<a id="important-files"></a>
### Important Files

Mechanical Files:

* `.gitignore` tells Git what to ignore. This is great if you have local files or folders that are helpful for you, but not relevant to anyone else. (ex: I have a `scratch` directory where I keep code snippets or unidentified miscellaneous code).
* `_config.yml` contains various settings for things like: site info, plugins, collections, and backend configuration.
* `_config_plugins_local.yml` lets you override the main config file. See [Building & Serving the Site - Secondary Config File](https://github.com/pgpglobal/PGPGlobal/wiki/Building-&-Serving-the-Site#secondary-config-file) for more info.
* `Gemfile` manages packages, plugins, and Ruby "gems"
  * There is an accompanying `Gemfile.lock`. Ignore this file, unless you know that you know for sure that you need to edit it.
* `index.md` is the site's homepage


<a id="scripts--styles"></a>
## Scripts & Styles

Unless you are a site admin or web developer, this section is almost certainly irrelevant for you.

<a id="scripts-directory"></a>
### Scripts Directory

The `scripts` directory contains the following files:

* `form-validate.js` and `form-validate.min.js` validates the Contact Form (double check which is actually running)
* `gravatar.js` - fetches the Gravatar images for the Contributors sidebar
* `prefixtree.js` or `prefixtree.min.js` - auto-prefixes the rendered CSS code, for compatibility with older browsers
* `search-script.min.js - powers the search bar`

<a id="sass-styling-the-site"></a>
### SASS (Styling the Site)

Sass lets you use features that don't exist in CSS yet like variables, nesting, mixins, inheritance and other nifty goodies that make writing CSS fun again.

The styles for the site all live in the `_sass` directory, however the main stylesheet for the site is `assets/style.scss`. This is the file that Jekyll will compile into our actual CSS code. The rest of the stylesheets are located under the `_sass/_partials` directory.

At present, this folder contains the following:

```bash
_sass/
└── partials
    ├── _archive.scss
    ├── _author.scss
    ├── _base.scss
    ├── _blog.scss
    ├── _contact.scss
    ├── _content-area.scss
    ├── _home.scss
    ├── _media.scss
    ├── _nav.scss
    ├── _post-footer.scss
    ├── _privacy-tos.scss
    ├── _sidebar.scss
    ├── _structure.scss
    ├── _syntax-highlighting.scss
    └── _variables.scss
```

The main file to be aware of here is `_variables.scss`, as that contains various presets which you can use or expand to make your life easier when styling the site.

