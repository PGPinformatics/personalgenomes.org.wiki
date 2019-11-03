<!-- # Installation & Setup -->

<!-- MarkdownTOC -->

* [Installation & Dependencies](#installation--dependencies)
* [Setup](#setup)
  * [Automated Setup](#automated-setup)
  * [Manual Setup](#manual-setup)
* [Editing](#editing)
  * [Definitions](#definitions)
  * [Main Workflow](#main-workflow)
  * [Alternate Workflow](#alternate-workflow)
  * [Finalize Changes](#finalize-changes)
* [Incorporate Changes to Production Site](#incorporate-changes-to-production-site)

<!-- /MarkdownTOC -->


These instructions are being adadpted from the GET Conference repo. Note: After the initial setup, make sure to get the most up-to-date version of the docs by running `git submodule update --recursive`


<a id="installation--dependencies"></a>
## Installation & Dependencies

This website requires you to have the following installed:

* Ruby 2.6.3
* Bundler 2.0
* Jekyll 3.8.5

<a id="setup"></a>
## Setup

Clone Repo & `cd` into repo dir:
`git clone https://github.com/pgpglobal/PGPGlobal.git`

If you want to give the folder a different local name:
`git clone https://github.com/pgpglobal/PGPGlobal.git staging-pgp` (or any other desired name - mine is currently `pgpglobal`).

<a id="automated-setup"></a>
### Automated Setup

run setup.sh after cloning the repo `source setup.sh` or `. setup.sh`

<a id="manual-setup"></a>
### Manual Setup

1. **Ignore CNAME File**

You must run `git update-index --skip-worktree CNAME`. Not doing so will cause havoc between the staging and production sites.

2. Add Staging Remote & Fetch

```bash
git remote add staging https://github.com/pgpglobal/staging.git
git fetch --all
```

3. Create and checkout local staging branch
  `git checkout -b staging`
4. Tell staging to track Remote staging:gh-pages (note: you must currently be on the staging branch for this to work)
  `gb -u staging/gh-pages`
5. Optional: set `push.default` to always have staging push to staging:gh-pages.

```bash
git config push.default upstream
```

If you don't do this, then you'll have to do the following:

```bash
# To push (local) staging to (remote) staging/gh-pages
git push staging HEAD:gh-pages

# To push (local) staging to (remote) staging/staging
git push staging HEAD
```

<a id="editing"></a>
## Editing

<a id="definitions"></a>
### Definitions

* Origin: the main production repo. This will consist of the `gh-pages` branch (where the files are served from) and the `master` branch (which we're using as a sort of backup).
* Staging: the staging repo. This will consist of the `gh-pages` branch. Additionally, if someone's working on a post or some other site update, it might have a branch like `luna-post` or `menu-fix`
* Branch: Basically your own little workspace. You go off and do the work there, and then you integrate it into the main branch

<a id="main-workflow"></a>
### Main Workflow

Now that we're set up, we can work on the changes locally, push them to staging, and then once all is good, push to the production site.

1. Run `git fetch --all` to get a record of any changes that were made to the branches currently on your local environment. This will show you something like the following:

```bash
Fetching origin
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 1), reused 3 (delta 1), pack-reused 0
Unpacking objects: 100% (3/3), done.

## Here's the part we're looking for ##
From https://github.com/pgpglobal/PGPGlobal
   06e5b6e2..7c70bbb3  master     -> origin/master
   06e5b6e2..7c70bbb3  gh-pages   -> origin/gh-pages
Fetching staging
From https://github.com/pgpglobal/staging
   8423748e..7c70bbb3  gh-pages   -> staging/gh-pages

```

Whichever branches have been changed will show up here. So in the example above, the following have changed:

* `origin/master`
* `origin/gh-pages`
* `staging/gh-pages`

Most of the time after doing this, you should just be able to `git pull` (`fetch` and `merge` changes). The exception will be if you have changed a file locally and the file has separately been changed on the remote repo. If you run into that, see [Dealing with Merge Conflicts]()

2. Create a branch for the feature you're working on. Ex: if you're working on a post, you might type `git checkout -b abbrev-post-name`. If you're making changes to the menu, you might type `git checkout -b luna-nav-menu` or `nav-menu-fix`, etc.
3. Once you've made your changes, run `bundle exec jekyll serve` to test it out locally
4. If everything looks good, then switch to `staging`, merge the new changes, and push to `staging/gh-pages`. Example:

```bash

# Let's say we named our branch new-feature

# Go back to the main staging branch
git checkout -b staging

# Bring in the new changes
git merge new-feature

# Push the changes to the staging site.
# If you set push.default earlier, then simply git push
# Otherwise:
git push staging HEAD:gh-pages
```

<a id="alternate-workflow"></a>
### Alternate Workflow

**Note:** If you think you're going to have multiple people working on new staging features at the same time, and are worried about running into merge conflicts, then instead you can do as follows:

1. Make the new feature branch `git checkout -b new-feature`
2. Make your changes
3. Test locally via `bundle exec jekyll serve`
4. Push the `new-feature` branch to the remote staging repo. Ex: `git push new-feature staging/new-feature`
5. Sign into the GitHub Repo and make a Pull Request to integrate the new feature into the main branch. You'll need a maintainer to do this.

I think this alternative workflow may ultimately be redundant, as long as everyone is running `git pull` and/or `git fetch` properly

<a id="finalize-changes"></a>
### Finalize Changes

After everything looks great on the staging site, and you've incorporated everything into the (local) `staging` branch, then push those changes to the (remote) `staging/master` branch. This serves as a backup, so that if something gets messed up later with the `gh-pages` branch, we have a stable working version of the site.

<a id="incorporate-changes-to-production-site"></a>
## Incorporate Changes to Production Site

1. Return to your (local) master branch `git checkout master`
2. Merge the changes from the staging site `git merge staging`
3. Test that the changes are working correctly via `bundle exec jekyll serve`
4. If everything's working correctly then `git push origin master`, and setup a pull request on GitHub
5. The project maintainer can then pull those changes into the (remote) `master` branch, and once that's ready can push them to the `gh-pages`.

If you want to make this less redundant, then people can simply do `git push origin master` and the maintainer can `git pull origin master`, make sure everything's working fine and then `git push origin gh-pages`
