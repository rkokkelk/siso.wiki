In order to use the SISO application as a system service, use the following steps

1. Copy the systemd service file to `/etc/systemd/system/siso.service`
2. Change **User** & **ExecStart** to the appropriate values
3. Run `systemctl daemon-reload`
4. Enable siso at boot: `systemctl enable siso`
5. To start and stop:
  - `systemctl start siso`
  - `systemctl stop siso`

## systemd service file

```
[Unit]
Description=SISO web application
Documentation=https://github.com/rkokkelk/siso/wiki
After=network.target

[Service]
Type=simple
User=www-data
ExecStart= /opt/siso/bin/run
StandardOutput=null
Restart=on-failure
TimeoutSec=300

[Install]
WantedBy=multi-user.target
```