GPIO (General Purpose Input Output)

The python software cycles through digital GPIO pins made ​​with a maximum frequency of ~ 27 kHz. In each of the stable states ("1" and "0") is output may for about 18-20 microseconds. Get a shorter duration pulses using used paper software is impossible.

GPIO pin switching time from one state to another (in other words the length of the transition process) - it is about 50 ns. I must say, quite good results, however, and compete in speed with the FPGA GPIO Raspberry Pi can not.

GPIO pins, which operate in the mode of serial interfaces, **can achieve high speeds**, since the serial interface at high speed processor hardware generates clock frequencies and signals according to the rules of a serial interface. For example, using O GPCLK0 possible to obtain a pulse frequency of 100 MHz and above.

The C software cycles through digital GPIO pins have minimum pulse duration - 100 ns, the switching frequency - 5 MHz! Compared with Python'om C yielded approximately 185-fold the speed boost.

* [A python module RPi.GPIO](https://pypi.python.org/pypi/RPi.GPIO)
* [RPi.GPIO Quick Reference updated for Raspberry Pi B+](http://raspi.tv/2014/rpi-gpio-quick-reference-updated-for-raspberry-pi-b)
* [Raspberry Pi B+ testing all the GPIO ports](http://raspi.tv/2014/raspberry-pi-b-testing-all-the-gpio-ports)
* [Using the Raspberry Pi GPIO with Python](http://maxembedded.com/2014/07/25/using-raspberry-pi-gpio-using-python/)
* [First 1-button program](http://sourceforge.net/p/raspberry-gpio-python/tickets/77/)
* [GPIO pinout](http://pi.gadgetoid.com/pinout)

## http://habrahabr.ru

* [Python code](http://habrahabr.ru/post/234939/)
* [2](http://habrahabr.ru/company/medgadgets/blog/229749/)
* [3](http://elinux.org/Rpi_Low-level_peripherals#General_Purpose_Input.2FOutput_.28GPIO.29)
* [4](http://habrahabr.ru/post/162651/)
* [DS1621 - JavaME](http://habrahabr.ru/post/210592/)
GPIO - Surprise us suffer if we change the type of numbers from long to int. Will run faster by almost 2 times.
* [6](http://habrahabr.ru/post/209470/)
* [Expander on i2c bus](http://habrahabr.ru/post/206782/)
* [Linux Framebuffer drivers for small TFT LCD display modules](https://github.com/notro/fbtft)
* [AdvaBoard RPi1](http://www.advamation.com/products/embeddedpc/advaboard.html)
* [10](http://habrahabr.ru/post/231869/)
* [GPIO Linux Driver](http://habrahabr.ru/post/206148/)
* [Сlock](http://habrahabr.ru/post/207138/)
* [VFD Display Futaba GP1183A01B](http://habrahabr.ru/post/219251/)

## http://raspberrypi.ru

* [GPIO on Python](http://raspberrypi.ru/blog/readblog/326.html)
* [GPIO для чайников (часть 1)](http://raspberrypi.ru/blog/readblog/43.html)
* [GPIO для чайников (Часть 2)](http://raspberrypi.ru/blog/readblog/45.html)
* [GPIO для чайников (Часть 3)](http://raspberrypi.ru/blog/readblog/47.html)
* [GPIO для чайников (Часть 4)](http://raspberrypi.ru/blog/readblog/50.html)
* [GPIO для чайников (дополнение)](http://raspberrypi.ru/blog/readblog/131.html)
* [GPIO для чайников (часть 5) ](http://raspberrypi.ru/blog/readblog/133.html)
* [GPIO для чайников (часть 5-продолжение)](http://raspberrypi.ru/blog/readblog/135.html)
* [GPIO WiFi internet radio (часть 5-корпус)](http://raspberrypi.ru/blog/readblog/289.html)
* [Simulation of traffic lights by GPIO](http://raspberrypi.ru/blog/readblog/328.html)

## http://hexvolt.blogspot.com
* [Raspberry Pi. Работаем с GPIO на Python - Часть 1](http://hexvolt.blogspot.com.es/2013/02/raspberry-pi-gpio.html)
* [Raspberry Pi. Работаем с GPIO на С - Часть 2](http://hexvolt.blogspot.com.es/2013/03/raspberry-pi-gpio-2.html)

# See also
* [[SPI]]
* [[I2c]]
* [[Operating Systems]]
* [[ADC]]