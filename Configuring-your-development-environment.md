Even though we provide examples of how to set up the environment on Mac OS X, most of the steps are analogous on Linux. For example, in most cases while we use "brew" to install components on OS X, we'd use "apt-get" on Ubuntu. So, even if you're using Linux this guide may help you put all the pieces together to start developing Resource Map. If you're using Windows... well, you're brave, good luck with that :).

## Install Homebrew (only OS X users) ##

Find the instructions at: http://brew.sh/

## Install Mercurial ##


```bash
brew install hg
```

## Clone Resource Map ##


```bash
hg clone https://YOUR_USER_NAME@bitbucket.org/instedd/resource_map
```

## Install rbenv ##

```bash
brew install rbenv
```

## Install ruby-build ##

```bash
brew install ruby-build
```

## Install or upgrade Ruby ##

Run:

```bash
rbenv version
```

If you get a "rbenv: version `Xxx' is not installed" you'll need to install the appropriate Ruby version. To do that run:

```bash
rbenv install
rbenv rehash
```

## Update RubyGems ##


```bash
gem update --system
```

## Install Bundler ##

```bash
gem install bundler
```

(You may need to run this one with sudo).

## Install project gems ##

```bash
bundle
```

## Setup Database ##


```bash
rake db:setup
```

## Start Resource Map on port 3000! ##

```bash
bundle exec rails s
```