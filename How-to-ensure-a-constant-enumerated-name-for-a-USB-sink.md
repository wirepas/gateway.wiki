# Why?
When using a USB sink (or connected through an FTDI cable), the same sink may be enumerated with different names in your file system (/dev/ttyACM0 and /dev/ttyACM1 later on).
It happens especially if the sink is removed and plugged it back while system is still running.

As sinkService require an hardcoded name, this situation can lead to a sinkService exiting immediately (in a loop if started periodically).

Please follow the following steps to avoid this kind of situation an always assign the same custom name to your sink.

# How?
1.  Connect the sink a first time to get an automatically assigned port (<port_name>):

```shell
    /dev/ttyACM0, /dev/ttyUSB1,...
```

2.  Execute the following command to get device informations
```shell
    udevadm info --name=<port_name> --attribute-walk
```

3.  Note down the following attributes:
```shell
    ATTRS{serial} <serial>
    ATTRS{idProduct} <idProduct>
    ATTRS{idVendor} <idVendor>
```

4.  Create a file in /etc/udev/rules.d/99-usb-serial.rules containing:
```shell
   SUBSYSTEM=="tty", ATTRS{idVendor}=="<idVendor>", ATTRS{idProduct}=="<idProduct>", ATTRS{serial}=="<serial>", SYMLINK+="your_sink_name"
```

5.  Execute this command to take this new rule into use
```shell
    sudo udevadm trigger
```

Your sink will now always be enumerated as _/dev/"your_sink_name"_