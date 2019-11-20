<!-- # Troubleshooting -->
In progress - will contain more examples.

## Bundler Errors

If you get errors about packages when trying to `jekyll serve` or `jekyll build`, try the following:

1. Make sure you're running `bundle exec jekyll serve` and not just `jekyll serve`
2. Try running `bundle update`

<a id="troubleshooting---specific-errors"></a>
## Troubleshooting - Specific Errors

1. If `jekyll 3.8.5 | Error:  undefined method empty?' for 2012:Integer` comes up after building or serving the site, run `ruby _plugins/luna_archives_generator.rb`

2. Post Footer - Font Awesome - Share Icons

If the post icons aren't working for any reason, then Luna needs to add the domain name
