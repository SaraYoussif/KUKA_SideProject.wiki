1. Create a separate workspace
    ```bash
    mkdir -p ~/catkin_ws_rplidar/src/
    ```
2. Clone the `RPLIDAR` package into the newly created `src` folder and build it
    ```bash
    cd ~/catkin_ws_rplidar/src/
    sudo git clone https://github.com/Slamtec/rplidar_ros.git
    cd ~/catkin_ws_rplidar/
    catkin_make
    ```
3. Add the environment variables of this workspace to `.bashrc` so that they're added to every new terminal session
    ```bash
    echo "source ~/catkin_ws_rplidar/devel/setup.bash" >> ~/.bashrc
    ```
    Manually, you may setup those environment variables if you're running `SSH` session
    ```bash
    source ~/catkin_ws_rplidar/devel/setup.bash
    ```
4. Run the package to verify that it's working
    ```bash
    roslaunch rplidar_ros rplidar.launch
    ```