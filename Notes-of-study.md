<ol>
<p><h3>Note:</h3>
<li>modify printfs via macro to include file</li>
    
```c++
#define LOG_PRINT(fmt,args...)  printf(("%s,%s,LINE%d: " fmt "\n"),__FILE__,__func__,__LINE__, ##args)
#define LOG_INFO(fmt,...)       printf_P(PSTR("%s,%s,LINE%d: " fmt "\n"),__FILE__,__func__,__LINE__, ##__VA_ARGS__)
```
It's from:
<br>
<a href="https://stackoverflow.com/questions/15549893/modify-printfs-via-macro-to-include-file-and-line-number-information">https://stackoverflow.com/questions/15549893/modify-printfs-via-macro-to-include-file-and-line-number-information</a>
    
```c++
#define MYPRINT(str,args...) printf("%s:%d %s() "str"\n",__FILE__,__LINE__,__func__, ##args)
```
</p>

<p>
<li>erase_before_upload.py</li>
<a href="https://community.platformio.org/t/erase-flash-before-upload-in-debug-mode/23703/5">https://community.platformio.org/t/erase-flash-before-upload-in-debug-mode/23703/5</a>
    
```py
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
extra_scripts = erase_before_upload.py
```
With<a href=""> erase_before_upload.py </a>in the root project folder
    
```py
Import("env")
old_uploaderflags = env["UPLOADERFLAGS"]
#print("Old uploaderflags: " + str(old_uploaderflags))    
index_write_flash = old_uploaderflags.index("write_flash")
if index_write_flash != -1: 
    new_uploaderflags = old_uploaderflags[::]
    new_uploaderflags.insert(index_write_flash + 1, "--erase-all")
    #print("Replaced with: " + str(new_uploaderflags))
    env.Replace(UPLOADERFLAGS=new_uploaderflags)
```
</p>

<p>
<li>Platformio auto upload:</li>
.platformio\platforms\espressif8266\builder\main.py
<br>Add line:319
    
```py
UPLOADERFLAGS=[
            "--chip", "esp8266",
            "--port", '"$UPLOAD_PORT"',
            "--baud", "$UPLOAD_SPEED",
            "write_flash"            
        ],
```
To:
    
```patch
UPLOADERFLAGS=[
+++         "--before", "default_reset",
+++         "--after", "hard_reset",
            "--chip", "esp8266",
            "--port", '"$UPLOAD_PORT"',
            "--baud", "$UPLOAD_SPEED",
            "write_flash"            
        ],
```
 </p>
</ol>


<ol>
<p>   
<h3>Issues:</h3>
<li>'No Response' after reboot/ssid_off WiFi router</li>
https://github.com/Mixiaoxiao/Arduino-HomeKit-ESP8266/issues/139
<br>https://github.com/Mixiaoxiao/Arduino-HomeKit-ESP8266/issues/139#issuecomment-940078639
<br>https://github.com/Mixiaoxiao/Arduino-HomeKit-ESP8266/issues/139#issuecomment-1040287908
<br><br>
<li>How to use the EEPROM flash:</li>
https://github.com/Mixiaoxiao/Arduino-HomeKit-ESP8266/issues/79#issuecomment-721092920
<br><br>
<li>When building RavenSystem/esp-homekit-devices:</li>
esptool elf2image: error: argument --flash_size/-fs: invalid choice: '2' (choose from '4m', '2m', '8m', '16m', '32m', '16m-c1', '32m-c1', '32m-c2')
<br><br>
  Change　　esp-homekit-devices/devices/HAA/Makefile　　line:24
<br>
    
```
    FLASH_SIZE = 1
to:
    # FLASH_SIZE = 1   or  FLASH_SIZE = 2
```
<br>Change  esp-homekit-devices/sdk/esp-open-rtos-rsf/parameters.mk  line:33

```patch
-    ESPTOOL_ARGS=-fs $(FLASH_SIZE)MB -fm $(FLASH_MODE) -ff $(FLASH_SPEED)m
+    ESPTOOL_ARGS=-fs $(FLASH_SIZE)m -fm $(FLASH_MODE) -ff $(FLASH_SPEED)m
    
```
</p>
</ol>

<p> 
<h3>Discussionss:</h3>
<a href="https://github.com/RavenSystem/esp-homekit-devices/discussions/1834">Moes Electric Floor Heater BHT-002-GB (#1834)</a>

```json
{"c":{"r":[{"n":0,"s":9600}],"ul":[8,50],"ntp":"pool.ntp.org","tz":"UTC+2"},"a":[{"t":21,"w":1,"m":5,"x":35,"st":0.5,"s":5,"0":{"u":[{"v":"55aa0006000501010001000d"}]},"5":{"m":[[0,0.02]]},"14":{"u":[{"v":"55aa0006000501010001010e"}]},"y2":[{"v":5,"0":{"u":[{"v":"55aa00060008020200040000000a1f"}]}},{"v":5.5,"0":{"u":[{"v":"55aa00060008020200040000000b20"}]}},{"v":6,"0":{"u":[{"v":"55aa00060008020200040000000c21"}]}},{"v":6.5,"0":{"u":[{"v":"55aa00060008020200040000000d22"}]}},{"v":7,"0":{"u":[{"v":"55aa00060008020200040000000e23"}]}},{"v":7.5,"0":{"u":[{"v":"55aa00060008020200040000000f24"}]}},{"v":8,"0":{"u":[{"v":"55aa00060008020200040000001025"}]}},{"v":8.5,"0":{"u":[{"v":"55aa00060008020200040000001126"}]}},{"v":9,"0":{"u":[{"v":"55aa00060008020200040000001227"}]}},{"v":9.5,"0":{"u":[{"v":"55aa00060008020200040000001328"}]}},{"v":10,"0":{"u":[{"v":"55aa00060008020200040000001429"}]}},{"v":10.5,"0":{"u":[{"v":"55aa0006000802020004000000152a"}]}},{"v":11,"0":{"u":[{"v":"55aa0006000802020004000000162b"}]}},{"v":11.5,"0":{"u":[{"v":"55aa0006000802020004000000172c"}]}},{"v":12,"0":{"u":[{"v":"55aa0006000802020004000000182d"}]}},{"v":12.5,"0":{"u":[{"v":"55aa0006000802020004000000192e"}]}},{"v":13,"0":{"u":[{"v":"55aa00060008020200040000001a2f"}]}},{"v":13.5,"0":{"u":[{"v":"55aa00060008020200040000001b30"}]}},{"v":14,"0":{"u":[{"v":"55aa00060008020200040000001c31"}]}},{"v":14.5,"0":{"u":[{"v":"55aa00060008020200040000001d32"}]}},{"v":15,"0":{"u":[{"v":"55aa00060008020200040000001e33"}]}},{"v":15.5,"0":{"u":[{"v":"55aa00060008020200040000001f34"}]}},{"v":16,"0":{"u":[{"v":"55aa00060008020200040000002035"}]}},{"v":16.5,"0":{"u":[{"v":"55aa00060008020200040000002136"}]}},{"v":17,"0":{"u":[{"v":"55aa00060008020200040000002237"}]}},{"v":17.5,"0":{"u":[{"v":"55aa00060008020200040000002338"}]}},{"v":18,"0":{"u":[{"v":"55aa00060008020200040000002439"}]}},{"v":18.5,"0":{"u":[{"v":"55aa0006000802020004000000253a"}]}},{"v":19,"0":{"u":[{"v":"55aa0006000802020004000000263b"}]}},{"v":19.5,"0":{"u":[{"v":"55aa0006000802020004000000273c"}]}},{"v":20,"0":{"u":[{"v":"55aa0006000802020004000000283d"}]}},{"v":20.5,"0":{"u":[{"v":"55aa0006000802020004000000293e"}]}},{"v":21,"0":{"u":[{"v":"55aa00060008020200040000002a3f"}]}},{"v":21.5,"0":{"u":[{"v":"55aa00060008020200040000002b40"}]}},{"v":22,"0":{"u":[{"v":"55aa00060008020200040000002c41"}]}},{"v":22.5,"0":{"u":[{"v":"55aa00060008020200040000002d42"}]}},{"v":23,"0":{"u":[{"v":"55aa00060008020200040000002e43"}]}},{"v":23.5,"0":{"u":[{"v":"55aa00060008020200040000002f44"}]}},{"v":24,"0":{"u":[{"v":"55aa00060008020200040000003045"}]}},{"v":24.5,"0":{"u":[{"v":"55aa00060008020200040000003146"}]}},{"v":25,"0":{"u":[{"v":"55aa00060008020200040000003247"}]}},{"v":25.5,"0":{"u":[{"v":"55aa00060008020200040000003348"}]}},{"v":26,"0":{"u":[{"v":"55aa00060008020200040000003449"}]}},{"v":26.5,"0":{"u":[{"v":"55aa0006000802020004000000354a"}]}},{"v":27,"0":{"u":[{"v":"55aa0006000802020004000000364b"}]}},{"v":27.5,"0":{"u":[{"v":"55aa0006000802020004000000374c"}]}},{"v":28,"0":{"u":[{"v":"55aa0006000802020004000000384d"}]}},{"v":28.5,"0":{"u":[{"v":"55aa0006000802020004000000394e"}]}},{"v":29,"0":{"u":[{"v":"55aa00060008020200040000003a4f"}]}},{"v":29.5,"0":{"u":[{"v":"55aa00060008020200040000003b50"}]}},{"v":30,"0":{"u":[{"v":"55aa00060008020200040000003c51"}]}},{"v":30.5,"0":{"u":[{"v":"55aa00060008020200040000003d52"}]}},{"v":31,"0":{"u":[{"v":"55aa00060008020200040000003e53"}]}},{"v":31.5,"0":{"u":[{"v":"55aa00060008020200040000003f54"}]}},{"v":32,"0":{"u":[{"v":"55aa00060008020200040000004055"}]}},{"v":32.5,"0":{"u":[{"v":"55aa00060008020200040000004156"}]}},{"v":33,"0":{"u":[{"v":"55aa00060008020200040000004257"}]}},{"v":33.5,"0":{"u":[{"v":"55aa00060008020200040000004358"}]}},{"v":34,"0":{"u":[{"v":"55aa00060008020200040000004459"}]}},{"v":34.5,"0":{"u":[{"v":"55aa0006000802020004000000455a"}]}},{"v":35,"0":{"u":[{"v":"55aa0006000802020004000000465b"}]}}],"es":[{"t":22},{"t":80,"n":24,"dt":[1,0],"pt":[["55AA0107000803020004000000"]],"ff":0.5,"tg":[1,0]},{"t":80,"n":24,"dt":[1,0],"pt":[["55aa01070005010100010"]],"tg":[1,2]},{"t":80,"n":24,"dt":[1,0],"pt":[["55aa0107000802020004000000"]],"ff":0.5,"tg":[1,5]},{"t":80,"n":24,"dt":[1,0],"pt":[["55AA0107000866020004000000"]],"ff":0.5,"tg":[2,0]}]}]}
```
</p> 

<p>
<h3>QR Code</h3>
<a href="https://project-chip.github.io/connectedhomeip/qrcode.html?data=X-HM://00KVW5QWXAAAA">X-HM://00KVW5QWXAAAA</a>
</p>

```shell
cd /esp-homekit-demo;\
git submodule update --init --recursive;\
cd /
```
```shell
# mv /esp-homekit-demo/wifi.h.sample /esp-homekit-demo/wifi.h
# cp /esp-homekit-demo/wifi.h.sample /esp-homekit-demo/wifi.h
```
```shell
docker system prune -a
```
```shell
docker build . -f esp-sdk-dockerfile -t esp-sdk:0.1  --no-cache
```
```shell
docker exec -it esp-open-sdk /bin/bash
```
```shell
cd /esp-homekit-demo/examples/led ; \
make
```
```shell
docker run -it --rm --name esp-open-sdk esp-sdk /bin/bash
```
Set proxy in ~/.profile  or /etc/profile
```shell
# export ESPPORT=/dev/ttyS3

# export http_proxy=http://192.168.10.118:10809
# export https_proxy=http://192.168.10.118:10809
# export ftp_proxy=http://192.168.10.118:10809
# export no_proxy=localhost,127.0.0.1,::1

# git config --global http.proxy socks5://192.168.10.118:10808
# git config --global https.proxy socks5://192.168.10.118:10808
```

Set proxy for apt in /etc/apt/apt.conf
```shell
Acquire::http::proxy "http://192.168.10.119:10809";
Acquire::https::proxy "http://192.168.10.119:10809";
Acquire::ftp::proxy "ftp://192.168.10.119:10809";

Acquire::http::Proxy "socks5h://192.168.10.119:10808";
Acquire::https::Proxy "socks5h://192.168.10.119:10808";
Acquire::socks::Proxy "socks5h://192.168.10.119:10808";
```


