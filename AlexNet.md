
The CongitoZoo AlexNet.m package implements the classic AlexNet network.

The functionality is similar to the Mathematica built-in function ImageIdentify[]. The AlexNet package is really of interest to people who want to see how the network works.

Alex net example:

    bus = Import["/Users/julian/Google Drive/Personal/Pictures/Vision \Experiments/IMG_3588.JPG"]

![output](https://github.com/jfrancis71/CognitoZoo/blob/master/doc/images/IMG_3588.jpg)

    <<CZAlexNet.m
    CZImageIdentify[bus]

"trolleybus, trolley coach, trackless trolley"

Reference:

ImageNet Classification with Deep Convolutional Neural Networks,

Alex Krizhevsky, Ilya Sutskever, Geoffrey E. Hinton, 2012

(https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf)
