### Build the Docker image
```
docker build -t ricoh_camera .
```
### Run tests with Docker
Allow Docker container to access the display with:
```
xhost +
```

Capture of fisheye images:
```
docker run --rm -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix \
  --device=/dev/video0:/dev/video0 ricoh_camera \
  roslaunch ricoh_camera capture.launch
```

Equirectangular projection:
```
docker run --rm -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix \
  --device=/dev/video0:/dev/video0 ricoh_camera \
  roslaunch ricoh_camera test_eqrect_python_live.launch
```

Note: if necessary, change the camera device number to the value used in your host. For example, if your camera is located in `/dev/video2` then use `--device=/dev/video2:/dev/video0`.