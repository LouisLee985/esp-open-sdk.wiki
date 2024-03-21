Ubuntu22.04
```.profile
# ~/.profile: executed by the command interpreter for login shells.
# This file is not read by bash(1), if ~/.bash_profile or ~/.bash_login
# exists.
# see /usr/share/doc/bash/examples/startup-files for examples.
# the files are located in the bash-doc package.

# the default umask is set in /etc/profile; for setting the umask
# for ssh logins, install and configure the libpam-umask package.
#umask 022

# if running bash
if [ -n "$BASH_VERSION" ]; then
    # include .bashrc if it exists
    if [ -f "$HOME/.bashrc" ]; then
	. "$HOME/.bashrc"
    fi
fi

# set PATH so it includes user's private bin if it exists
if [ -d "$HOME/bin" ] ; then
    PATH="$HOME/bin:$PATH"
fi

# set PATH so it includes user's private bin if it exists
if [ -d "$HOME/.local/bin" ] ; then
    PATH="$HOME/.local/bin:$PATH"
fi

# export PATH="$HOME/esp-open-sdk/xtensa-lx106-elf/bin/:$PATH"
export PATH="$HOME/toolchain/xtensa-lx106-elf/bin/:$PATH"
export PATH="$HOME/toolchain/esptool/:$PATH"

# include $(SDK_PATH)/common.mk
export SDK_PATH="$HOME/esp-open-rtos$SDK_PATH"
export IDF_PATH="$HOME/esp/esp-idf$IDF_PATH"
# export SDK_PATH="$HOME/esp-homekit-devices/sdk/esp-open-rtos-rsf$SDK_PATH"

# export ESPPORT=/dev/ttyS3

# export http_proxy=http://192.168.10.118:10809
# export https_proxy=http://192.168.10.118:10809
# git config --global http.proxy socks5://192.168.10.118:10808
# git config --global https.proxy socks5://192.168.10.118:10808
```