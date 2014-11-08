* [Arduino CO2 for health](http://habrahabr.ru/post/242521/)
* [human speech recognition](http://raspberrypi.ru/blog/readblog/155.html)
* [text to human speech](http://raspberrypi.ru/blog/readblog/153.html)

So, in order to make the necessary omxplayer play audio settings raspi-config parameter Memory_split specify a value of 32, and for video playback, respectively 64.

Play Internet radio:

     oxplayer listen2.myradio24.com:9000/8304

Exit from oxplayer:

     q

* [Player mpd](http://mpd.wikia.com/wiki/What_MPD_Is_and_Is_Not)


     export USER='pi' sudo python /home/pi/\<python_radio\> exit 0

     sudo chmod 755 /etc/init.d/autostart.sh

     sudo update-rc.d autostart.sh defaults

     
## See also
* [[I2S]]
* [[Sensors]]
