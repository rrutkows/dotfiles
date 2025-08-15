Inspired by https://www.atlassian.com/git/tutorials/dotfiles

Installation
```
git clone --bare <repo-url> $HOME/.git_dotfiles
alias git_df="/usr/bin/git --git-dir=$HOME/.git_dotfiles --work-tree=$HOME"
git_df checkout
git_df config --local status.showUntrackedFiles no
```
