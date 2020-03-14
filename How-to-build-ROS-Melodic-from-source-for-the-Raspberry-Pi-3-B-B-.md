# Initial steps
Change the date of the device to the current actual date,
needed because the certificates of the download sources/websites may be invalidated due to incorrect start/due date.
```bash
sudo date -s "14 MAR 2020 10:06:30"
```


# Download required dependencies
1. Add ROS packages link to the APT packages sources, and add its key to authenticate the packages
```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
```
2. Update the APT packages list, mandatory since we need to re-build the packages cache list with ROS packages included
```bash
sudo apt-get update