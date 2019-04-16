## **The Project**
>Y.O.D.A. (Yoda Object Detector and Avoider) is a robot able to **follow colorful object** and **avoid obstacles** while moving.
>Our teamwork started with the help of the  **IIT (_Italian Institute of Technology_)**, in fact we used parts of their 
remote-controlled rover and example programs to build an **improved version** of them with other sensors like **lidar** and a **camera**.

## **Aims of the Project**
>The aims of the project are:
    * learn how to use [Lidar's library](https://rplidar.readthedocs.io/en/latest/) with python;
    * learn how to use [OpenCV library](https://opencv.org/);
So we thought of creating a robot that use these technologies.

## **The Team**
> Our team is composed of four people:
* **Francesco Giraudo** - [FrancescoGiraud0](https://github.com/FrancescoGiraud0)
* **Matteo Allemandi** - [MatteoAllemandi](https://github.com/MatteoAllemandi)
* **Nicolò Guerra** - [NikoWar](https://github.com/NikoWar)
* **Gabriele Parola** - [GoshuSan](https://github.com/GoshuSan)

## **Technologies**
>We used a programmable board, **Arduino**, to control **motors**.

![Arduino](https://github.com/FrancescoGiraud0/Yoda/blob/master/Wiki/img/Arduino.jpg)

>The robot can detect obstacle around itself (and avoid them) thanks to a [RPLidar A2](http://www.slamtec.com/en/Lidar/A2).

<img src="https://github.com/FrancescoGiraud0/Yoda/blob/master/Wiki/img/lidar.png" width=250 height=200></img>

>The "brain" of the robot is a **Raspberry Pi model 3B**, it collects data from lidar, processes frames from the camera and send instructions to Arduino.

![Raspberry Pi](https://github.com/FrancescoGiraud0/Yoda/blob/master/Wiki/img/rasp.jpg)

>To recognize color and analyze camera's frame we used "OpenCV", a software library  mainly aimed at real-time computer vision.

![YODA](https://github.com/FrancescoGiraud0/Yoda/blob/master/Wiki/img/logoOpencv.png)

## **The Developement of the Project**
>Firs of all, we **brainstormed** with our professors and some IIT members, to choose the **best ideas**, then we created two programs for the robot, one just to avoid obstacle with Lidar and one just to follow a colored object.     
>Once working, we have merged everything in the robot and **optimized programs** so that they could **work together** as best as they could.

>This is the **result**:
![YODA](https://github.com/FrancescoGiraud0/Yoda/blob/master/Wiki/img/yodaPhoto.png)

## **What have we Learned?**
>We have learned to **work as a team**, in fact we helped each other in all the phases of this project; we also acquired new **skills** in the computer science field, in fact we programmed using an **high level programming language** that we never used before: **Python**.

## **F.A.Q**

#### _How could your robot help society?_
> As we said before, we thought it could be useful to map area, whether buildings or other environments, perhaps following pre-established paths, delimited by a color that will be tracked and followed by the robot.

#### _How are you going to improve the robot?_
>Well, for the moment the robot can change direction not so fluently, in fact the most probable change that we’ll cause is a better set of motors and a most elaborated code version to control them.

#### _Is an advanced knowledge of the Python language needed?_
>Yes, it is necessary to know quite well Python and also the main library that we used (OpenCV); moreover, Arduino is used to control motors, so it is necessary to know also the language of Arduino.

#### _Which was the most difficult part of the project?_
>We all agree on saying that the most difficult part was the final one, where we combined all the components and perfected them to make them work to the best.