By default, normal users have no access to removable serial port (ttyACM* or ttyUSB*). There are several ways to obtain the permission of these serial ports.

1. use `sudo` if the user is in the sudo group

2. add the user to dialout group

  `sudo adduser user_name dialout`

3. add a udev rule file to `/etc/udev/rule.d/`

  create a file (for example, 26-serial.rules) with the following content, put it into `/etc/udev/rule.d/` and 
  then reload udev rules using command `udevadm control --reload-rules`
  ```
  KERNEL=="ttyUSB[0-9]*",MODE="0666"
  KERNEL=="ttyACM[0-9]*",MODE="0666"
  ```