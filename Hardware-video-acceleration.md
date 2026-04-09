# Hardware video acceleration
CIX is providing V4L2 stateful API to userspace from [kernel VPU driver](https://github.com/cixtech/cix_opensource__vpu_driver/tree/cix_mainline_dev), which has support in some applications.
## FFmpeg
FFMpeg has supported V4L2 stateful decoder/encoder via decoder/encoder name v4l2m2m. You can check available decoder/encoder via command `ffmpeg -codecs|grep v4l2m2m`.
## Gstreamer
Gstreamer has supported V4L2 stateful decoder/encoder. You can check avialable decoder/encoder via command `gst-inspect-1.0 |grep V4L2`.
## chromium
Chromium has support for V4L2 stateful decoder, but it is not enabled by default. You have to add extra flag `--enable-features=AcceleratedVideoDecoder` to enable it. For chromium packaged by debian, you can add the following line in `/etc/chromium.d/default-flags` to add this flag:
```
export CHROMIUM_FLAGS="$CHROMIUM_FLAGS --enable-features=AcceleratedVideoDecoder"
```
Note: Accelerated video decoding only works with ozone platform wayland now, and wayland should be the default ozone platform if you are running chromium in a wayland session.
## clapper
clapper is a gstreamer based player with out-of-box V4L2 stateful/stateless decoder support.
## mpv
mpv is FFmpeg based, and it can use hardware decoder with arg `--hwdec=v4l2m2m-copy`, and you can have better performance if you are playing 8K videos with arg `--profile=fast`.