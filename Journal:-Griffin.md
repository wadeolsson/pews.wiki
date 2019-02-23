# Griffin's journal
## 1-13-19

Today we met and discussed how to use Github and the wiki.

Wade,kai,and griffin’s science project




Question: How can we make a robot using a raspberry pi that protects pets like chickens,by face registering if there is a predator around the pet?




Hypothesis: Our robot will protect pets if goes as planned




Sources: Raspberry Pi — Teach, Learn, and Make with Raspberry Pi, 
	https://projects.raspberrypi.org/en/projects?hardware%5B%5D=pi-camera, https://opensource.com/resources/raspberry-pi, https://www.raspberrypi.org/help/, https://www.raspberrypi.org/documentation/hardware/



Hypothesis answer: 




Title: How can you help to protect your pets



Research: 

Background research: 


Things I learned: 
                                                                                                                                                          Tips: foods are Egg,berries,porridge,leafy greens,other veggies,herbs and pumpkin’s


Variables:



Materials: Raspberry Pi, infrared camera (that is compatible with the Raspberry Pi), 




Procedure: 


## Feb 10, 2019

Today we talked about the definition of neural networks and got more photos.
![](https://github.com/wadeolsson/pews/blob/master/media/project_photos/download.jpeg?raw=true)

![](https://github.com/wadeolsson/pews/blob/master/media/project_photos/Small_Dog_Big_Bite.jpg?raw=true)

## Feb 17, 2019

Today we planned our project board and printed pictures. 

## Feb 23, 2019
# YOLO Neural Network Architecture

## High Level Overview
YOLO stands for **Y**ou **O**nly **L**ook **O**nce. It is a open-source software for real-time object detection. Essentially, you train a computer to recognize and identify objects when a camera take a video or picture. 

## YOLO V2 Video

[![](https://github.com/wadeolsson/pews/blob/master/media/project_photos/yolov2.png?raw=true)](https://youtu.be/VOC3huqHrss) ^ click the video image above to see YOLO in action ^
## Limitations of YOLO:

YOLO has very few limitations, one of them is that it can sometimes be very unsure about what one thing is, but that usually is based of of which YOLO software you are using. Such as: YOLOv1, YOLOv2, or YOLOv3. Usually YOLOv3 works the best though.

## YOLOv3 Research:


According to [Manish Chablani](https://towardsdatascience.com/yolo-you-only-look-once-real-time-object-detection-explained-492dc9230006), "Compared to other region proposal classification networks (fast RCNN) which will perform detection on various region proposals and thus end up performing prediction multiple times for various regions in an image, Yolo architecture is more like FCNN (**F**ully **C**onvolutional **N**eural **N**etwork) and passes the image (nxn) once through the FCNN and output is (mxm) prediction."

This the architecture is splitting the input image in mxm grid and for each grid production 2 bounding boxes and class probabilities for those bounding boxes. Take note that bounding box is more likely to be larger than the grid itself. From paper:

We reframe object detection as a single regression problem, right from image pixels to bounding box coordinates and class probabilities.

