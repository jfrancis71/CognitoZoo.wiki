Yolo example:

    <<CZYolo.m
    HighlightImage[img, CZDisplayObject /@ CZDetectObjects[img]]

![output](https://github.com/jfrancis71/CognitoZoo/blob/master/doc/images/yolo.jpg)

The CZDetectObjects function implements the Yolo object detector, specifically it is the tiny Yolo network.

tinyYolo recognises the following object classes:
"aeroplane","bicycle","bird","boat","bottle","bus","car","cat","chair","cow","diningtable","dog","horse","motorbike","person","pottedplant","sheep","sofa","train","tvmonitor"

    HighlightImage[img, CZDisplayObject /@ CZDetectObjects[img]]

![output](https://github.com/jfrancis71/CognitoZoo/blob/master/doc/images/dogonbeach.jpg)


Youtube video demo: (https://www.youtube.com/watch?v=ioM0YPg0yUo)

Reference:
      
Model was originally from Darknet, Joseph Redmon:
https://pjreddie.com/darknet/yolo/

Citation:

      @misc{darknet13,
      author =   {Joseph Redmon},
      title =    {Darknet: Open Source Neural Networks in C},
      howpublished = {\url{http://pjreddie.com/darknet/}},
      year = {2013--2016}
      }