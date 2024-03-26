```shell
su -c " \
apt update && apt install -y \
      make unrar-free autoconf automake libtool gcc g++ gperf \
      flex bison texinfo gawk ncurses-dev libexpat-dev \
      python3-dev python3 python3-serial python-is-python3 \
      sed git unzip bash help2man wget bzip2 libtool-bin "
```

```shell
cd ~ ; \	
git clone --recursive https://github.com/LouisLee985/esp-open-sdk.git ; \
cd esp-open-sdk/esptool ; \
git checkout v1.3 ; \
cd .. ; \
make toolchain esptool libhal STANDALONE=n
```
---
```shell
cd ~ ; \
git clone --recursive https://github.com/Superhouse/esp-open-rtos.git
```
.profile
```shell
echo -e \\n'export PATH="$HOME/esp-open-sdk/xtensa-lx106-elf/bin/:$PATH"' >>~/.profile
echo -e \\n'export SDK_PATH="$HOME/esp-open-rtos$SDK_PATH"' >>~/.profile
source ~/.profile
```
or&emsp;&emsp;/etc/profile
```shell
su -c " \
echo -e \\\n'export PATH=\"\$HOME/esp-open-sdk/xtensa-lx106-elf/bin/:\$PATH\"' >>~/../../etc/profile;\
echo -e \\\n'export SDK_PATH=\"\$HOME/esp-open-rtos\$SDK_PATH\"' >>~/../../etc/profile;\
"
source ~/../../etc/profile
```

```shell
git clone --recurse-submodules https://github.com/maximkulkin/esp-homekit-demo.git
```
```shell
echo '#define WIFI_SSID "mywifi"' >~/esp-homekit-demo/wifi.h
echo '#define WIFI_PASSWORD "mypassword"' >>~/esp-homekit-demo/wifi.h
```
or
```shell
echo -e '#define WIFI_SSID "mywifi"\n#define WIFI_PASSWORD "mypassword"' >~/esp-homekit-demo/wifi.h
```
---
.profile
```shell
echo -e \\n'export PATH="$HOME/esp-open-sdk/xtensa-lx106-elf/bin/:$PATH"' >>~/.profile
echo -e \\n'export SDK_PATH="$HOME/esp-open-rtos$SDK_PATH"' >>~/.profile
source ~/.profile
```
or&emsp;&emsp;/etc/profile
```shell
su -c " \
echo -e \\\n'export PATH=\"\$HOME/esp-open-sdk/xtensa-lx106-elf/bin/:\$PATH\"' >>~/../../etc/profile;\
echo -e \\\n'export SDK_PATH=\"\$HOME/esp-open-rtos\$SDK_PATH\"' >>~/../../etc/profile;\
"
source ~/../../etc/profile
```
---
```shell
make -C ~/esp-homekit-demo/examples/sonoff_basic all
```
```shell
make -C ~/esp-homekit-demo/examples/sonoff_basic clean
```