**Set your keyboard profile at boot time :**<br><br>
Store your profile file in /etc/g810/profile<br><br>
`cat << EOF > /usr/lib/systemd/system/g810-led.service`<br>
`[Unit]`<br>
`Description=Set Logitech G810 Led Profile`<br><br>
`[Service]`<br>
`ExecStart=/bin/g810-led -p /etc/g810-led/profile`<br><br>
`[Install]`<br>
`WantedBy=multi-user.target`<br>
`EOF`<br><br>
`systemctl start g810-led`<br>
`systemctl enable g810-led`<br><br>

**Set your keyboard profile for reboot :**<br><br>
Store your profile file in /etc/g810/reboot<br><br>
`cat << EOF > /usr/lib/systemd/system/g810-led-reboot.service`<br>
`[Unit]`<br>
`Description=Set Logitech G810 Led Profile on reboot`<br><br>
`[Service]`<br>
`ExecStart=/bin/g810-led -p /etc/g810-led/reboot`<br><br>
`[Install]`<br>
`WantedBy=multi-user.target`<br>
`EOF`<br><br>
`systemctl start g810-led-reboot`<br>
`systemctl enable g810-led-reboot`<br>