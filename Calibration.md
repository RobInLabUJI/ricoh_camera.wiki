# Calibration
For the calibration of the fish-eye cameras we are going to use the Unified Projection Model  ([C. Mei, and P. Rives, _Single View Point Omnidirectional Camera Calibration from Planar Grids_, ICRA 2007](https://ieeexplore.ieee.org/document/4209702)).

There are two software packages available for fish-eye camera calibration:
* [CamOdoCal](https://github.com/hengli/camodocal)
* [Kalibr](https://github.com/ethz-asl/kalibr)

The steps of the calibration process are presented below for each package, but first we explain the process of obtaining the calibration data.

## Recording Data

First, set the parameters of `capture.launch` to:
```
width=1280, height=720, frequency=1Hz, split=True, display=True
```

Next, launch the capture process and record the data with [`rosbag`](http://wiki.ros.org/rosbag/Commandline), e.g. 100 images:
```
roslaunch ricoh_camera capture.launch
rosbag record --bz2 --limit=100 /cam_1/image_front_raw
rosbag record --bz2 --limit=100 /cam_1/image_back_raw
```

Finally, extract the images from the bags with:
```
rosrun image_view image_saver image:=/cam_1/image_back_raw _filename_format:="back%04d.png"
rosbag play back_camera.bag
```
```
rosrun image_view image_saver image:=/cam_1/image_front_raw _filename_format:="front%04d.png"
rosbag play front_camera.bag
```

## CamOdoCal

We use a [Docker container](https://github.com/jacobs-robotics/docker-camodocal), with requisites:
* [Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/) >= 1.12
* [nvidia-docker2](https://github.com/nvidia/nvidia-docker/wiki/Installation-(version-2.0)) (Note that you need NVIDIA drivers)

After cloning the [repository](https://github.com/jacobs-robotics/docker-camodocal), you only need to run the command (UNIX systems):
```
./docker_helper.sh build
```

## Kalibr
