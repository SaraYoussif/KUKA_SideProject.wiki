# Initial steps
Change the date of the device to the current actual date,
needed because the certificates of the download sources/websites may be invalidated due to incorrect start/due date.
```bash
sudo date -s "14 MAR 2020 10:06:30"
```

***

# Download required dependencies
1. Add ROS packages link to the APT packages sources, and add its key to authenticate the packages
    ```bash
    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

    sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
    ```
2. Update the APT packages list, mandatory since we need to re-build the packages cache list with ROS packages included
    ```bash
    sudo apt-get update
    ```
3. Install some prerequisite dependencies
    ```bash
    sudo apt-get install -y python-rosdep python-rosinstall-generator python-wstool python-rosinstall build-essential cmake
    ```
4. Install OGRE which is used by rviz
    ```bash
    sudo apt-get install libogre-1.9-dev
    ```
5. Initialize `rosdep`  and update its cache (command-line tool used to install ROS dependencies)
    ```bash
    sudo rosdep init
    rosdep update
    rosdep fix-permissions
    ```
6. Create a new `catkin` workspace (ROS build system: CMake + Python build scripts)
    ```bash
    mkdir ~/ros_catkin_ws
    cd ~/ros_catkin_ws
    ```
7. Generate and download the core packages of the `Desktop` variant of ROS
    ```bash
    rosinstall_generator desktop --rosdistro melodic --deps --wet-only --tar > melodic-desktop-wet.rosinstall
    wstool init -j8 src melodic-desktop-wet.rosinstall
    ```
    You can resume the download if it's interrupted by:
    ```bash
    wstool update -j4 -t src
    ```
8. Install a compatible version of `assimp` (Open Asset Import Library) to fix `collada_urdf` dependency problem
    ```bash
    mkdir -p ~/ros_catkin_ws/external_src
    cd ~/ros_catkin_ws/external_src
    wget http://sourceforge.net/projects/assimp/files/assimp-3.1/assimp-3.1.1_no_test_models.zip/download -O assimp-3.1.1_no_test_models.zip
    unzip assimp-3.1.1_no_test_models.zip
    cd assimp-3.1.1
    cmake .
    make
    sudo make install
    cd ~/ros_catkin_ws
    ```
9. Install the generated core packages of ROS
    ```bash
    rosdep install --from-paths src --ignore-src --rosdistro melodic -y
    ```

***

# Install the remaining dependencies
1. Increase the swap partition size, this is mandatory otherwise the make/installation process will hang due to heavy RAM usage
    ```bash
    sudo nano /etc/dphys-swapfile
    ```
    then replace the `CONF_SWAPSIZE` variable like this
    ```
    #CONF_SWAPSIZE=100
    CONF_SWAPSIZE=2048
    ```
    Save the file: `CTRL + S`

    Then exit nano: `CTRL + X`

    And restart the swapfile service
    ```bash
    sudo /etc/init.d/dphys-swapfile stop
    sudo /etc/init.d/dphys-swapfile start
    ```
2. Install the dependencies, before proceeding with this step make sure the device is cool enough since the compilation process takes around `~8 hours` and the device will heat up.
You may use `-j2` instead of `-j4` if a race condition happened or if the device heated up and hung up, but the build process will take longer
    ```bash
    sudo ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release --install-space /opt/ros/melodic -j4
    ```
3. Restore the swap partition size
    ```bash
    sudo nano /etc/dphys-swapfile
    ```
    then replace the `CONF_SWAPSIZE` variable like this
    ```
    CONF_SWAPSIZE=100
    #CONF_SWAPSIZE=2048
    ```
    Save the file: `CTRL + S`

    Then exit nano: `CTRL + X`

    And restart the swapfile service
    ```bash
    sudo /etc/init.d/dphys-swapfile stop
    sudo /etc/init.d/dphys-swapfile start
    ```

***

# Add ROS environment variables to `.bashrc` and test if it works
1. Add the environment variables of ROS to `.bashrc` so that they're added to the terminal session every time it's started
    ```bash
    echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
    ```
    Manually, you may setup those environment variables if you're running `SSH` session
    ```bash
    source /opt/ros/melodic/setup.bash
    ```
2. Run ROS to check whether it's working
    ```bash
    roscore
    ```

***

# Fix linkage of `LibEGL` libraries and enable `GL` driver for `rviz`
1. Link `LibEGL` to proper locations
    ```bash
    sudo ln -fs /opt/vc/lib/libEGL.so /usr/lib/arm-linux-gnueabihf/libEGL.so
    sudo ln -fs /opt/vc/lib/libEGL.so /usr/lib/arm-linux-gnueabihf/libEGL.so.1
    sudo ln -fs /opt/vc/lib/libGLESv2.so /usr/lib/arm-linux-gnueabihf/libGLESv2.so
    sudo ln -fs /opt/vc/lib/libGLESv2.so /usr/lib/arm-linux-gnueabihf/libGLESv2.so.2
    sudo ldconfig
    ```
2. Enable `GL` driver
    ```bash
    sudo raspi-config
    ```
    Then select: `Advanced Options` ---> `GL Driver` ---> `GL (Fake KMS)`

3. Test to see if `rviz` is working.
    In a terminal session run
    ```bash
    roscore
    ```
    And in another terminal session run
    ```bash
    rviz
    ```