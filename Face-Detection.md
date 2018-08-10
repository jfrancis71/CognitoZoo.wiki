Face Detection

    <<CZVisiNet.m
    me = Import["/Users/julian/Google Drive/Personal/Pictures/Julian - New Heaven Dive Shop Feb 2010/IMG_2918.jpg"];

    CZHighlightFaces[me, GenderDetection->True]

![output](https://github.com/jfrancis71/CognitoZoo/blob/master/doc/images/me.jpg)

This is using the CZVisiNetVGAFaceScrubv2 neural net. It is a custom net, but draws on ideas from SSD and Yolo.

Reference:

   http: http://vintage.winklerbros.net/facescrub.html
   H.-W. Ng, S. Winkler.
   A data-driven approach to cleaning large face datasets.
   Proc. IEEE International Conference on Image Processing (ICIP), Paris, France, Oct. 27-30, 2014.