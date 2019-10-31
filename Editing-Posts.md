# Editing-Posts

Note: After creating or editing new posts, you may need to run `ruby  _plugins/luna_archives_generator.rb` or `python archives.py`, in order to make sure the new post is added to the relevant Archive & Category pages. I'm working on automating this (if it's not already)

There are various methods for editing posts. You can either:

1. Edit locally with a text editor
2. Edit locally with [Jekyll Admin](jekyll-admin)
3. Edit via GitHub (Really not recommended)

For text editors, if you don't have a preference already, I recommend [Sublime Text](https://www.sublimetext.com/) There are a lot of useful packages for Jekyll Editing:

* CSS 3
* HTML 5
* HTML Prettify - If you c/p HTML from somewhere, this will make it easier to read.
* Jekyll - Jekyll Snippets
* Liquid - Snippets for Jekyll's template language
* Markdown Extended - Syntax Highlighting for Markdown files
* Markdown Preview - If you're working on a pure markdown file (like this Doc, this will let you preview it in the browser)
* MarkdownToC - This is what I generate the Table of Contents with
* Sublime Linter (Advanced usage) - Double checks your code for you


## Markdown or HTML?

The awesome thing about Jekyll is that you can write posts in either Markdown or HTML. There are various advantages and disadvantages to each, but generally speaking: Markdown tends to be simpler and more straightforward, allowing for a much simpler writing process; HTML can be a bit more complex to read, but provides for fuller control over what you're writing.

In either case, they can both utilize [Liquid Templating](Liquid-Templates.md) in order to be DRY (Don't Repeat Yourself).

One thing I like about writing in HTML is that you can retain the indentation formatting a bit better. While you can use either HTML or Markdown in any given file, the way that Jekyll inteprets your file will be determined by the file extension (`.html` for HTML and `.md` `.MARKDOWN`, etc for Markdown)

