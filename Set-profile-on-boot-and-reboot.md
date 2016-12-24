**Set your keyboard profile at boot time :**<br>
Store your profile file in /etc/g810/profile<br>
`sudo cp systemd/g810-led.service /usr/lib/systemd/system/`<br>
`sudo systemctl enable g810-led`<br>
`sudo systemctl start g810-led`<br><br>

**Set your keyboard profile for reboot :**<br>
Store your profile file in /etc/g810/reboot<br>
`sudo cp systemd/g810-led-reboot.service /usr/lib/systemd/system/`<br>
`sudo systemctl enable g810-led-reboot`<br>
