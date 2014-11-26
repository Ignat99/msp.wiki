* [use www.dyndns.org and more with raspberry pi](http://www.raspberrypi.org/forums/viewtopic.php?t=74385&p=533505)

# ddclient

* [Raspberry Pi as DynDNS Client (with SSL)](https://hexaju.wordpress.com/2013/03/20/raspberry-pi-as-dyndns-client-with-ssl/)

* [Free dynamic DNS for Raspberry Pi](http://blog.mivia.dk/free-dynamic-dns-for-raspberry-pi/)

# inadyn

* [Setup Dynamic DNS, DynDNS for FREE on Raspberry Pi, Ubuntu](http://www.techjawab.com/2013/06/setup-dynamic-dns-dyndns-for-free-on.html)

* [Register for a Free domain](http://freedns.afraid.org/signup/)
* [Logon to FreeDNS](http://freedns.afraid.org/dynamic/)


Activation

## Step1

http://freedns.afraid.org/signup/activate.php?ffWSrv4fONdqAgYdetSNtSLj

## Step2

Right click on "Direct URL" and copy the URL and paste it somewhere.
http://freedns.afraid.org/dynamic/update.php?ZmZXU3J2NGZPTmRxQWdZZGV0U050U0xqOjEzMDM2MTIy


## Step3

sudo apt-get install inadyn

## Step4

Configure inadyn using the below steps:
sudo nano /etc/inadyn.conf

And add the following contains in it replacing the actual values:

--username techhome
--password mypassword
--update_period 3600
--forced_update_period 14400
--alias techhome.homenet.org,alphanumeric key
--background
--dyndns_system default@freedns.afraid.org
--syslog




Step 4
Now, we need to ensure that the DNS updater (Inadyn) runs automatically after every re-boot

export EDITOR=gedit && sudo crontab -e

Add the following line:
@reboot /usr/sbin/inadyn

## Step 5

Reboot system and then run the following command to ensure inadyn is running:

ps -A | grep inadyn

You can trying ssh-ing from another computer over the internet
ssh username@techhome.homenet.org

Or, if any web server is running, then simply browse to  http://techhome.homenet.org

Or, you can just ping it to test ping techhome.homenet.org

To check the logs you can use this:
more /var/log/messages |grep INADYN

## yandex

* [Homemade Dynamic DNS](http://habrahabr.ru/post/239465/)
