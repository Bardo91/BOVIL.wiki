### UNDERCONSTRUCTION

![BOVIL_ICON](http://2.bp.blogspot.com/-xpVxavmEej8/UwSRI4YHoSI/AAAAAAAAADo/OabA0P8Ck-A/s1600/BOVIL.png)
# BOViL
## What's BOViL?
BOViL (or Bardo's Open Vision Library) is a completely free library developed in The High-school of Engineering of Seville inside the "Group of Robotics, Vision and Control" (grvc).
The library is almost cross-platform, and contains several algorithms coded by different interns and teachers. Most of algorithm where designed for a focused use, but can be modified for any other objective.

WHY BARDO???
Wow... That's a long story, but basically, Bardo is not due to "Middle Ages Singers", it's for the character Bardo of the Tolkien's book "The hobbit". That the reason of the bow :)

# FAQ
[Frequenty Asked Questions](https://github.com/Bardo91/BOVIL/wiki/FAQ)

# Tutorials

# Summarize
## Core
* Basic Types:
      * Basic Types.
      * Colors.
      * Color Cluster Space.
* Comm
      * Socket
      * SocketTCP
      * SocketUDP
      * ClientSocketTCP
      * ServerSocketTCP
      * ClientSocketUDP
      * ServerSocketUDP
      * ServerMultiThreadTCP
      * AuxiliarServerThread
* Math:
      * Geometrics:
                * Subspace
      * [Matrix](https://github.com/Bardo91/BOVIL/wiki/Matrix-implementation)
* Image:
      * ImageFile.
      * ImageFactory.
* Time.

## Algorithms
* Segmentation:
      * Color Clusting: This algorithm is based on simplifying the image by the approximation of every pixel color to a quite number of clusters of color.
* State estimators:
      * ExtendedKalmanFilter: This is a generic class for implementing an Extended Kalman Filter. The usually use of this class is to create a child class that inherite from it and only is needed to overrite the functions that update the jacobians of the system equation and observator equation.
      * [GroundTrackingEKF](https://github.com/Bardo91/BOVIL/wiki/GroundTrackingEKF-class): This class inherite from ExtendedKalmanFilter class. Is prepared to track one target that can only translate close to the ground with the information given by one camera.
      * [StereoTrackingEKF](https://github.com/Bardo91/BOVIL/wiki/StereoTrackingEKF-class): This class inherite from ExtendedKalmanFilter class. Is prepared to track one target with the information given by two non-parallel cameras.
