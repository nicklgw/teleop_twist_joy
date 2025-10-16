
ros2 launch teleop_twist_joy teleop-launch.py # 启动脚本

ros2 param dump /teleop_twist_joy_node 
ros2 topic echo /joy
ros2 topic echo /cmd_vel
