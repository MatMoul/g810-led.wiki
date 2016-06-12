**Set your keyboard profile at boot time :**<br>
`cat << EOF > /usr/lib/systemd/system/g810-led.service`<br>
[Unit]
Description=Set Logitech G810 Led Profile

[Service]
ExecStart=/bin/g810-led /etc/g810-led/profile

[Install]
WantedBy=multi-user.target
EOF

systemctl start g810-led
systemctl enable g810-led