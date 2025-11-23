# adb 연결

adb connect ip:port

# shell access

adb shell

# file copy

adb pull abs_path ( copy to local machine) 


# Screen Mirroring to PC 

```bash
# After adb connect with wireless debug mode 
$ brew install scrcpy
$ scrcpy 
```