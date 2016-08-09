You can use g810-led as non root with the following udev rules...

**G810 :**<br>
`cat << EOF > /etc/udev/rules.d/g810.rules`<br>
`ACTION=="add", SUBSYSTEMS=="usb", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="c331", MODE="660", GROUP="users"`<br>
`EOF`<br><br>

**G410 :**<br>
`cat << EOF > /etc/udev/rules.d/g410.rules`<br>
`ACTION=="add", SUBSYSTEMS=="usb", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="c330", MODE="660", GROUP="users"`<br>
`EOF`<br><br>
