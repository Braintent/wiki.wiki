```sh
alias cd..='cd ..'
alias ..='cd ..'

alias update='sudo torify apt-get update'
alias upgrade='sudo torify apt-get dist-upgrade'
```

... и на выбор:

1. [An Introduction to Useful Bash Aliases and Functions](https://www.digitalocean.com/community/tutorials/an-introduction-to-useful-bash-aliases-and-functions)
2. [30 Handy Bash Shell Aliases For Linux / Unix / Mac OS X](http://www.cyberciti.biz/tips/bash-aliases-mac-centos-linux-unix.html)

### ВАЖНО!
Алиасы сохраняются только на время сессии.
Чтобы они работали постоянно, нужно:

1. В `~/.bashrc` проверить наличие следующего кода/добавить его:

    ```sh
    if [ -f ~/.bash_aliases ]; then
        . ~/.bash_aliases
    fi
    ```
2. Cкопировать существующие алиасы в файл `~/.bash_aliases`:

    ```sh
    alias > ~/.bash_aliases
    ```
