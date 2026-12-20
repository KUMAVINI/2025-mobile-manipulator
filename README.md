# 2025 모바일 매니퓰레이터 제작 프로젝트

무한궤도로 움직이는 ROS2 기반 자율주행 차체에 로봇팔을 결합한 개인 제작 프로젝트입니다.
기구 설계, 3D 프린팅과 레이저 커팅, 조립, ROS2 구동까지 직접 진행했습니다.

> *A DIY tracked mobile manipulator: custom chassis and arm designed in Fusion 360, running ROS2 SLAM and navigation.*

![완성한 로봇](images/robot-side.jpg)

| 항목 | 내용 |
|---|---|
| 제작 기간 | 2025년 8월 ~ 10월 (약 3개월) |
| 형태 | 무한궤도 차체 + 로봇팔 + 그리퍼 |
| 확인한 기능 | 원격 주행, Cartographer 지도 작성, Navigation 자율주행, 로봇팔 단독 구동 |

## 동작

| 로봇팔 구동 | 저장한 지도에서 Navigation 실행 |
|---|---|
| ![로봇팔 구동](images/arm-test.gif) | ![Navigation 비용 지도](images/navigation.jpg) |

## 구성

| 구분 | 사용한 것 |
|---|---|
| 구동 모터 | ROBOTIS DYNAMIXEL XM430 시리즈 |
| 제어 보드 | OpenCR (IMU 내장) |
| 컴퓨터 | Intel NUC |
| 라이다 | RPLIDAR A1M8 |
| 소프트웨어 | ROS2 Humble, TurtleBot3 패키지, Cartographer, Navigation |
| 설계 | Autodesk Fusion 360 |
| 제작 | 3D 프린터, 레이저 커팅 (3T 합판, 아크릴), 알루미늄 프로파일 |

로봇팔은 WidowX 250s의 구조를 참고해 만들었고, 차체 소프트웨어는 TurtleBot3 공개 소스를 이 로봇에 맞게 설정해 사용했습니다.

## 설계가 바뀐 과정

처음부터 완성된 설계로 시작하지 않고, 만들어 보면서 고쳐 나갔습니다. 그래서 초기 도면과 완성한 로봇의 모습이 많이 다릅니다.

| | 처음 | 완성 |
|---|---|---|
| 이동 방식 | 고무바퀴 4개 | 무한궤도 |
| 차체 | 판 한 장에 모두 배치 | 여러 판으로 나눈 하부 + 상판의 2층 구조 |
| 라이다 | 차체 끝부분 위 | 차체 중앙, 상판 아래 |
| 제어 보드 | U2D2 | OpenCR |
| 배터리 | 차체 안쪽 | 상판 가운데 |
| 상판 | 합판 | 검은색 아크릴 |

### 0. 선행 작업 (2025년 2~3월)

OpenMANIPULATOR-X를 출력해 조립하고, XY축으로 움직이는 이송대에 올려 보았습니다. X축 모터의 토크가 부족해 느리게만 움직일 수 있었고, 벨트 장력은 고정 부품을 추가로 만들어 개선했습니다. 이후 로봇팔을 이동 로봇에 얹는 방향으로 새 프로젝트를 시작했습니다.

### 1. 바퀴 달린 첫 차체 (8월 초)

판 한 장에 로봇팔 받침과 제어 보드 자리를 모두 배치했습니다. 합판과 아크릴을 레이저로 자르고, 모터 고정부와 로봇팔 받침은 3D 프린터로 만들었습니다. 아래는 이때의 도면으로, 이후 설계에서는 구조가 바뀌었습니다.

<img src="images/cad-plate.jpg" alt="첫 차체 도면" width="350">

### 2. 무한궤도로 변경 (8월 초)

고무바퀴 대신 무한궤도를 적용했습니다. 이때 한 장이던 판을 여러 장으로 나누고, 원통형이던 로봇팔 받침도 모터를 기둥으로 받치는 구조로 바꿨습니다.

<img src="images/build-tracks.jpg" alt="무한궤도를 단 차체" width="450">

### 3. 1층에서 2층 구조로 (8월 중순)

처음 모델링에서는 라이다, 제어 보드, 로봇팔이 모두 같은 층에 놓여 있었습니다. 라이다를 차체 중앙으로 옮기면서 그 위에 상판을 올리고, 로봇팔은 상판 위로 나오게 했습니다. IMU가 필요해 제어 보드도 U2D2에서 OpenCR로 바꿨습니다.

| 변경 전 | 변경 후 |
|---|---|
| ![1층 구조 모델링](images/cad-early.jpg) | ![2층 구조 모델링](images/cad-deck.jpg) |

8월 말에는 로봇팔 없이 차체만으로 먼저 주행을 시험했습니다.

### 4. 조립하며 다듬기 (10월 초)

넓은 판으로 막혀 있던 옆면을 상판을 받치는 지지대만 남긴 형태로 바꿨습니다. 컴퓨터는 차체 앞쪽에, 라이다는 중앙에 두었고 배터리는 상판 가운데에 고정했습니다.

<img src="images/cad-final.jpg" alt="최종 모델링" width="550">

| 내부 조립 | 중앙에 배치한 라이다 |
|---|---|
| ![내부 조립](images/build-inside.jpg) | ![라이다](images/build-lidar.jpg) |

### 5. 통합 시험과 마감 (10월)

Cartographer로 방의 지도를 만들어 저장하고, Navigation으로 경로 계획과 주행을 확인했습니다. 마지막으로 합판이던 상판을 검은색 아크릴로 바꿔 전체 색을 맞췄습니다.

![아크릴 상판으로 바꾼 모습](images/robot-acrylic.jpg)

## 문제와 해결

| 문제 | 해결 |
|---|---|
| 3T 합판으로 만든 차체가 휠 우려 | 가운데에 보강 지지대를 설계해 추가 |
| TurtleBot3는 바퀴 모터가 2개인데 이 로봇은 4개 | DYNAMIXEL의 Secondary ID를 설정해 4개 모터를 함께 구동 |
| U2D2에는 IMU가 없음 | IMU가 내장된 OpenCR로 바꾸고 내부 배치를 다시 설계 |
| TurtleBot3 기본 라이다와 다른 모델 사용 | bringup 실행 파일과 `frame_id`를 수정 ([방법 정리](docs/rplidar-a1m8.md)) |

## 앞으로 개선할 점

- 토션 바와 로드휠을 넣은 현가장치
- 빈 곳이 없도록 지도를 더 꼼꼼히 작성

## 제작기

- [로봇팔 모빌리티 제작기 1](https://blog.naver.com/dhelwllcd/223957459494)
- [제작기 2](https://blog.naver.com/dhelwllcd/223965021384)
- [주행 시험](https://blog.naver.com/dhelwllcd/223985289699) (영상)
- [제작 현황 3](https://blog.naver.com/dhelwllcd/224032121288)
- [하드웨어 완성 4](https://blog.naver.com/dhelwllcd/224034051775)
- [Cartographer와 Navigation 시험](https://blog.naver.com/dhelwllcd/224037843141) (영상)
- [완성](https://blog.naver.com/dhelwllcd/224044541902)

## 참고한 공개 프로젝트

- [ROBOTIS TurtleBot3](https://github.com/ROBOTIS-GIT/turtlebot3)
- [ROBOTIS OpenMANIPULATOR](https://github.com/ROBOTIS-GIT/open_manipulator)
- [Slamtec rplidar_ros](https://github.com/Slamtec/rplidar_ros)
