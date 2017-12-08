## gazeboでmotoman-sia5を動かそう


cd motoman2_ws

1. gazeboを起動
roslaunch motoman_gazebo sia5_with_dhand.launch

2. moveit!を起動
roslaunch motoman_moveit sia5_with_dhand_moveit_planning_execution.launch

3. serverを起動。入力待ち。
source devel/setup.bash
rosrun motion_planning motion_server

4. clientを起動し、入力
cd src/motion_planning/src
python client.py

5. gazebo内のmotomanが動く

ちなみに全部別の端末だよ！
