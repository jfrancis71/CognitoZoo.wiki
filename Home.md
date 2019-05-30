Welcome to the CognitoZoo wiki!

We have 6 Mathematica models currently implemented. They use the new Mathematica Machine learning functionality implemented in version 12.

These models have been implemented in other languages, but are ported to the Mathematica platform for the benefit of Mathematica users.

* [Face Detection](https://github.com/jfrancis71/CognitoZoo/wiki/Face%20Detection)

* [Yolo](https://github.com/jfrancis71/CognitoZoo/wiki/Yolo)

We have a range of converted neural net models:
"MobileNet", "SSDVGG512COCO", "RetinaNet", "SSDVGG300Pascal", "SSDVGG512Pascal"

The first 3 are COCO models, the last two are Pascal/VOC models.

Usage:

<<CZDetectObjects.m

CZHighlightObjects[ image ]      ( to display annotated image )

or
CZDetectObjects[ image ]

Use the Method option to select model to use (MobileNet is the default)
