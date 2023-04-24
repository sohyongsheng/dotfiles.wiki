clone to bare repo .config.git (all git files in this directory)
git clone --bare git@github.com:sohyongsheng/dotfiles.git .config.git

add this alias
alias con='git --git-dir ${HOME}/.config.git/ --work-tree ${HOME}'


