# Calibration
For the calibration of the fish-eye cameras we are going to use the Unified Projection Model  ([C. Mei, and P. Rives, _Single View Point Omnidirectional Camera Calibration from Planar Grids_, ICRA 2007](https://ieeexplore.ieee.org/document/4209702)).

There are two software packages available for fish-eye camera calibration:
* [CamOdoCal](https://github.com/hengli/camodocal)
* [Kalibr](https://github.com/ethz-asl/kalibr)

The steps of the calibration process are presented below for each package.

## CamOdoCal

We use a [Docker container](https://github.com/jacobs-robotics/docker-camodocal), with requisites:
* [Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/) >= 1.12
* [nvidia-docker2](https://github.com/nvidia/nvidia-docker/wiki/Installation-(version-2.0)) (Note that you need NVIDIA drivers)


## Kalibr
