
1. Clone this repo to a bare repo called `.config.git`. This contains
   all the files that Git needs for its internal operation. By
   convention, the bare repo ends with a `.git` extension.
   
       git clone --bare git@github.com:sohyongsheng/dotfiles.git ~/.config.git

2. Add this alias `con`. This is like the normal `git` command, but
   specifies the Git directory (internal files that Git uses), and the
   working tree (actual files that we work on). We can use this alias
   `con` in replacement of `git`, e.g. `con status`, `con branch`, `con
   push`, etc.

       alias con='git --git-dir ${HOME}/.config.git/ --work-tree ${HOME}'

3. Don't show untracked files when doing `con status`. Otherwise, Git
   would recursively list all files from the home directory, which would
   either lag our computer or  flood the entire screen.

       con config status.showUntrackedFiles no

4. Configure the bare repo to add remote-tracking branches. By default,
   bare repos don't have working trees, and hence Git doesn't expect us
   to push/pull on bare repos, so Git didn't create remote-tracking
   branches.

       con config --add remote.origin.fetch "+refs/heads/*:refs/remotes/origin/*"

5. Checkout the files from the bare repo onto the working tree.

       con checkout master


6. Clone submodules. These are normally plugins.

       con submodule update --init --recursive

7. The above command `submodule update` leaves each sub-repository in a
   detached HEAD state. This may be problematic for plugin managers.
   E.g. Tmux Plugin Manager (tpm) complains that we need to checkout the
   master branch. So, it's good to run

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



