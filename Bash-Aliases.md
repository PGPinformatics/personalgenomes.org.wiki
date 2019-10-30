# Bash Aliases

Some aliases you can use in the terminal to make your life easier. These will work for any *nix system (Linux, Mac OS, Git Bash, etc)

# Build

```bash
alias jbuild='bundle exec jekyll build'
alias jblocal='bundle exec jekyll build --config "_config.yml,_config_dev.yml"'
alias jbstage='bundle exec jekyll build --config "_config.yml,_config_staging_remote.yml"'
alias jbstglocal='bundle exec jekyll build --config "_config.yml,_config_staging_local.yml"'
```

# Serve

```bash
alias jsrv='bundle exec jekyll serve'
alias jsdev='bundle exec jekyll serve --config "_config.yml,_config_dev.yml"'
alias jstg='bundle exec jekyll serve --config "_config.yml,_config_staging_remote.yml"'
alias jstglocal='bundle exec jekyll serve --config "_config.yml,_config_staging_local.yml"'
```

# Troubleshoot/Clean

```bash
alias jclean='bundle exec jekyll clean'
```
