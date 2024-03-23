# esp-open-sdk
forked from 
<a href="https://github.com/pfalcon/esp-open-sdk">pfalcon/esp-open-sdk</a>
<br>
## Tested on Ubuntu22.04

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

## Tested on Docker
esp-sdk-dockerfile<br>

```
FROM ubuntu:22.04 as builder

RUN groupadd -g 1000 docker && useradd docker -u 1000 -g 1000 -s /bin/bash -d /build
RUN mkdir /build && chown docker:docker /build

ENV DEBIAN_FRONTEND=noninteractive

RUN apt update && apt install -y \
    make unrar-free autoconf automake libtool gcc g++ gperf \
    flex bison texinfo gawk ncurses-dev libexpat-dev \
    python3-dev python3 python3-serial python-is-python3 \
    sed git unzip bash help2man wget bzip2 libtool-bin 

# Checkout main source code
RUN su docker -c " \
    git clone --recursive https://github.com/LouisLee985/esp-open-sdk.git /build/esp-open-sdk ; \
"

# Patch source code to make it work on newer Linux version
RUN su docker -c " \
    cd /build/esp-open-sdk ; \
    cd esptool ; \
    git checkout v1.3 ; \
"

# Build code
RUN su docker -c "cd /build/esp-open-sdk && make STANDALONE=n"

FROM ubuntu:22.04

RUN DEBIAN_FRONTEND=noninteractive apt update && \
    DEBIAN_FRONTEND=noninteractive apt install -y make python3 python3-serial python-is-python3 git

COPY --from=builder /build/esp-open-sdk/xtensa-lx106-elf /opt/xtensa-lx106-elf
ENV PATH /opt/xtensa-lx106-elf/bin:$PATH
```

```
docker build . -f esp-sdk-dockerfile -t esp-sdk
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