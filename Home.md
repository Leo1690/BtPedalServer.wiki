# BtPedal
BtPedal is an Android app and a python script for Linux PC that allows you to read the motion of your legs and use the information in real time to interact with video-games.

<img src="https://github.com/Leo1690/BtPedalClient/blob/master/wiki_images/BtPedal2.jpeg" alt="drawing" height="300"/>
<img src="https://github.com/Leo1690/BtPedalClient/blob/master/wiki_images/BtPedal1.jpeg" alt="drawing" height="300"/>

Fig.1 BtPedal test (video: https://www.youtube.com/watch?v=eBnzK2xKnCE)

## BtPedalServer

https://github.com/Leo1690/BtPedalServer

It is an android app that calculates the linear acceleration of your leg and it sends the information via Bluetooth.

![](https://github.com/Leo1690/BtPedalClient/blob/master/wiki_images/androidScreen.png)

Fig.2 Android Screen

## BtPedalClient

https://github.com/Leo1690/BtPedalClient

It is a python app that runs over linux computers. The app receives the acceleration from the Android phone and then it emulates pressing a keyboard button if the acceleration is above a threshold.

![](https://github.com/Leo1690/BtPedalClient/blob/master/wiki_images/pythonScreen.png)

Fig.3 Python App