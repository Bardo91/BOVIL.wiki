### UNDERCONSTRUCTION

![BOVIL_ICON](http://2.bp.blogspot.com/-xpVxavmEej8/UwSRI4YHoSI/AAAAAAAAADo/OabA0P8Ck-A/s1600/BOVIL.png)
# BOViL
## What's BOViL?
BOViL (or Bardo's Open Vision Library) is a completely free library developed in Seville's Faculty of Engineering inside the ["Group of Robotics, Vision and Control"](http://grvc.us.es/en/).
The library is almost cross-platform, and contains several algorithms coded by different interns and teachers. Most of algorithm where designed for a focused use, but can be modified for any other objective.

WHY BARDO???
Wow... That's a long story, but basically, Bardo is not due to "Middle Ages Singers", it's for the character Bardo of the Tolkien's book "The hobbit". That the reason of the bow :)

# FAQ
* [Frequenty Asked Questions](https://github.com/Bardo91/BOVIL/wiki/FAQ)
* [OpenCL](https://github.com/Bardo91/BOVIL/wiki/OpenCL)

# Tutorials
* [Setting up BOViL](https://github.com/Bardo91/BOVIL/wiki/Setting-up-BOViL)

## API

http://bardo91.github.io/BOVIL/

## Core
* [Communications](https://github.com/Bardo91/BOVIL/wiki/Communications)
* Time:
* Types:
      * Core types:
      * File types:

## Algorithms
* Segmentation:
      * [Color Cluster Segmentation](https://github.com/Bardo91/BOVIL/wiki/Colot-Cluster-Segmentation): 
* State estimators:
      * ExtendedKalmanFilter: This is a generic class for implementing an Extended Kalman Filter. The usually use of this class is to create a child class that inherite from it and only is needed to overrite the functions that update the jacobians of the system equation and observator equation.
      * Particle Filter: Template to implement particle filters.
      * GMMEM: Gaussian Mixture Model - Expectation Maximization algorithm implementation
      * Unscented KalmanFilter: Abstract class for implemented unscented kalman filters.
      * [GroundTrackingEKF](https://github.com/Bardo91/BOVIL/wiki/GroundTrackingEKF-class): This class inherite from ExtendedKalmanFilter class. Is prepared to track one target that can only translate close to the ground with the information given by one camera.
      * [StereoTrackingEKF](https://github.com/Bardo91/BOVIL/wiki/StereoTrackingEKF-class): This class inherite from ExtendedKalmanFilter class. Is prepared to track one target with the information given by two non-parallel cameras.