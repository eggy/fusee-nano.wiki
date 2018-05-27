# Quick installation notes
These are some commands I've ran while preparing the rPi Zero, I will eventually write up a formal guide if somebody else has not already (you can copy & paste these into a shell script).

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

