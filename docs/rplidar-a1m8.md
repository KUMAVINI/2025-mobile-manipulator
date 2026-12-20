# TurtleBot3에서 RPLIDAR A1M8 사용하기

TurtleBot3의 기본 라이다 대신 RPLIDAR A1M8을 쓰기 위해 바꾼 내용입니다.
`rplidar_ros`도 TurtleBot3와 같은 `/scan` 토픽을 사용하므로 수정할 곳은 두 군데입니다.

## 1. bringup에 라이다 모델 추가

`turtlebot3_bringup/launch/robot.launch.py`에서 `LDS_MODEL`을 비교하는 부분에 다음 항목을 추가합니다.

```python
elif LDS_MODEL == 'a1':
    lidar_pkg_dir = LaunchConfiguration(
        'lidar_pkg_dir',
        default=os.path.join(get_package_share_directory('rplidar_ros'), 'launch'))
    LDS_LAUNCH_FILE = '/rplidar_a1_launch.py'
```

## 2. frame_id 맞추기

TurtleBot3는 라이다의 `frame_id`로 `base_scan`을 사용합니다.
`rplidar_ros`의 `rplidar_a1_launch.py`에서 기본값 `laser`를 `base_scan`으로 바꿉니다.

```python
frame_id = LaunchConfiguration('frame_id', default='base_scan')
```

## 3. 실행

```bash
export TURTLEBOT3_MODEL=burger
export LDS_MODEL=a1
ros2 launch turtlebot3_bringup robot.launch.py
```

자세한 설명은 [블로그 글](https://blog.naver.com/dhelwllcd/224043701047)에 있습니다.
