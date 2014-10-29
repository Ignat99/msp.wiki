* [Installation a bluez under the Raspbian Wheezy](http://hobbyquaker.blogspot.de/2014/02/installation-von-bluez-und-noble-auf.html)

      sudo apt-get install libusb-dev libdbus-1-dev libglib2.0-dev libudev-dev libical-dev libreadline-dev libbluetooth-dev

      wget www.kernel.org/pub/linux/bluetooth/bluez-5.13.tar.gz

      tar -xzvf bluez-5.13.tar.gz

      cd bluez-5.13

      sudo ./configure --disable-systemd

      sudo make

      sudo make install

      cd

      sudo npm install noble
