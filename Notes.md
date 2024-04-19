### Note:

1.&emsp;Modify[printfs via macro](https://stackoverflow.com/questions/15549893/modify-printfs-via-macro-to-include-file-and-line-number-information) to include file
    
```c++
#define LOG_PRINT(fmt,args...)  printf(("%s,%s,LINE%d: " fmt "\n"),__FILE__,__func__,__LINE__, ##args)
#define LOG_INFO(fmt,...)       printf_P(PSTR("%s,%s,LINE%d: " fmt "\n"),__FILE__,__func__,__LINE__, ##__VA_ARGS__)
#define MYPRINT(str,args...) printf("%s:%d %s() "str"\n",__FILE__,__LINE__,__func__, ##args)
```
***
2.&emsp;erase_before_upload<br> 
  > &emsp;Creat [erase_before_upload.py](https://community.platformio.org/t/erase-flash-before-upload-in-debug-mode/23703/5) in the root project folder    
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
 > &emsp;Edit platformio.ini 
```ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
extra_scripts = erase_before_upload.py
```
***
3.&emsp;Platformio auto upload<br>
>&emsp;Edit .platformio\platforms\espressif8266\builder\main.py line:319    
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
***
### Issues:
* 'No Response' after reboot/ssid_off WiFi router
<br>https://github.com/Mixiaoxiao/Arduino-HomeKit-ESP8266/issues/139
<br>https://github.com/Mixiaoxiao/Arduino-HomeKit-ESP8266/issues/139#issuecomment-940078639
<br>https://github.com/Mixiaoxiao/Arduino-HomeKit-ESP8266/issues/139#issuecomment-1040287908
<br><br>
* How to use the EEPROM flash:
<br>https://github.com/Mixiaoxiao/Arduino-HomeKit-ESP8266/issues/79#issuecomment-721092920
<br><br>
* When building RavenSystem/esp-homekit-devices:
esptool elf2image: error: argument --flash_size/-fs: invalid choice: '2' (choose from '4m', '2m', '8m', '16m', '32m', '16m-c1', '32m-c1', '32m-c2')

>> Edit　　esp-homekit-devices/devices/HAA/Makefile　　line:24
    
```patch
-    FLASH_SIZE = 1
+    # FLASH_SIZE = 1
```
&emsp;&emsp;or
```patch
-    FLASH_SIZE = 1
+    FLASH_SIZE = 2
```

>> Edit esp-homekit-devices/sdk/esp-open-rtos-rsf/parameters.mk line:33
```patch
-    ESPTOOL_ARGS=-fs $(FLASH_SIZE)MB -fm $(FLASH_MODE) -ff $(FLASH_SPEED)m
+    ESPTOOL_ARGS=-fs $(FLASH_SIZE)m -fm $(FLASH_MODE) -ff $(FLASH_SPEED)m    
```
* ./build/sdklib/libwpa.a(wpa_main.o): In function `sdk_eagle_auth_done':
(.irom0.text+0x295): dangerous relocation: call0: call target out of range: sdk_eagle_auth_done

>> [sudo vim esp-open-rtos/ld/program.ld](https://github.com/SuperHouse/esp-open-rtos/issues/674#issuecomment-439717688) line 214 :
```patch 
+    *sdklib*:*(.irom.* .irom.*.* .irom0.*)
```

### Discussionss:
[Moes Electric Floor Heater BHT-002-GB (#1834)](https://github.com/RavenSystem/esp-homekit-devices/discussions/1834)
```json
{"c":{"r":[{"n":0,"s":9600}],"ul":[8,50],"ntp":"pool.ntp.org","tz":"UTC+2"},"a":[{"t":21,"w":1,"m":5,"x":35,"st":0.5,"s":5,"0":{"u":[{"v":"55aa0006000501010001000d"}]},"5":{"m":[[0,0.02]]},"14":{"u":[{"v":"55aa0006000501010001010e"}]},"y2":[{"v":5,"0":{"u":[{"v":"55aa00060008020200040000000a1f"}]}},{"v":5.5,"0":{"u":[{"v":"55aa00060008020200040000000b20"}]}},{"v":6,"0":{"u":[{"v":"55aa00060008020200040000000c21"}]}},{"v":6.5,"0":{"u":[{"v":"55aa00060008020200040000000d22"}]}},{"v":7,"0":{"u":[{"v":"55aa00060008020200040000000e23"}]}},{"v":7.5,"0":{"u":[{"v":"55aa00060008020200040000000f24"}]}},{"v":8,"0":{"u":[{"v":"55aa00060008020200040000001025"}]}},{"v":8.5,"0":{"u":[{"v":"55aa00060008020200040000001126"}]}},{"v":9,"0":{"u":[{"v":"55aa00060008020200040000001227"}]}},{"v":9.5,"0":{"u":[{"v":"55aa00060008020200040000001328"}]}},{"v":10,"0":{"u":[{"v":"55aa00060008020200040000001429"}]}},{"v":10.5,"0":{"u":[{"v":"55aa0006000802020004000000152a"}]}},{"v":11,"0":{"u":[{"v":"55aa0006000802020004000000162b"}]}},{"v":11.5,"0":{"u":[{"v":"55aa0006000802020004000000172c"}]}},{"v":12,"0":{"u":[{"v":"55aa0006000802020004000000182d"}]}},{"v":12.5,"0":{"u":[{"v":"55aa0006000802020004000000192e"}]}},{"v":13,"0":{"u":[{"v":"55aa00060008020200040000001a2f"}]}},{"v":13.5,"0":{"u":[{"v":"55aa00060008020200040000001b30"}]}},{"v":14,"0":{"u":[{"v":"55aa00060008020200040000001c31"}]}},{"v":14.5,"0":{"u":[{"v":"55aa00060008020200040000001d32"}]}},{"v":15,"0":{"u":[{"v":"55aa00060008020200040000001e33"}]}},{"v":15.5,"0":{"u":[{"v":"55aa00060008020200040000001f34"}]}},{"v":16,"0":{"u":[{"v":"55aa00060008020200040000002035"}]}},{"v":16.5,"0":{"u":[{"v":"55aa00060008020200040000002136"}]}},{"v":17,"0":{"u":[{"v":"55aa00060008020200040000002237"}]}},{"v":17.5,"0":{"u":[{"v":"55aa00060008020200040000002338"}]}},{"v":18,"0":{"u":[{"v":"55aa00060008020200040000002439"}]}},{"v":18.5,"0":{"u":[{"v":"55aa0006000802020004000000253a"}]}},{"v":19,"0":{"u":[{"v":"55aa0006000802020004000000263b"}]}},{"v":19.5,"0":{"u":[{"v":"55aa0006000802020004000000273c"}]}},{"v":20,"0":{"u":[{"v":"55aa0006000802020004000000283d"}]}},{"v":20.5,"0":{"u":[{"v":"55aa0006000802020004000000293e"}]}},{"v":21,"0":{"u":[{"v":"55aa00060008020200040000002a3f"}]}},{"v":21.5,"0":{"u":[{"v":"55aa00060008020200040000002b40"}]}},{"v":22,"0":{"u":[{"v":"55aa00060008020200040000002c41"}]}},{"v":22.5,"0":{"u":[{"v":"55aa00060008020200040000002d42"}]}},{"v":23,"0":{"u":[{"v":"55aa00060008020200040000002e43"}]}},{"v":23.5,"0":{"u":[{"v":"55aa00060008020200040000002f44"}]}},{"v":24,"0":{"u":[{"v":"55aa00060008020200040000003045"}]}},{"v":24.5,"0":{"u":[{"v":"55aa00060008020200040000003146"}]}},{"v":25,"0":{"u":[{"v":"55aa00060008020200040000003247"}]}},{"v":25.5,"0":{"u":[{"v":"55aa00060008020200040000003348"}]}},{"v":26,"0":{"u":[{"v":"55aa00060008020200040000003449"}]}},{"v":26.5,"0":{"u":[{"v":"55aa0006000802020004000000354a"}]}},{"v":27,"0":{"u":[{"v":"55aa0006000802020004000000364b"}]}},{"v":27.5,"0":{"u":[{"v":"55aa0006000802020004000000374c"}]}},{"v":28,"0":{"u":[{"v":"55aa0006000802020004000000384d"}]}},{"v":28.5,"0":{"u":[{"v":"55aa0006000802020004000000394e"}]}},{"v":29,"0":{"u":[{"v":"55aa00060008020200040000003a4f"}]}},{"v":29.5,"0":{"u":[{"v":"55aa00060008020200040000003b50"}]}},{"v":30,"0":{"u":[{"v":"55aa00060008020200040000003c51"}]}},{"v":30.5,"0":{"u":[{"v":"55aa00060008020200040000003d52"}]}},{"v":31,"0":{"u":[{"v":"55aa00060008020200040000003e53"}]}},{"v":31.5,"0":{"u":[{"v":"55aa00060008020200040000003f54"}]}},{"v":32,"0":{"u":[{"v":"55aa00060008020200040000004055"}]}},{"v":32.5,"0":{"u":[{"v":"55aa00060008020200040000004156"}]}},{"v":33,"0":{"u":[{"v":"55aa00060008020200040000004257"}]}},{"v":33.5,"0":{"u":[{"v":"55aa00060008020200040000004358"}]}},{"v":34,"0":{"u":[{"v":"55aa00060008020200040000004459"}]}},{"v":34.5,"0":{"u":[{"v":"55aa0006000802020004000000455a"}]}},{"v":35,"0":{"u":[{"v":"55aa0006000802020004000000465b"}]}}],"es":[{"t":22},{"t":80,"n":24,"dt":[1,0],"pt":[["55AA0107000803020004000000"]],"ff":0.5,"tg":[1,0]},{"t":80,"n":24,"dt":[1,0],"pt":[["55aa01070005010100010"]],"tg":[1,2]},{"t":80,"n":24,"dt":[1,0],"pt":[["55aa0107000802020004000000"]],"ff":0.5,"tg":[1,5]},{"t":80,"n":24,"dt":[1,0],"pt":[["55AA0107000866020004000000"]],"ff":0.5,"tg":[2,0]}]}]}
```
***
### QR Code
[X-HM://00KVW5QWXAAAA](https://project-chip.github.io/connectedhomeip/qrcode.html?data=X-HM://00KVW5QWXAAAA)

***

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
### Set proxy 
> in ~/.profile  or /etc/profile
```shell
# export ESPPORT=/dev/ttyS3

# export http_proxy=http://192.168.10.118:10809
# export https_proxy=http://192.168.10.118:10809
# export ftp_proxy=http://192.168.10.118:10809
# export no_proxy=localhost,127.0.0.1,::1

# git config --global http.proxy socks5://192.168.10.118:10808
# git config --global https.proxy socks5://192.168.10.118:10808
```

> for apt in /etc/apt/apt.conf
```shell
Acquire::http::proxy "http://192.168.10.119:10809";
Acquire::https::proxy "http://192.168.10.119:10809";
Acquire::ftp::proxy "ftp://192.168.10.119:10809";

Acquire::http::Proxy "socks5h://192.168.10.119:10808";
Acquire::https::Proxy "socks5h://192.168.10.119:10808";
Acquire::socks::Proxy "socks5h://192.168.10.119:10808";
```
```
const char HTTP_ROOT_MAIN[]=R"(
	<img alt="Homekit" style="height:3.5rem;border-radius:.6rem;float:left" src="data:image/png;base64,
	iVBORw0KGgoAAAANSUhEUgAAAJgAAACUCAYAAABvAOBaAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAAEnQA
	ABJ0Ad5mH3gAAACOZVhJZk1NACoAAAAIAAIBEgADAAAAAQABAACHaQAEAAAAAQAAACYAAAAAAAWQAwACAAAAFAAAAGiShgAHAAAA
	EgAAAHygAQADAAAAAQABAACgAgAEAAAAAQAAAu6gAwAEAAAAAQAABTYAAAAAMjAyNDowNDoxNiAyMjoyNDo0MABBU0NJSQAAAFNj
	cmVlbnNob3Rg3cuqAAAB72lUWHRYTUw6Y29tLmFkb2JlLnhtcAAAAAAAPHg6eG1wbWV0YSB4bWxuczp4PSJhZG9iZTpuczptZXRh
	LyIgeDp4bXB0az0iWE1QIENvcmUgNi4wLjAiPgogICA8cmRmOlJERiB4bWxuczpyZGY9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkv
	MDIvMjItcmRmLXN5bnRheC1ucyMiPgogICAgICA8cmRmOkRlc2NyaXB0aW9uIHJkZjphYm91dD0iIgogICAgICAgICAgICB4bWxu
	czpleGlmPSJodHRwOi8vbnMuYWRvYmUuY29tL2V4aWYvMS4wLyIKICAgICAgICAgICAgeG1sbnM6cGhvdG9zaG9wPSJodHRwOi8v
	bnMuYWRvYmUuY29tL3Bob3Rvc2hvcC8xLjAvIj4KICAgICAgICAgPGV4aWY6VXNlckNvbW1lbnQ+U2NyZWVuc2hvdDwvZXhpZjpV
	c2VyQ29tbWVudD4KICAgICAgICAgPHBob3Rvc2hvcDpEYXRlQ3JlYXRlZD4yMDI0LTA0LTE2VDIyOjI0OjQwPC9waG90b3Nob3A6
	RGF0ZUNyZWF0ZWQ+CiAgICAgIDwvcmRmOkRlc2NyaXB0aW9uPgogICA8L3JkZjpSREY+CjwveDp4bXBtZXRhPgqFzikwAAASOUlE
	QVR4Xu2deZAc1X3Hf6+759j71t67Wu0aCSQLAUEEEEIHIiSOXT4qFVcSiHFwETspO3aScvxX/kji2JVU4jiVpOJypWI7SZXLGHM4
	NiCEweA4CCGESQQYoXO1Wkms9tDu7M7R/fJ7vT8CAs3Oe2+6d6Z73qdKO/1+mj2m3/f9fr93NuMIGAwhYdGrwRAKRmCGUDECM4SK
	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"><br/>Homekit  {v}<br/><br/><br/>
)";
```