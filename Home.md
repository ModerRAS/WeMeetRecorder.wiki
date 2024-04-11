Welcome to the WeMeetRecorder wiki!

```shell
ffmpeg -f gdigrab -show_region 1 -framerate 29.97 -i title=腾讯会议  -f dshow -i audio=virtual-audio-capturer out.mp4
```


依赖项目：

https://github.com/rdp/screen-capture-recorder-to-video-windows-free