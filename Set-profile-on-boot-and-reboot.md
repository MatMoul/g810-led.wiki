**Set your keyboard profile at boot time :**<br>
`sudo mkdir /etc/g810-led`<br>
`sudo cp sample_profiles/group_keys /etc/g810-led/profile`<br>
`sudo cp systemd/g810-led.service /usr/lib/systemd/system/`<br>
`sudo systemctl enable g810-led`<br>

**Set your keyboard profile for reboot :**<br>
`sudo cp sample_profiles/all_off /etc/g810-led/reboot`<br>
`sudo cp systemd/g810-led-reboot.service /usr/lib/systemd/system/`<br>
`sudo systemctl enable g810-led-reboot`<br>
