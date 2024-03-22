Ubuntu22.04
<br>.profile

```shell
sed -i '$a\\n\export PATH="$HOME/esp-open-sdk/xtensa-lx106-elf/bin/:$PATH"' ~/.profile
sed -i '$a\\n\export SDK_PATH="$HOME/esp-open-rtos$SDK_PATH"' ~/.profile

sed -i '$a\\n\export PATH="$HOME/esp-open-sdk/xtensa-lx106-elf/bin/:$PATH"\ \n\
export SDK_PATH="$HOME/esp-open-rtos$SDK_PATH"' ~/.profile
```

/etc/profile
```

sed -i '$a\\n\export SDK_PATH="$HOME/esp-open-rtos$SDK_PATH"' ~/../../etc/profile 
sed -i '$a\\n\export PATH="$HOME/esp-open-sdk/xtensa-lx106-elf/bin/:$PATH"' ~/../../etc/profile 
```