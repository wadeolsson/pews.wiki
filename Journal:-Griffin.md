# Griffin's journal
## 1-13-19

Today we met and discussed how to use Github and the wiki.

Wade, Kai, and Griffin’s science project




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
### YOLO Neural Network Architecture

#### High Level Overview
YOLO stands for **Y**ou **O**nly **L**ook **O**nce. It is a open-source software for real-time object detection. Essentially, you train a computer to recognize and identify objects when a camera takes a video or picture. 

#### YOLO V2 Video

[![](https://github.com/wadeolsson/pews/blob/master/media/project_photos/yolov2.png?raw=true)](https://youtu.be/VOC3huqHrss) ^ click the video image above to see YOLO in action ^
## Limitations of YOLO:

YOLO has very few limitations, one of them is that it can sometimes be very unsure about what one thing is, but that usually is based off of which YOLO software you are using. Such as: YOLOv1, YOLOv2, or YOLOv3. Usually YOLOv3 works the best though.

#### Neural Networks:
In order to understand how YOLO works, we need to have an understanding of neural networks. Neural networks have three layers: input, hidden, and output. In our project, the input will be an image taken by an infrared camera. The output will be what YOLO has determined one of the things in the image to be. How YOLO determines that is through a series of weights, which are lines connecting the layers. The weights have numbers on them, which, when the input is put into, multiplies to produce a predicted outcome.

To identify the picture, YOLO is going to label every pixel with 0's and 1's by looking at them from left to right, top to bottom. An output has as many neurons as it has categories, so say we had ten categories,so we should have ten output neurons. Right? Well, it is correct, but why does the computer do it this way? It is because this way allows the computer to give us probabilities that it believe the image belongs to a special category. So that way you get an answer and you are able to also see the options that it thought it could have been.




