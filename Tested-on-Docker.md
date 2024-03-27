## esp-sdk-dockerfile and build<br>
```dockerfile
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

# RUN git clone --recurse-submodules https://github.com/Superhouse/esp-open-rtos.git /opt/esp-open-rtos
# ENV SDK_PATH /opt/esp-open-rtos$SDK_PATH
```
```shell
docker build . -f esp-sdk-dockerfile -t esp-sdk
```
---
## Run container
```shell
docker run -it --rm --name esp-open-sdk esp-sdk /bin/bash
```
```shell
git clone --recurse-submodules https://github.com/Superhouse/esp-open-rtos.git /opt/esp-open-rtos
# cd /opt/esp-open-rtos && git submodule update --init --recursive ; cd /
```
---
### esp-homekit-demo
```shell
git clone --recurse-submodules https://github.com/maximkulkin/esp-homekit-demo.git ; \
export SDK_PATH="/opt/esp-open-rtos"
```
```shell
echo '#define WIFI_SSID "mywifi"' >/esp-homekit-demo/wifi.h
echo '#define WIFI_PASSWORD "mypassword"' >>/esp-homekit-demo/wifi.h
```
```shell
make -C /esp-homekit-demo/examples/sonoff_basic all
# or
:<<!
cd /esp-homekit-demo/examples/sonoff_basic ; \
make
!
```
---
### HAA of RavenSystem/esp-homekit-devices
```shell
git clone -b HAA_11.9.1 https://github.com/RavenSystem/esp-homekit-devices.git
```
```shell
sed -i '/FLASH_SIZE = 1/c\FLASH_SIZE = 2' /esp-homekit-devices/devices/HAA/Makefile
sed -i '/ESPTOOL_ARGS=-fs $(FLASH_SIZE)MB -fm $(FLASH_MODE) -ff $(FLASH_SPEED)m/c\ESPTOOL_ARGS=-fs $(FLASH_SIZE)m -fm $(FLASH_MODE) -ff $(FLASH_SPEED)m' /esp-homekit-devices/sdk/esp-open-rtos-rsf/parameters.mk
```
```shell
make -C /esp-homekit-devices/devices/HAA all
```
<br>1.  https://github.com/LouisLee985/esp-open-sdk/wiki
