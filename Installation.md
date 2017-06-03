# Installation

###1. Pull the repository from github.

###2. Setup Mathematica so it knows where to find the CognitoZoo files:

 - Mathematica needs to know where to find the CognitoNet code.
 - CognitoZoo needs to know where to find the neural net weight files.

   On my Windows 7.0 system I altered the file: "C:\\Users\\Julian\\AppData\\Roaming\\Mathematica\\Kernel\\init.m"
   and added the following lines:

            (* CognitoZoo additions *)
            $Path=AppendTo[$Path,"C:\\users\\julian\\My Documents\\github\\CognitoZoo"];

   On my MacBook Air I altered the file "/Users/julian/Library/Mathematica/Kernel/init.m" and added:

            (* CognitoZoo additions *)
            $Path=AppendTo[$Path,"/users/julian/CognitoZoo"];

You should alter this to the location where you pulled the repository. If this is installed successfully you should see your folder in the $Path variable when you next restart Mathematica.

Each of the 3 models implemented needs a weight file to initialise the neural network:

   AlexNet:

      class_names.json from https://drive.google.com/open?id=0Bzhe0pgVZtNUc2RVVVFNSVF0NW8
      alexnet.hdf from https://drive.google.com/open?id=0Bzhe0pgVZtNUNm1OdFFWWS1mb2c

   FaceDetection:

      You don't need to do anything. The weight files for this are small and are downloaded directly on running
      the package straight from my google sites website.

   Yolo:

       tiny-yolo-voc.weights from 
          https://pjreddie.com/media/files/tiny-yolo-voc.weights (correct as of 27 Nov 2016)
          or alternatively:
          https://drive.google.com/file/d/0Bzhe0pgVZtNUWk9TOUdOTVJxMlk/view?usp=sharing

These weight files should be saved into a folder searched by $PATH, e.g. your home directory.
