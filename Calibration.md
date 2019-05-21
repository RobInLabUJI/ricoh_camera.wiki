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
### Inatallation
We use a [Docker container](https://github.com/jacobs-robotics/docker-camodocal), with requisites:
* [Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/) >= 1.12
* [nvidia-docker2](https://github.com/nvidia/nvidia-docker/wiki/Installation-(version-2.0)) (Note that you need NVIDIA drivers)

After cloning the [repository](https://github.com/jacobs-robotics/docker-camodocal), you only need to run the command (UNIX systems):
```
./docker_helper.sh build
```
### Calibration process
Move the recorded images from the back and front cameras to the folders:
* `calibration/camodocal/back_images`
* `calibration/camodocal/front_images`

`cd` to `calibration/camodocal` and run the calibration script for each camera:
```
./camodocal_back.sh run "intrinsic_calib -w 8 -h 5 -s 0.03 \
  --camera-model mei -i /root/input_data -p back -e .png --camera-name back"
```
```
./camodocal_front.sh run "intrinsic_calib -w 8 -h 5 -s 0.03 \
  --camera-model mei -i /root/input_data -p front -e .png --camera-name front"
```

The results are stored in the `output_data` folder as:
* `back_camera_calib.yaml`
* `front_camera_calib.yaml`

## Kalibr
