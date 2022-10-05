# Troubleshooting

## qFlipper doesn't find my Flipper

You need to plug in Flipper before opening qFlipper, or it will not be recognized

## qFlipper says "Permission Denied" or "Cannot access serial ports"

You will need to grant write permission to serial port, you can proceed in two ways:

### Add an udev rule

Create a file in `/etc/udev/rules.d/42-flipperzero.rules` with the folowing content:

```
#Flipper Zero serial port
SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="5740", ATTRS{manufacturer}=="Flipper Devices Inc.", TAG+="uaccess"
#Flipper Zero DFU
SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="df11", ATTRS{manufacturer}=="STMicroelectronics", TAG+="uaccess"
#Flipper ESP32s2 BlackMagic
SUBSYSTEMS=="usb", ATTRS{idVendor}=="303a", ATTRS{idProduct}=="40??", ATTRS{manufacturer}=="Flipper Devices Inc.", TAG+="uaccess"

```

followed by the following commands to load them:

```sh
sudo udevadm control --reload-rules
sudo udevadm trigger
```

### Add your user to the dialout group

You can add your user to the dialout group with this command:

```
sudo usermod -a -G dialout $USER
```

You will need to terminate your session and log in back.