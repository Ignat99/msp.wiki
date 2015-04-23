* [Как из Raspberry Pi сделать живую камеру](http://linux.cpms.ru/?p=7732)
* [Raspberry Pi и mjpg-streamer или видеотрансляция с "малины"](http://raspberrypi.ru/blog/readblog/551.html)
* [Как сделать WI-FI камеру видеонаблюдения за 1200 рублей](http://mainloop.ru/linux-os/make-lowcost-wifi-webcam.html)
* [RPi USB Webcams](http://elinux.org/RPi_USB_Webcams)
* [ebay](http://www.ebay.com/itm/Raspberry-Pi-Camera-Board-w-M12x0-5-mount-Lens-/271643090285?pt=LH_DefaultDomain_0&hash=item3f3f309d6d)
* [Rpi Camera Module](http://elinux.org/Rpi_Camera_Module)
* [3](http://habrahabr.ru/post/196598/)
* [4](http://habrahabr.ru/post/181930/)
* [5](http://habrahabr.ru/post/208058/)
* [mjpg-streamer web page authentication](http://www.friendlyarm.net/forum/topic/930)
* [DynDNS - Raspberry Pi Webcam Over the Internet Using MJPG-Streamer](http://jacobsalmela.com/raspberry-pi-webcam-using-mjpg-streamer-over-internet/)
* [Motion на Rpi](http://habrahabr.ru/post/168589/)
* [Raspberry Pi as low-cost HD surveillance camera](http://www.codeproject.com/Articles/665518/Raspberry-Pi-as-low-cost-HD-surveillance-camera?msg=4682953#xx4682953xx)
* [16](http://raspberrypi.ru/blog/readblog/400.html)
* [17 - Робот для видеонаблюдения на Raspberry Pi](http://xakep.ru/video-robots-rapberry-pi/)
* [8](http://habrahabr.ru/post/202334/)
* [9](http://habrahabr.ru/post/180227/)

1. For some strange reason webcam on PI did not want to shoot images 640x480, only 320x200, can supply enough? 
2. Without LED flasher was not clear whether it works! I highly recommend doing the operation indicator plant eventually got out of the frame, it is necessary to examine the question in advance and make the appropriate equipment 
3. Sun - well, very bright, the camera go crazy;)

* [10](http://habrahabr.ru/post/153611/)
* [11](http://habrahabr.ru/company/itseez/blog/207314/)
* [12](http://habrahabr.ru/post/200934/)
* [13](http://habrahabr.ru/company/camira/blog/226351/)
* [Rotate the camera](http://habrahabr.ru/post/185604/)
* [Game Streaming](http://limelight-stream.com/)
* [Инфракрасная камера для Arduino / Raspberry PI за $350 ](http://geektimes.ru/post/243343/)
* [Raspberry Pi 5MP 1080P Camera NoIR (No IR Filter) Night Vision Module](http://www.amazon.com/gp/product/B00G76YEU8/ref=as_li_tl?ie=UTF8&camp=1789)

4. On the good would have to take the normal camera.
5. Right permanent lighting. 
6. Deliver the correct germ. 
7. Properly mount (add music).

## RTSP 

RPi camera

[pi_streamer](https://github.com/codemonkeyricky/pi_streamer)

or

`raspivid -o - -t 0 -n | cvlc -vvv stream:///dev/stdin --sout '#rtp{sdp=rtsp://:8554/}' :demux=h264`

USB UVC camera

* [uvch264_src compile](https://github.com/matthiasbock/gstreamer-phone/issues/4)
* [Compiling gstreamer-plugins-bad/uvch264_src for the Raspberry Pi](https://github.com/matthiasbock/gstreamer-phone/issues/2)

`cvlc v4l2:///dev/video1:chroma=h264:width=800 --sout '#rtp{sdp=rtsp://:8080/stream.sdp}' -vv`

# See also

* [[IR]]
* [[Music]]