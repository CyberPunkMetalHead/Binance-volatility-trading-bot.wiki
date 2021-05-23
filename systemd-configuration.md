# Systemd service (**linux only**)

> [Courtesy of @lavaground](https://github.com/CyberPunkMetalHead/Binance-volatility-trading-bot/pull/138)

The systemd-version used for this setup is `219`, we'll be using a `venv` for python and `nano` for text-operations, the sample user is called `ec2-user` and the bot is cloned to `/home/ec2-user/bot`.

`Paste code in nano = mouse-rightclick`

`SAVE file in nano = CTRL + O followed by ENTER`

`EXIT file in nano = CTRL + X`

Create the service config file via opening the texteditor 'nano'
```sh
sudo nano /lib/systemd/system/binancebot.service
```

Paste the following code into the file, edit paths and user in WorkingDirectory, User and ExecStart to suite your settings, SAVE and EXIT
```sh
[Unit]
Description=Binance Bot Service
After=multi-user.target
[Service]
Type=idle
WorkingDirectory=/home/ec2-user/bot
User=ec2-user
ExecStart=/home/ec2-user/bot/.venv/bin/python3 -u '/home/ec2-user/bot/Binance Detect Moonings.py'
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=binance-bot
[Install]
WantedBy=multi-user.target
```

Create the rsyslog configuration via opening the texteditor 'nano'
```sh
sudo nano /etc/rsyslog.d/binancebot.conf
```

Paste the following code into the file (rightclick), SAVE and EXIT
```sh
template(name="bot-tmplt" type="string"
            string="%msg:1:$%\n"
        )
if $programname == "binance-bot" then /var/log/binancebot/bot.log;bot-tmplt
& stop
```
Create the logfile folder
```sh
sudo mkdir /var/log/binancebot
```
Just to be on the safe side: Create the logfile in the folder, SAVE and EXIT
```sh
sudo nano /var/log/binancebot/bot.log
```
Refresh services list
```sh
sudo systemctl daemon-reload
```
Restart rsyslog service (i think this could be skipped as we are rebooting soon)
```sh
sudo systemctl restart rsyslog
```
Enable the Binance Bot service to run at system boot
```sh
sudo systemctl enable binancebot
```
Reboot the machine
```sh
sudo reboot
```
Now we have setup the bot as a service and it autostarts with the machine. 

## **How to / Commands:**

We can manually start, stop, restart and view the status of the service with the following commands:
```sh
sudo systemctl start binancebot
```
```sh
sudo systemctl stop binancebot
```
```sh
sudo systemctl restart binancebot
```
```sh
sudo systemctl status binancebot
```
To view the log file we can use e.g. tail or mutlitail (if installed)
```sh
tail -f -n 100 /var/log/binancebot/bot.log
```
Any changes to the config files of either of the services will need to be applied with at least:
```sh
sudo systemctl daemon-reload
sudo systemctl restart SERVICENAME
```
Changing the config.yml of the bot requires `sudo systemctl restart binancebot` to be applied.