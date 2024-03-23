
```
 su -c " \
 apt update ; \
 apt install -y make unrar-free autoconf automake libtool gcc g++ gperf \
      flex bison texinfo gawk ncurses-dev libexpat-dev \
      python3-dev python3 python3-serial python-is-python3 \
      sed git unzip bash help2man wget bzip2 libtool-bin "
```

```	
 git clone --recursive https://github.com/LouisLee985/esp-open-sdk.git ; \
 cd esp-open-sdk/esptool ; \
 git checkout v1.3 ; \
 cd .. ; \
 make toolchain esptool libhal STANDALONE=n
```


---
<br>1.  https://github.com/LouisLee985/esp-open-sdk/wiki
<br>2.　https://github.com/maximkulkin/esp-homekit-demo/wiki/Build-instructions-ESP8266-(Docker)
<br>3.　https://github.com/pfalcon/esp-open-sdk/pull/391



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