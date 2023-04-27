clone to bare repo .config.git (all git files in this directory)
git clone --bare git@github.com:sohyongsheng/dotfiles.git ~/.config.git

add this alias
alias con='git --git-dir ${HOME}/.config.git/ --work-tree ${HOME}'


don't show untracked files (eg. when doing con status)
con config status.showUntrackedFiles no

maybe do this???

```
con config --add remote.origin.fetch "+refs/heads/*:refs/remotes/origin/*"
```

con checkout master

update submodules
con submodule update --init --recursive

checkout master, so tpm can be updated also
con submodule foreach 'git checkout master'

link .gitconfig.common to .gitconfig
```[user]
	email = {name@email.com}
	name = {Your Name}
[include]
    path = .gitconfig.common
```

May wanna change email to personal email just for this repo:
so that commits will be personal 
con config user.email sohyongsheng@gmail.com



```
rm -rf .bash_aliases .bashrc .gitconfig .gitmodules .tmux.conf .tmux .vimrc .vim .config.git
git clone --bare git@github.com:sohyongsheng/dotfiles.git ~/.config.git
alias con='git --git-dir ${HOME}/.config.git/ --work-tree ${HOME}'
con config --local status.showUntrackedFiles no
con checkout
con submodule update --init --recursive
con submodule foreach 'git checkout master'
```

run tmux
prefix + I

run vim
run :helptags ALL



