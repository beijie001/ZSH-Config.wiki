export ZSH=/home/username/.oh-my-zsh

export DEFAULT_USER="username"

ZSH_THEME="agnoster"

export PATH="$PATH:/home/yugui/Android/Sdk/platform-tools"

export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"

export PATH=$PATH:/opt/gradle/gradle-4.5/bin

export NDK="/home/yugui/Android/Sdk/ndk-bundle"

export NDK_ARCH="/home/username/Android/Sdk/ndk-bundle/toolchains/arm-linux-and    roideabi-4.9/prebuilt/linux-x86_64"

plugins=(git zsh-autosuggestions zsh-syntax-highlighting autojump)

source $ZSH/oh-my-zsh.sh

alias ll='ls -l'

alias la='ls -a'

alias vi='vim'
