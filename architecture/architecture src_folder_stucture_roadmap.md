# Repository and Source folders structure

In this project we are using isolated workspaces architecture connected into one monorepo using symlink connections.
It allows to avoid conflicts during compilation and helps with keeping repository clean.

## Target folder structure on your disc.

Your structure in folder `~/projects/tiltrotor` after correct configuration should look as below:

```text
~/projects/tiltrotor/
├── repo/                     <-- Cloned from GitHub (source code)
│   ├── ros2_src/
│   └── gazebo_src/
├── ros2_ws/                  <-- Isolated eviornment for ROS2
│   ├── src/
│   │   └── ros2_src -> ~/projects/tiltrotor/repo/ros2_src (Symbolic link)
│   ├── build/                <-- Automatically generated folders (not present in Git)
│   └── install/
└── gz_ws/                    <-- Isolated build environment for Gazebo
    └── src/
        └── gazebo_src -> ~/projects/tiltrotor/repo/gazebo_src (Symbolic link)
```
