# ~/.bashrc: executed by bash(1) for non-login shells.
# see /usr/share/doc/bash/examples/startup-files (in the package bash-doc)
# for examples

# If not running interactively, don't do anything
case $- in
    *i*) ;;
      *) return;;
esac

# don't put duplicate lines or lines starting with space in the history.
# See bash(1) for more options
HISTCONTROL=ignoreboth

# append to the history file, don't overwrite it
shopt -s histappend

# for setting history length see HISTSIZE and HISTFILESIZE in bash(1)
HISTSIZE=1000
HISTFILESIZE=2000

# check the window size after each command and, if necessary,
# update the values of LINES and COLUMNS.
shopt -s checkwinsize

# If set, the pattern "**" used in a pathname expansion context will
# match all files and zero or more directories and subdirectories.
#shopt -s globstar

# make less more friendly for non-text input files, see lesspipe(1)
[ -x /usr/bin/lesspipe ] && eval "$(SHELL=/bin/sh lesspipe)"

# set variable identifying the chroot you work in (used in the prompt below)
if [ -z "${debian_chroot:-}" ] && [ -r /etc/debian_chroot ]; then
    debian_chroot=$(cat /etc/debian_chroot)
fi

# set a fancy prompt (non-color, unless we know we "want" color)
case "$TERM" in
    xterm-color|*-256color) color_prompt=yes;;
esac

# uncomment for a colored prompt, if the terminal has the capability; turned
# off by default to not distract the user: the focus in a terminal window
# should be on the output of commands, not on the prompt
#force_color_prompt=yes

if [ -n "$force_color_prompt" ]; then
    if [ -x /usr/bin/tput ] && tput setaf 1 >&/dev/null; then
	# We have color support; assume it's compliant with Ecma-48
	# (ISO/IEC-6429). (Lack of such support is extremely rare, and such
	# a case would tend to support setf rather than setaf.)
	color_prompt=yes
    else
	color_prompt=
    fi
fi

if [ "$color_prompt" = yes ]; then
    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
else
    PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '
fi
unset color_prompt force_color_prompt

# If this is an xterm set the title to user@host:dir
case "$TERM" in
xterm*|rxvt*)
    PS1="\[\e]0;${debian_chroot:+($debian_chroot)}\u@\h: \w\a\]$PS1"
    ;;
*)
    ;;
esac

# enable color support of ls and also add handy aliases
if [ -x /usr/bin/dircolors ]; then
    test -r ~/.dircolors && eval "$(dircolors -b ~/.dircolors)" || eval "$(dircolors -b)"
    alias ls='ls --color=auto'
    #alias dir='dir --color=auto'
    #alias vdir='vdir --color=auto'

    alias grep='grep --color=auto'
    alias fgrep='fgrep --color=auto'
    alias egrep='egrep --color=auto'
fi

# colored GCC warnings and errors
#export GCC_COLORS='error=01;31:warning=01;35:note=01;36:caret=01;32:locus=01:quote=01'

# some more ls aliases
alias ll='ls -alF'
alias la='ls -A'
alias l='ls -CF'

# Add an "alert" alias for long running commands.  Use like so:
#   sleep 10; alert
alias alert='notify-send --urgency=low -i "$([ $? = 0 ] && echo terminal || echo error)" "$(history|tail -n1|sed -e '\''s/^\s*[0-9]\+\s*//;s/[;&|]\s*alert$//'\'')"'

# Alias definitions.
# You may want to put all your additions into a separate file like
# ~/.bash_aliases, instead of adding them here directly.
# See /usr/share/doc/bash-doc/examples in the bash-doc package.

if [ -f ~/.bash_aliases ]; then
    . ~/.bash_aliases
fi

# enable programmable completion features (you don't need to enable
# this, if it's already enabled in /etc/bash.bashrc and /etc/profile
# sources /etc/bash.bashrc).
if ! shopt -oq posix; then
  if [ -f /usr/share/bash-completion/bash_completion ]; then
    . /usr/share/bash-completion/bash_completion
  elif [ -f /etc/bash_completion ]; then
    . /etc/bash_completion
  fi
fi

export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion

# pyenv
export PYENV_ROOT="$HOME/.pyenv"
[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init - bash)"

# curl 
# snapd 
# sudo snap install code --classic 
# Git 
git config --global user.name "user"
git config --global user.email "user@example.com"
# sets main as the default branch name, enables rebase on pull, and caches credentials
git config --global init.defaultBranch main
git config --global pull.rebase true
git config --global core.editor "vim"
# SSH Keys (generate and add an SSH key for Git on Ubuntu) (3 / 5 DONE)
ssh-keygen -t ed25519 -C "user@example.com"
# Press twice for no passphrase.
# Verification: Your terminal displays a randomart image and confirms that your public key was saved to /home/<user>/.ssh/id_ed25519.pub.
# /home/user-muhammad-user/.ssh/id_ed25519.pub
# xxx

eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
# Identity added: /home/user-muhammad-user/.ssh/id_ed25519 (user@example.com)
# Print and copy your public key and add to target Git provider:
# Bitbucket (Comp)
# Go to Personal Settings > SSH Keys > Add Keys.
# Paste the key and save. 
# Test Connection
ssh -T git@github.com
ssh -T git@bitbucket.com
# Terraform
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
## add repo using noble
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com noble main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y terraform
terraform version

# google cloud sdk + GKE auth plugin
curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee /etc/apt/sources.list.d/google-cloud-sdk.list
sudo apt update && sudo apt install -y google-cloud-cli google-cloud-cli-gke-gcloud-auth-plugin
gcloud --version

# pyenv
curl -fsSL https://pyenv.run | bash
cat >> ~/.bashrc << 'EOF'

# pyenv
export PYENV_ROOT="$HOME/.pyenv"
[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init - bash)"
EOF

nvm & npx

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
# 1. Load nvm in the current shell (the installer added this to ~/.bashrc)
source ~/.bashrc

# 2. Install the latest LTS Node (includes npm and npx)
nvm install --lts
nvm use --lts
nvm alias default 'lts/*'

# 3. Verify
node -v && npm -v && npx -v
# 4. Add Npx and claude anthropic skill
npx skills add anthropics/skills --list

# kubectl kubectx kubens k9s
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl && rm kubectl
sudo git clone https://github.com/ahmetb/kubectx /opt/kubectx
sudo ln -sf /opt/kubectx/kubectx /usr/local/bin/kubectx
sudo ln -sf /opt/kubectx/kubens /usr/local/bin/kubens
curl -sL https://github.com/derailed/k9s/releases/latest/download/k9s_Linux_amd64.tar.gz | sudo tar -xz -C /usr/local/bin k9s

# Network tools
sudo apt update
sudo apt install -y dnsutils traceroute iputils-tracepath mtr-tiny netcat-openbsd net-tools whois tcpdump openssl curl whois

# VIM
sudo apt install vim
<!-- " Disable vi compatibility
set nocompatible

" General usability
syntax on
set number
set showmatch
set hlsearch
set incsearch
set ignorecase
set smartcase
set wildmenu
set wildmode=list:longest

" Indentation (4 spaces)
set tabstop=4
set shiftwidth=4
set softtabstop=4
set expandtab
set autoindent
set smartindent

" Buffer management
set hidden
set nobackup
set nowritebackup
set noswapfile

" Plugins (optional but recommended)
" Install vim-sensible for additional sensible defaults
" Bundle 'tpope/vim-sensible'    -->
" Smarter language-aware indentation (replaces smartindent)
filetype plugin indent on

" Visual & UI improvements
set relativenumber          " Hybrid line numbers for easier vertical jumps
set cursorline              " Subtle highlight on the current line
set scrolloff=8             " Keep 8 lines visible above/below cursor when scrolling
set signcolumn=yes          " Prevent text shifting when signs/errors appear
set termguicolors           " Enable 24-bit RGB colors in modern terminals

" Better split behavior
set splitbelow              " Open horizontal splits below current window
set splitright              " Open vertical splits to the right of current window

" System clipboard & mouse support
set clipboard=unnamedplus   " Yank/paste directly with system clipboard (+ register)
set mouse=a                 " Enable mouse scrolling and resizing

" Persistent undo (survives closing Vim)
set undofile
set undodir=~/.vim/undodir

# custom alias
# ALIAS K8s
alias k=kubectl
alias kd='kubectl describe'
alias kgp='kubectl get pod'
alias kgd='kubectl get deploy'
alias kgs='kubectl get svc'
alias kgcm='kubectl get configmap'
alias kgi='kubectl get ingress'
alias kgnd='kubectl get nodes'
alias wkgp='watch kubectl get pod'
alias wkgn='watch kubectl get nodes'
alias ktpd='kubectl top pod'
alias ktpn='kubectl top nodes'

# ALIAS GIT
alias ga='git add .'
alias gcmsg='git commit -m'
alias ggpush='git push origin "$(git_current_branch)"'
alias gc='git clone'