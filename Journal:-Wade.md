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
got infra red camera installed. "$%@V^&*$%!,#%$%$$$$$#^%!!!!!!" its not working. "FINNALY" got the second camera working, got a picture (I made it look scary.) 
![](pews/media/project_photos/first-ir-cam-test.jpg)

## January 25, 2019
we (dad and I) downloaded yolo image detection program, tested a bunch of images, including making a drawing of a person. Predictions took about 25 seconds. That's good. Maybe not fast enough for predators. For all I know, the bobcat might eat the chickens before we can get to it. 
![](pews/media/test_images/wade-predictions.jpg)
followed https://pjreddie.com/darknet/yolo/ but we had a Segmentation Fault. We had to figure out how to fix the segmentation fault. We went to this forum where someone found another repo for yolo where the segmentation was fixed. https://github.com/AlexeyAB/darknet

## February 2, 2019
Griffin and I downloaded a bunch of infra red images of coyotes, bobcats, bears, mountain loins, raccoons and chickens. We downloaded these infrared pictures because we need to train the model on infrared images. So we started downloading infrared pictures and typing the names of what they are in little boxes. The model needs to know where in the image an animal is. So like this is a deer. And it looks at a bunch of deers. so when someone tests the image the model recognizes it and annotates it as a deer. We'll probably finish the annotation by next week. We need to do probably like over 100. Here is the program we used to annotate the images.

![](pews/media/project_photos/rectlabel_screenshot.png)
      
To finish this project we need to:
- finish annotations
- train the model
- build a weather protected box for the pi and camera
- figure out how to send text messages
- write a program that keeps taking pictures and running the model

## February 3, 2019
Got touch screen display and started playing around with it. Thats so we can see what the camera is taking a picture of (note to self: do not take a picture of touch screen. otherwise the infrared will reflect off the screen and take a picture of itself. but that's what the camera sees so it's a little bit confusing).

## February 25, 2019
finished annotations, training the model, (we couldn't build a weather protected box for the pi and camera) we have figure out how to send text messages and we still have to write a program that keeps taking pictures and running the model. 8 days ago we had a meeting and we planed out our poster board and what we were going to use.me and my dad (last night) put all the annotations in one file so it could be trained, its actually training right now (9:02p.m.) and is at 4.884689 average loss.

# March 1, 2019
we found out how to send an sms and started programming the model. we sent an sms with a picture in it with twilio. twilio is api for sending messages. 

# March 3, 2019
the model has bin training for days. We are up to 2197 iterations. It is best if we have 1000 iterations for each class and we have 12 classes. 12,000 iterations is ideal but we have to finish now. 

Imgur API: https://apidocs.imgur.com, Key: 327e9a6fd44ce72
