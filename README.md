# Livox_ros2_jazzy
clone from https://github.com/Livox-SDK/livox_ros2_driver

Changes that have been done 
```
which python3
#should be /usr/bin/python3
/usr/bin/python3 -c "import catkin_pkg; print(catkin_pkg.__file__)"
sudo apt install python3-catkin-pkg python3-empy python3-lark
```

Some changes have been done to the CMakeLists file. These were added in the ExternalProject_add() section
```
PATCH_COMMAND find . --name CMakeLists.txt -exec sed -i "s/-Werror//g" {} +
-DCMAKE_CXX_FLAGES=-include memory -include cstdint
```

```
cd Livox_ros2_jazzy/
colcon build --cmake-args -DPython3_EXECUTABLE=/usr/bin/python3
source install/setup.bash
ros2 launch livox_ros2_driver livox_lidar_rviz_launch.py
```
 