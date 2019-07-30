As this reference implementation gateway is already dependent on systemd library (for sd-bus), it is natural to also use systemd to automatically launch the gateway.

Here are systemd service script examples to automatically launch a sink service and a transport service at boot time.

Environment for this example:
  *  a sink with baudrate _125000 kbits/s_ is attached on _/dev/ttyACM0_
  *  a user named *wirepas* is available
  *  sinkService binary is installed at _/home/wirepas/bin/sinkService_
  *  transport wheels are installed for all users in standard location
  *  transport settings file is available in _/home/wirepas/settings.yml_

# Sink service
File _/etc/systemd/system/wirepasSink1.service_

    [Unit]
    Description=Wirepas sink manager for sink connected to /dev/ttyACM0
    Requires=getty.target

    [Service]
    Type=simple
    User=wirepas
    ExecStart=/home/wirepas/bin/sinkService -b 125000 -p /dev/ttyACM0 -i 1
    Restart=always
    RestartSec=5

    [Install]
    WantedBy=multi-user.target

If the gateway has multiple sinks, you can add multiple sink services files (_wirepasSink2.service_,...)
Do not forget to update the port (-p option) and sink id (-i option)

# Transport service
File _/etc/systemd/system/wirepasTransport.service_

    [Unit]
    Description=Wirepas Transport Process
    Requires=network.target

    [Service]
    Type=simple
    User=wirepas
    ExecStart=/usr/local/bin/wm-gw --settings=/home/wirepas/settings.yml
    Restart=always
    RestartSec=5

    [Install]
    WantedBy=multi-user.target


# Enable and start the services:

    sudo systemctl enable wirepasSink1
    sudo systemctl start wirepasSink1

    sudo systemctl enable wirepasTransport
    sudo systemctl start wirepasTransport

# Check the status of the services:

    systemctl status wirepasSink1
    systemctl status wirepasTransport