## January 6, 2019

Today my dad and I talked about the projects and what materials we need. We hooked the
Raspberry pi up to the monitor, the mouse, and the keyboard. We ordered the camera which includes a infrared LED for taking photographs in the dark. I started to take pictures to train the model (darknet). 

## January 7, 2019

today my dad set up a git hub repo to collaborate with Kai and Griffin. 
(still waiting for camera.) 
learning about twilleo

## _January 8, 2019 - from Wade's dad_
_Note from Wade's dad, Aaryn Olsson: Yesterday I created this github project and added Wade, Griffin, and Kai as collaborators. Today I organized the github project with directories for source code and imagery and started a Wiki to help the young engineers organize their documentation. On Saturday, Jan 5, I ordered a Raspberry Pi 3+ on order with a Night Vision camera from Amazon so we expect that to arrive today. I used the Pi Wade had played with previously for another project so the team will get to work with a brand new Pi with no software installed or hardware configured._

![](https://github.com/wadeolsson/pews/raw/master/media/project_photos/amazon_pi_order.png) 

_My contributions can be viewed through the Wiki page history and/or github commit logs._

## January 8, 2019 (wade)
got camera + pi.

![](https://github.com/wadeolsson/pews/raw/master/media/project_photos/new_pi.png)

## january 13, (first meeting, 3 hours long.)
installed and tested camera. installed NOOBS on pi and did research on neural networks. watched yolo which stands for (you only look once) video.yolo is a neural network (which I've already told you about.)it identifies objects from photos.yolo is not perfect, yolo can have errors (like it says there is a bobcat but it isn't there or the exact opposite, which is when it says their is one but their isn't one.

## January 22, 2019
got infra red camera installed. "$%@V^&*$%!" its not working. "FINNALY" got the second camera working, got a picture (I made it look scary.) 
![](pews/media/project_photos/first-ir-cam-test.jpg)

## January 25, 2019
we (dad and I) downloaded yolo image detection program, tested a bunch of images, including making a drawing of a person. Predictions took about 25 seconds. That's good. Maybe not fast enough for predators. For all I know, the bobcat might eat the chickens before we can get to it. 
![](pews/media/test_images/wade-predictions.jpg)
followed https://pjreddie.com/darknet/yolo/ but we had a Segmentation Fault. We had to figure out how to fix the segmentation fault. We went to this forum where someone found another repo for yolo where the segmentation was fixed. https://github.com/AlexeyAB/darknet
