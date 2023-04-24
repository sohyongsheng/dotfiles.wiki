clone to bare repo .config.git (all git files in this directory)
git clone --bare git@github.com:sohyongsheng/dotfiles.git .config.git

add this alias
alias con='git --git-dir ${HOME}/.config.git/ --work-tree ${HOME}'


don't show untracked files (eg. when doing con status)
con config --local status.showUntrackedFiles no

update submodules
con submodule update --init --recursive

checkout master, so tpm can be updated also
con submodule foreach 'git checkout master'

change email in .gitconfig to yongsheng.soh@stengg.com

con config --local --add user.email sohyongsheng@gmail.com


