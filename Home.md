Welcome to the CognitoZoo wiki!

Alex net example:

    bus = Import["/Users/julian/Google Drive/Personal/Pictures/Vision \Experiments/IMG_3588.JPG"]

![output](https://github.com/jfrancis71/CognitoZoo/blob/master/doc/images/IMG_3588.jpg)

CZImageIdentify[bus]

"trolleybus, trolley coach, trackless trolley"

Yolo example:

    HighlightImage[img, CZDisplayObject /@ CZDetectObjects[img]]

![output](https://github.com/jfrancis71/CognitoZoo/blob/master/doc/images/yolo.jpg)
