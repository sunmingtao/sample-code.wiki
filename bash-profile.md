    parse_git_branch() {
        git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
    }
 
    PS1="$(tput setaf 166)\u-";
    PS1+="$(tput setaf 71)\W";
    PS1+="$(tput setaf 3)\$(parse_git_branch)\ =>";
    PS1+="$(tput sgr0)";

    export PS1;

    alias ll='ls -FGlAhp'
    alias mkdir='mkdir -pv'
    alias ~='cd ~'

    # added by Anaconda3 5.2.0 installer
    export PATH="/Users/mingtao/anaconda3/bin:$PATH"
