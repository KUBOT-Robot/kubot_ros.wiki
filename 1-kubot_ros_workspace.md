這頁將介紹kubot_ros work space, 並進行初始化設定方法


>若不想全部安裝可以分別下載 :

- 2-2 基礎底盤控制（下位機功能）:

```sh
cd ~/kubot_ros/ros_ws/src/
git clone https://github.com/kubot080301/kubot_base_driver.git
```

- 2-3 仿真模組（RViZ, GAZEBO):

```sh
cd ~/kubot_ros/ros_ws/src/
git clone https://github.com/kubot080301/kubot_simulation.git
```

 - 2-4 導航模組範例（2D SLAM, 3D SLAM, 激光雷達, 自動導航等）:

```sh
cd ~/kubot_ros/ros_ws/src/
git clone https://github.com/kubot080301/kubot_slam_pkg.git
cd ~/kubot_slam_pkg/third_party_pkg/
git clone https://github.com/ros-perception/openslam_gmapping.git
git clone https://github.com/ros-perception/slam_gmapping.git