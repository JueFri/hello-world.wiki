
# Beok TDS21WIFI-WP Thermoregulator


*  Heating System: Applied to temperature control of water heating applicance. Not applicable to boilers.

*  Control from your phone: Monitor and control your heating from anywhere using your phone.

*  Helps save energy: Work according to programming or phone control, saving energy when you leave.

Features

*  Memory Function - Memorize all your settings after sudden power-off. When power is on again, you do not need to reset it. 

*  Programmable Function - With weekly programmable function. 5+2 or 6+1 or 7 days program is optional. 

*  WiFi Enabled - Makes it easy to remotely control and schedule the comfort of your home.


*  Easy installation and WiFi connection. Easy to program from unit or with app.

*  Large glass screen with white backlight, suitable for your stylish house.

*  Passed CE and ROHS certification. Tested to the highest industry standards.



​​

# Broadlink Python API

## Python installation
You need Python2 on your device running the script. 
```bash
[10:28:07] openhabian@raspi3:~$ python -V 
Python 2.7.9
[10:37:54] openhabian@raspi3:~$
```

## Broadlink Python API installation

So if you’ve installed it (make sure you also have the right python setuptools) 
you will need to install the broadlink python API fork from github.

* Clone this https://github.com/ptd006/python-broadlink

```bash
sudo python2.7 setup.py1 install
```

++++ Output |
```bash
[11:21:29] openhabian@raspi3:~/python-broadlink-master$ sudo python2.7 setup.py install
running install
running bdist_egg
running egg_info
creating broadlink.egg-info
writing requirements to broadlink.egg-info/requires.txt
writing broadlink.egg-info/PKG-INFO
writing top-level names to broadlink.egg-info/top_level.txt
writing dependency_links to broadlink.egg-info/dependency_links.txt
writing manifest file 'broadlink.egg-info/SOURCES.txt'
reading manifest file 'broadlink.egg-info/SOURCES.txt'
writing manifest file 'broadlink.egg-info/SOURCES.txt'
installing library code to build/bdist.linux-armv7l/egg
running install_lib
running build_py
creating build
creating build/lib.linux-armv7l-2.7
creating build/lib.linux-armv7l-2.7/broadlink
copying broadlink/__init__.py -> build/lib.linux-armv7l-2.7/broadlink
creating build/bdist.linux-armv7l
creating build/bdist.linux-armv7l/egg
creating build/bdist.linux-armv7l/egg/broadlink
copying build/lib.linux-armv7l-2.7/broadlink/__init__.py -> build/bdist.linux-armv7l/egg/broadlink
byte-compiling build/bdist.linux-armv7l/egg/broadlink/__init__.py to __init__.pyc
creating build/bdist.linux-armv7l/egg/EGG-INFO
copying broadlink.egg-info/PKG-INFO -> build/bdist.linux-armv7l/egg/EGG-INFO
copying broadlink.egg-info/SOURCES.txt -> build/bdist.linux-armv7l/egg/EGG-INFO
copying broadlink.egg-info/dependency_links.txt -> build/bdist.linux-armv7l/egg/EGG-INFO
copying broadlink.egg-info/not-zip-safe -> build/bdist.linux-armv7l/egg/EGG-INFO
copying broadlink.egg-info/requires.txt -> build/bdist.linux-armv7l/egg/EGG-INFO
copying broadlink.egg-info/top_level.txt -> build/bdist.linux-armv7l/egg/EGG-INFO
creating dist
creating 'dist/broadlink-0.6-py2.7.egg' and adding 'build/bdist.linux-armv7l/egg' to it
removing 'build/bdist.linux-armv7l/egg' (and everything under it)
Processing broadlink-0.6-py2.7.egg
creating /usr/local/lib/python2.7/dist-packages/broadlink-0.6-py2.7.egg
Extracting broadlink-0.6-py2.7.egg to /usr/local/lib/python2.7/dist-packages
Adding broadlink 0.6 to easy-install.pth file

Installed /usr/local/lib/python2.7/dist-packages/broadlink-0.6-py2.7.egg
Processing dependencies for broadlink==0.6
Searching for PyCRC
Reading https://pypi.python.org/simple/PyCRC/
Best match: PyCRC 1.21
Downloading https://pypi.python.org/packages/86/57/ec944f60e283a463a3a90249de09b1fceda1299101a0d079e385edabfb4c/PyCRC-1.21.tar.gz#md5=47d0e22393b9560b9db2de09f6d639e8
Processing PyCRC-1.21.tar.gz
Writing /tmp/easy_install-36_BJH/PyCRC-1.21/setup.cfg
Running PyCRC-1.21/setup.py -q bdist_egg --dist-dir /tmp/easy_install-36_BJH/PyCRC-1.21/egg-dist-tmp-bhLuB9
warning: no previously-included files matching '__pycache__' found under directory '*'
warning: no previously-included files matching '*.py[co]' found under directory '*'
Adding PyCRC 1.21 to easy-install.pth file

Installed /usr/local/lib/python2.7/dist-packages/PyCRC-1.21-py2.7.egg
Searching for pycrypto==2.6.1
Best match: pycrypto 2.6.1
Adding pycrypto 2.6.1 to easy-install.pth file

Using /usr/lib/python2.7/dist-packages
Finished processing dependencies for broadlink==0.6
[11:21:46] openhabian@raspi3:~/python-broadlink-master$
```
++++

## Broadlink Python API commands

```bash
[12:54:34] openhabian@raspi3:~/broadlink-thermostat-master$
[12:54:37] openhabian@raspi3:~/broadlink-thermostat-master$ python2.7
Python 2.7.9 (default, Sep 17 2016, 20:26:04)
[GCC 4.9.2] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import broadlink
>>> broadlink.setup('Friemann', '#An#der#Windmuehle#58#', 3)
>>> devices = broadlink.discover(timeout=5)
>>>
```


# Broadlink MQTT bridge

## Installation
### MQTT bridge

Then you’re ready to download the MQTT bridge:

*     Download this https://github.com/ralphm2004/broadlink-thermostat

### MQTT client

```bash
sudo pip install paho-mqtt
```

++++ Output |
```bash
[11:29:57] openhabian@raspi3:~$ sudo pip install paho-mqtt
Downloading/unpacking paho-mqtt
    Downloading paho-mqtt-1.3.1.tar.gz (80kB): 80kB downloaded
    Running setup.py (path:/tmp/pip-build-pKneqc/paho-mqtt/setup.py) egg_info for package paho-mqtt

Installing collected packages: paho-mqtt
    Running setup.py install for paho-mqtt

Successfully installed paho-mqtt
Cleaning up...
[11:30:20] openhabian@raspi3:~$
```
++++

## Configuration

Edit the “broadlink-thermostat.conf” to your needs

```bash
cd /home/openhabian/broadlink-thermostat-master 
sudo nano broadlink-thermostat.conf
```

Add in the following text
++++ broadlink-thermostat.conf |
```bash
## lookup parameters

lookup_timeout = 20

#send data every x seconds

loop_time = 60

#rediscover devices every x seconds

rediscover_time = 600

# loop_mode refers to index in [ "12345,67" , "123456,7 , "1234567" ]

# E.G. loop_mode 2 means very day (including Sat and Sun) follows the weekday schedule
loop_mode = 0

# lock device

remote_lock = 0

## MQTT connection parameters

mqtt_broker = '192.168.0.15'       # default: 'localhost'
mqtt_port = 1883                # default: 1883
mqtt_clientid = 'broadlink'
mqttname = 'mqtt'
mqtt_username = 'openhabian'
mqtt_password = 'habopen'
mqtt_topic_prefix = '/broadlink'
mqtt_retain = False
mqtt_qos = 0
## MQTT TLS parameters

# Required with TLS: a string path to the Certificate Authority certificate files that are to be treated as trusted by this client.
# ca_certs = '/path/to/ca_certsfile'

# Optional Clients Cert/Key
# certfile = '/path/to/certfile'

# keyfile  = '/path/to/keyfile'
# Required TLS version. Valid values: 'sslv3', 'tlsv1', 'tlsv1.2'

# tls_version = 'tlsv1.2'
```
++++
and save and exit the nano editor.

## Operation

### Manual start
Now you can start it via
```bash 
cd /home/openhabian/broadlink-thermostat-master
python2.7 broadlink-thermostat.py
``` 
and it should start the discovery and push all discovered devices and their state to MQTT. 

Example output:
```bash
broadlink discover
found: 192.168.0.168 ce889b34ea34
PID child 11754
Hysen heating controller
set time 18:18:28 3
    ce889b34ea34 room_temp 22.5
    ce889b34ea34 room_temp 23.0
    ce889b34ea34 room_temp 23.0
    ce889b34ea34 room_temp 23.0
    ce889b34ea34 room_temp 23.0
    ce889b34ea34 room_temp 23.0
``` 

### Manual commands

If you wanna control it from HASS for example you can send MQTT messages to the following topic:

*     /[topic]/[mac]/cmd/[command]

The command can be one of the following:

    ; set_temp : with the float value in the body
    ; set_mode : with auto_mode, loop_mode - Example set auto_mode = 0, loop_mode = 0 ("12345,67")
    ; set_time : with hour, minute, second, weekday
    ; set_power : with power, remote_lock - Example power=1, remote_lock=0
    ; set_advanced : with loop_mode, sensor, osv, dif, svh, svl, adj, fre, poweron
    ; set_schedule : with weekday, weekend
    ; switch_to_auto : 
    ; switch_to_manual : 
    


#### Subscribe

```bash 
sudo mosquitto_sub -v -u openhabian -P habopen -t '/broadlink/#'
sudo mosquitto_sub -v -u openhabian -P habopen -t /broadlink/ce889b34ea34/power
sudo mosquitto_sub -v -u openhabian -P habopen -t /broadlink/ce889b34ea34/schedule
```

#### Publish

```bash
sudo mosquitto_pub -u openhabian -P habopen -t /broadlink/ce889b34ea34/cmd/set_mode -m '1' 
sudo mosquitto_pub -u openhabian -P habopen -t /broadlink/ce889b34ea34/cmd/switch_to_auto -m ''
sudo mosquitto_pub -u openhabian -P habopen -t /broadlink/ce889b34ea34/cmd/switch_to_manual -m ''
sudo mosquitto_pub -u openhabian -P habopen -t /broadlink/ce889b34ea34/cmd/set_temp -m '3'
sudo mosquitto_pub -u openhabian -P habopen -t /broadlink/ce889b34ea34/cmd/set_schedule  -m '[{"start_hour": 6, "temp": 20.0, "start_minute": 0}, {"start_hour": 8, "temp": 15.0, "start_minute": 0}, {"start_hour": 11, "temp": 15.0, "start_minute": 30}, {"start_hour": 12, "temp": 15.0, "start_minute": 30}, {"start_hour": 17, "temp": 22.0, "start_minute": 0}, {"start_hour": 22, "temp": 15.0, "start_minute": 0}], [{"start_hour": 8, "temp": 22.0, "start_minute": 0}, {"start_hour": 23, "temp": 15.0, "start_minute": 0}]({"start_hour"/ 6, "temp"/ 20.0, "start_minute"/ 0}, {"start_hour"/ 8, "temp"/ 15.0, "start_minute"/ 0}, {"start_hour"/ 11, "temp"/ 15.0, "start_minute"/ 30}, {"start_hour"/ 12, "temp"/ 15.0, "start_minute"/ 30}, {"start_hour"/ 17, "temp"/ 22.0, "start_minute"/ 0}, {"start_hour"/ 22, "temp"/ 15.0, "start_minute"/ 0}], [{"start_hour"/ 8, "temp"/ 22.0, "start_minute"/ 0}, {"start_hour"/ 23, "temp"/ 15.0, "start_minute"/ 0})'
```

### Automatic start

To run a program on your Raspberry Pi at startup use the **systemd** files. systemd provides a standard process for controlling what programs run when a Linux system boots up. Note that systemd is available only from the Jessie versions of Raspbian OS.

#### Create A Unit File

Create a configuration file (aka a unit file) that tells **systemd** what we want it to do and when

```bash 
sudo nano /lib/systemd/system/broadlink.service
```

Add in the following text
++++ broadlink.service |
```bash
[Unit]
Description=Broadlink MQTT bridge service
After=multi-user.target

[Service]
Type=idle
ExecStart=/usr/bin/python -u /home/openhabian/broadlink-thermostat-master/broadlink-thermostat.py
User=openhabian
WorkingDirectory=/home/openhabian/broadlink-thermostat-master

[Install]
WantedBy=multi-user.target
```
++++ 
and save and exit the nano editor.

This defines a new service called “broadlink” and we are requesting that it is launched once the multi-user environment is available. The “ExecStart” parameter is used to specify the command we want to run. The “Type” is set to “idle” to ensure that the ExecStart command is run only when everything else has loaded. Note that the paths are absolute and define the complete location of Python as well as the location of our Python script.

The permission on the unit file needs to be set to 644 :
```bash 
sudo chmod 644 /lib/systemd/system/broadlink.service
``` 


#### Configure systemd

Now the unit file has been defined we can tell **systemd** to start it during the boot sequence

```bash 
sudo systemctl daemon-reload
sudo systemctl enable broadlink.service
```
Reboot the Pi and your custom service should run.

#### Check status of your service

You can check the status of your service using
```bash 
sudo systemctl status broadlink.service
```

#### Check stdout of your service

**systemd** by default captures all stdout and stderr emitted from the program you run in a service and writes it to the system journal, so you can view all of the stdout from the program using journalctl. You can filter based on service name thus you can view only the portion of the journal belonging to your service like this:

```bash 
sudo journalctl -u broadlink.service
```

To follow logs in real time:
```bash 
sudo journalctl -f -u broadlink
```

# Dokumentation

*  [https://community.openhab.org/t/electronic-heating-thermostat-reverse-engineering-beok-floureon-decdeal/39251/4](https///community.openhab.org/t/electronic-heating-thermostat-reverse-engineering-beok-floureon-decdeal/39251/4)

*  [https://github.com/ptd006/python-broadlink](https///github.com/ptd006/python-broadlink)

*  [https://github.com/ralphm2004/broadlink-thermostat](https///github.com/ralphm2004/broadlink-thermostat)

*  [https://www.youtube.com/watch?v=Y0trA4RzTZg](https///www.youtube.com/watch?v=Y0trA4RzTZg)

*  [http://www.steves-internet-guide.com/into-mqtt-python-client/](http://www.steves-internet-guide.com/into-mqtt-python-client/)

*  [https://www.hivemq.com/blog/mqtt-client-library-paho-python](https///www.hivemq.com/blog/mqtt-client-library-paho-python)

*  [https://www.dexterindustries.com/howto/run-a-program-on-your-raspberry-pi-at-startup/](https///www.dexterindustries.com/howto/run-a-program-on-your-raspberry-pi-at-startup/)
