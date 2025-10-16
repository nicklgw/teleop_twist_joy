
ros2 launch teleop_twist_joy teleop-launch.py # 启动脚本

ros2 param dump /teleop_twist_joy_node 
ros2 topic echo /joy
ros2 topic echo /cmd_vel

Vector3  linear
float64 x   # Vx 目标线速度Vx       [-1.0, 1.0]
float64 y   # Vy 目标线速度Vy       [-1.0, 1.0]
float64 z   # -
Vector3  angular
float64 x   # Wx 目标左右桨叶速度Wx  [0.0, 1.0]    0.0为刹车
float64 y   # -
float64 z   # Wz 目标角速度Wz       [-1.0, 1.0]
