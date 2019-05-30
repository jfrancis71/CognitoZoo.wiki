SSD example:

    <<CZDetectObjects.m
    CZHighlightObjects[img, Method->"SSDVGG300Pascal"]

![output](https://github.com/jfrancis71/CognitoZoo/blob/master/doc/images/ssd.jpg)

The CZDetectObjects function implements the SSDVGG300 object detector.

The detector recognises the following object classes:
"aeroplane","bicycle","bird","boat","bottle","bus","car","cat","chair","cow","diningtable","dog","horse","motorbike","person","pottedplant","sheep","sofa","train","tvmonitor"

YouTube link to movie demo: (https://www.youtube.com/watch?v=3HXC7qOldp8)

Reference:
      
Used the following CAFFE reference model: Wei Liu (https://github.com/weiliu89/caffe/tree/ssd)

The neural network weights are derived from the above implementation and are copyright of the respective owner:
https://github.com/weiliu89/caffe/blob/ssd/LICENSE

Citation:

SSD VGG 300 is based on the following paper:
   https://arxiv.org/abs/1512.02325

   Title: SSD: Single Shot MultiBox Detector
   Authors: Wei Liu, Dragomir Anguelov, Dumitru Erhan, Christian Szegedy, Scott Reed,
   Cheng-Yang Fu, Alexander C. Berg