<!-- # Installation & Setup -->

<!-- MarkdownTOC -->

* [Installation & Dependencies](#installation--dependencies)
* [Setup](#setup)
  * [Automated Setup](#automated-setup)
  * [Manual Setup](#manual-setup)
    * [Update Git's Index](#update-gits-index)
      * [About Secondary Config Files:](#about-secondary-config-files)
    * [Sync the Docs and Repos](#sync-the-docs-and-repos)
    * [Setup Branch Tracking & Push Settings](#setup-branch-tracking--push-settings)
* [Run the Server](#run-the-server)
* [Troubleshooting](#troubleshooting)

<!-- /MarkdownTOC -->

Note: if you are confused by some of the terminology below, feel free to check the [Glossary](Glossary).

<a id="installation--dependencies"></a>
## Installation & Dependencies

This website requires you to have the following installed:

* Ruby 2.6.3
* Bundler 2.0
* Jekyll 3.8.5

Start by installing Ruby (see https://www.ruby-lang.org/en/documentation/installation/). Once you've sucessfully installed Ruby:

* Install Bundler: `gem install bundler`
* Install Jekyll: `gem install jekyll bundle`

<a id="setup"></a>
## Setup

Clone the repo & `cd` (change directory) into the repo's `root` directory dir:

```bash
git clone https://github.com/pgpglobal/PGPGlobal.git
cd PGPGlobal
```

If you want to give the folder a different local name, you can type:

```bash
# replace staging-pgp with any desired name - mine is currently pgpglobal.
git clone https://github.com/pgpglobal/PGPGlobal.git staging-pgp
cd staging-pgp
```

<a id="automated-setup"></a>
### Automated Setup

Run `setup.sh` after cloning the repo, by typing `source setup.sh`

<a id="manual-setup"></a>
### Manual Setup

**Quick Setup**

If you want to do this quickly, you can literally copy & paste line by line from the `setup.sh` file (found in the project's top directory), and everything should work fine.

**Thorough Setup**

<a id="update-gits-index"></a>
#### Update Git's Index

1. Tell git to ignore changes to the `CNAME` and `_config_local.yml` files:

`git update-index --skip-worktree CNAME`

`git update-index --skip-worktree _config_local.yml`

The `CNAME` file contains the site's domain info. **Note:** not running `git update-index --skip-worktree CNAME` will cause havoc between the staging and production sites when you make your edits. **You must make sure to run this command**

`_config_local.yml` allows us to make changes to our secondary config file locally without worrying about git accidentally pushing them to the main repo. Running `git update-index --skip-worktree _config_local.yml` allows us to make those changes, without worry about git accidentally uploading them to the remote repo.

<a id="about-secondary-config-files"></a>
##### About Secondary Config Files:

> Sometimes when developing locally you'll want to use a second config file to specify things like the `url`, `baseurl`, `plugins`, `port` number, etc. If so, type `bundle exec jekyll serve --config _config.yml,_config_local.yml` when you [run the server](#run-the-server). **Note:** that there's no space after the comma between `_config.yml,_config_local.yml`

> This is especially useful if you want to disable plugins to speed up your build time. Anything you put in your second config file will override the settings in the first.

You can find a full list of configuration settings in the [Configuring Jekyll](Configuring-Jekyll) doc.

<a id="sync-the-docs-and-repos"></a>
#### Sync the Docs and Repos

2. Optional: Get the latest version of the docs by typing `git submodule update --init`. Alternately, you can always find them here https://github.com/pgpglobal/PGPGlobal/wiki/

3. Add the remote `staging` repo and make sure everything's in sync:

```bash
git remote add staging https://github.com/pgpglobal/staging.git
git fetch --all
```

<a id="setup-branch-tracking--push-settings"></a>
#### Setup Branch Tracking & Push Settings

4. Create and checkout our local `staging` branch (where we'll do most of the editing):

`git checkout -b staging`

> The `-b` flag tells git to create the new branch. In the future you will only need to type `git checkout staging`, since the branch will already exist.

5. Tell `staging` to track the remote `staging:gh-pages` branch:

`git branch -u staging/gh-pages`

**Note:** It's essential to make sure you're on the `staging` branch when you do this. If you're unsure what branch you're on, type `git branch` and make sure you see an asterisk next to staging:

```bash
$ git branch
  gh-pages
* staging
```

6. Set `push.default` to `upstream` so that our branches always push (upload) our changes to the right repo. (`staging` -> `staging:gh-pages` and `gh-pages` to `origin:gh-pages`).

```bash
git config push.default upstream
```

Now we can simply type `git push` everytime we want to update the remote server.

**Note:** If you don't do this, then you'll have to manually specify every time you want to push changes:

```bash
<a id="to-push-local-staging-to-remote-staginggh-pages"></a>
# To push (local) staging to (remote) staging/gh-pages
git push staging HEAD:gh-pages

<a id="to-push-local-gh-pages-to-remote-origingh-pages"></a>
# To push (local) gh-pages to (remote) origin/gh-pages
git push origin HEAD:gh-pages
```

That's it - our setup's all done!

<a id="run-the-server"></a>
## Run the Server

Now that we're all set-up, let's make sure that Jekyll's working.

In the root directory of the repo, run `bundle exec jekyll serve`. If that's working alright, then you'll see something like this:

```bash
Configuration file: _config.yml
Configuration file: _config_plugins_local.yml
            Source: C:/Users/lunac/sites/pgpglobal
       Destination: C:/Users/lunac/sites/pgpglobal/_site
 Incremental build: disabled. Enable with --incremental
      Generating...
       Jekyll Feed: Generating feed for posts
                    done in 25.261 seconds.
 Auto-regeneration: enabled for 'C:/Users/lunac/sites/pgpglobal'
  JekyllAdmin mode: production
    Server address: http://127.0.0.1:4000
  Server running... press ctrl-c to stop.
```

Assuming that went fine, go visit the site in your browser. By default, the address will be `localhost:4000` - so type that into your browser's address bar.

**Note:** sometimes on the first run, your browser will return a "This site can't be reached" error. If that happens, just kill the server from your terminal, with `Ctrl-C`, and then run `bundle exec jekyll serve` again.

Assuming everything ran fine, and that the site worked and you've killed it with `Ctrl-C`, then go check out the [Basic Editing](Basic-Editing) doc!

<a id="troubleshooting"></a>
## Troubleshooting

If you ran into errors with any of the above, head over to the [Troubleshooting](Troubleshooting) doc or contact Luna (preferably with a copy/pasted error message, or ascreenshot) to help get it sorted out.
