# StereoTrackingEKF class
### Camera's model

In order to use this implementation of EKF to track objects with a couple of cameras, firstly you need to understand the assumptions that we take.

This picture describe the model of the camera acquisition and its parameters (for each camera):
![Camerra's model & Parameters](https://camo.githubusercontent.com/b44542f96d8cee9e467aaacb53f949aa03c75054/687474703a2f2f696d616765736861636b2e636f6d2f612f696d673833352f313538342f38616d752e706e67)


That means that if your camera has another pixel's origin or another orientation of the edges, a conversion is needed.

// 666 TODO: