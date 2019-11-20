<!-- # Installation & Setup -->

<!-- MarkdownTOC -->

* [Installation & Dependencies](#installation--dependencies)
* [Setup](#setup)
  * [Automated Setup](#automated-setup)
  * [Manual Setup](#manual-setup)
* [Run the Server](#run-the-server)
* [Troubleshooting](#troubleshooting)

<!-- /MarkdownTOC -->

Note: After the initial setup, make sure to get the most up-to-date version of the docs by running `git submodule update --recursive`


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

Clone the repo & `cd` into repo's `root` directory dir:

```bash
git clone https://github.com/pgpglobal/PGPGlobal.git
cd PGPGlobal
```

If you want to give the folder a different local name:
`git clone https://github.com/pgpglobal/PGPGlobal.git staging-pgp` (or any other desired name - mine is currently `pgpglobal`).

<a id="automated-setup"></a>
### Automated Setup

run setup.sh after cloning the repo `source setup.sh` or `. setup.sh`

<a id="manual-setup"></a>
### Manual Setup

**The fast way:** If you want to do this quickly, you can literally copy & paste line by line from the `setup.sh` file in the project's root directory, and everything should work fine.

**The thorough way:** If you you want an explanation for what you're doing at each step, then follow these instructions:

1. **Ignore CNAME and _config_local.yml File**

You must run `git update-index --skip-worktree CNAME`. Not doing so will cause havoc between the staging and production sites. You should also run `git update-index --skip-worktree  _config_local.yml`. **Luna: Should I provide further explanation here?**

**About Secondary Config Files:**

> Sometimes when developing locally you'll want to use a second config file to specify things like the `url`, `baseurl`, `plugins`, `port` number, etc. If so, type `bundle exec jekyll serve --config _config.yml,_config_local.yml` when you [run the server](#run-the-server). Note that there's no space after the comma between `_config.yml,_config_local.yml`

> This is especially useful if you want to disable plugins to speed up your build time. Anything you put in your second config file will override the settings in the first.

You can find a full list of configuration settings in the [Configuring Jekyll](Configuring-Jekyll) doc.

If that all sounded like gibberish to you, don't worry about it. Just run the command `git update-index --skip-worktree  _config_local.yml`

2. Get the latest version of the docs by typing `git submodule update --init`

3. Add the remote `staging` repo and make sure we're in sync.

```bash
git remote add staging https://github.com/pgpglobal/staging.git
git fetch --all
```

4. Create and checkout our local `staging` branch (where we'll do most of the editing):
  `git checkout -b staging`

5. Tell staging to track Remote `staging:gh-pages` (note: you must currently be on the staging branch for this to work)
  `git branch -u staging/gh-pages`

6. Set `push.default` to always have our `staging` branch push to `staging:gh-pages`.

```bash
git config push.default upstream
```

**Note:** If you don't do this, then you'll have to deal with this pain every time you want to push changes:

```bash
# To push (local) staging to (remote) staging/gh-pages
git push staging HEAD:gh-pages

# To push (local) staging to (remote) staging/staging
git push staging HEAD
```

<a id="run-the-server"></a>
## Run the Server

Now that we're all setup, let's make sure that Jekyll's working.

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

Assuming that went fine, go visit the site in your browser. By default, the address will be `localhost:4000` - so type that into your browser's address bar. **Note:** sometimes on the first run, your browser will return a "This site can't be reached" error. If that happens, just kill the server from your terminal, with `Ctrl-C`, and then run `bundle exec jekyll serve` again.

Assuming everything ran fine, and that the site worked and you've killed it with `Ctrl-C`, then go check out the [Basic Editing](Basic-Editing) doc!

<a id="troubleshooting"></a>
## Troubleshooting

On the other hand, if your terminal gave you an error message when you tried to run the server, head over to the [Troubleshooting](Troubleshooting) doc or contact Luna (preferably with a c/p of the error message, or screenshot) to help get it sorted out.

