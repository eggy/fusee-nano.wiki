# Hardware Used
* Raspberry Pi Zero
* Battery Pack
* USB-OTG cable, allowing power (Or USB hub)

# Quick raspbian notes
These are some commands I've ran while preparing raspbian. I will eventually write up a formal guide if somebody else has not already (copy & paste these into a shell script for easy prep).

```
make INTERMEZZO=/usr/share/fusee-nano/intermezzo.bin
sudo cp fusee-nano /usr/bin
sudo mkdir /usr/share/fusee-nano
sudo cp files/intermezzo.bin /usr/share/fusee-nano/
sudo cp files/fusee.bin /usr/share/fusee-nano/payload.bin
sudo chmod 755 /usr/share/fusee-nano/payload.bin
sudo cp files/40-tegra_rcm_udev.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo systemctl restart systemd-udevd
```

