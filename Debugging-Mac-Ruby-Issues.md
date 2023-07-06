When attempting to run the React Native app locally on a Mac, you may encounter a message like `Your Ruby version is a.b.c, but your Gemfile specified d.e.f`. If this is the case, follow the steps below.

```bash
brew update
brew install ruby-build
brew install rbenv

rbenv install d.e.f
rbenv global d.e.f
```

Next, run `echo $SHELL`. If the response is `/bin/zsh`, use the path `~/.zshrc` for `RC_PATH` below. If the response is `/bin/bash`, use the path `~/.bashrc` for `<RC_PATH>` below.

```bash
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> RC_PATH
echo 'eval "$(rbenv init -)"' >> RC_PATH
source RC_PATH
```

