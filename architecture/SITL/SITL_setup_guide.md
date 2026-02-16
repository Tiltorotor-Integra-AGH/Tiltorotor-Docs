# SITL setup

**System:** Ubuntu 24.04 LTS 

**ROS Version:** ROS 2 Jazzy Jalisco

**Simulator:** Gazebo Harmonic + ArduPilot SITL

## 1. Install System Dependencies & Gazebo Harmonic
Since we are using ROS 2 Jazzy, we need the OSRF repositories for Gazebo Harmonic headers and GStreamer libraries for camera simulation.

```bash
# 1. Add OSRF repositories (required for libgz-sim8-dev)
sudo wget [https://packages.osrfoundation.org/gazebo.gpg](https://packages.osrfoundation.org/gazebo.gpg) -O /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] [http://packages.osrfoundation.org/gazebo/ubuntu-stable](http://packages.osrfoundation.org/gazebo/ubuntu-stable) $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null

# 2. Update package list
sudo apt update

# 3. Install Gazebo development headers and JSON library
sudo apt install libgz-sim8-dev rapidjson-dev -y

# 4. Install GStreamer libraries (CRITICAL for camera/video plugins)
sudo apt install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev gstreamer1.0-plugins-bad gstreamer1.0-libav gstreamer1.0-gl -y
```
## 2. Ardupilot Firmaware Setup (SITL).

Download the ArduPIlot source code and insrall build tools.

```bash
# 1. Clone the ArduPilot repository
cd ~
git clone --recursive [https://github.com/ArduPilot/ardupilot.git](https://github.com/ArduPilot/ardupilot.git)
cd ardupilot

# 2. Run the environment setup script (Installs python deps, ARM compiler, etc.)
Tools/environment_install/install-prereqs-ubuntu.sh -y

# 3. Reload profile (or close/reopen terminal after this step)
. ~/.profile

# 4. Configure and build SITL for the first time
./waf configure --board sitl
./waf copter
```
## 3. Build the bridge (ardupilot_gazebo Plugin).

This plugin acts as the translator between ArduPilot (PWM/Motor commands) and Gazebo (Forces/Physics).

```bash
# 1. Clone the plugin repository
cd ~
git clone [https://github.com/ArduPilot/ardupilot_gazebo.git](https://github.com/ArduPilot/ardupilot_gazebo.git)

# 2. Create build directory
cd ardupilot_gazebo
mkdir build && cd build

# 3. Configure CMake (Release mode with Debug Info)
cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo

# 4. Compile and Install
make -j4
sudo make install
```
## 4. Configure enviormental variables.

Add these lines to ~/.bashrc to ensure Gazebo can find the plugin and models automatically.

```bash
echo 'export GZ_SIM_SYSTEM_PLUGIN_PATH=$HOME/ardupilot_gazebo/build:${GZ_SIM_SYSTEM_PLUGIN_PATH}' >> ~/.bashrc
echo 'export GZ_SIM_RESOURCE_PATH=$HOME/ardupilot_gazebo/models:$HOME/ardupilot_gazebo/worlds:${GZ_SIM_RESOURCE_PATH}' >> ~/.bashrc

# Apply changes
source ~/.bashrc
```

## 5. Usage (Running the sim).

Open two separate terminals.

**Terminal 1 (Physics - Gazebo):**

```bash
gz sim -v4 -r iris_runway.sdf
```

**Terminal 2 (Firmware - ArduPilot):**

```bash
cd ~/ardupilot
sim_vehicle.py -v Copter -f gazebo-iris --console
```
