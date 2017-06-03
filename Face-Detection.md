Face Detection

    <<CZFaceDetection.m
    me = Import["/Users/julian/Google Drive/Personal/Pictures/Julian - New Heaven Dive Shop Feb 2010/IMG_2918.jpg"];

    HighlightImage[me, Rectangle @@@ CZDetectFaces[me]]

![output](https://github.com/jfrancis71/CognitoZoo/blob/master/doc/images/me.jpg)

The face detector design came from a previous project CognitoNet (now retired).

In the original CognitoNet project, the face database used for training came from the FaceScrub dataset.

Reference:

   http: http://vintage.winklerbros.net/facescrub.html
   H.-W. Ng, S. Winkler.
   A data-driven approach to cleaning large face datasets.
   Proc. IEEE International Conference on Image Processing (ICIP), Paris, France, Oct. 27-30, 2014.