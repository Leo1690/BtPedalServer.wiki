# BtPedal
BtPedal is an Android app and a python script for Linux PC that allows you read the motion of your legs and use the information in real time to interact with video-games.

![](https://github.com/Leo1690/BtPedalClient/blob/master/wiki_images/BtPedal.jpeg=250x)
![](https://github.com/Leo1690/BtPedalClient/blob/master/wiki_images/BtPedal2.jpeg=250x)

Fig.1 BtPedal test

##BtPedalServer
https://github.com/Leo1690/BtPedalServer
It is an android app that calculates the linear acceleration of your leg and it sends the information via Bluetooth.

![](https://github.com/Leo1690/BtPedalClient/blob/master/wiki_images/androidScreen.png)

Fig.2 Android Screen

##BtPedalClient
It is a python app that runs over linux computers. The app receives the acceleration from the Android phone and then it emulates pressing a keyboard button if the acceleration in above a threshold.

![](https://github.com/Leo1690/BtPedalClient/blob/master/wiki_images/pythonScreen.png)

Fig.3 Python App