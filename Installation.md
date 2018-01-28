# Installation

###1. Pull the repository from github.

###2. Setup Mathematica so it knows where to find the CognitoZoo files:

 - Mathematica needs to know where to find the CognitoZoo code.
 - CognitoZoo needs to know where to find the neural net weight files.

   On my Windows 7.0 system I altered the file: "C:\\Users\\Julian\\AppData\\Roaming\\Mathematica\\Kernel\\init.m"
   and added the following lines:

            (* CognitoZoo additions *)
            $Path=AppendTo[$Path,"C:\\users\\julian\\My Documents\\github\\CognitoZoo"];

   On my MacBook Air I altered the file "/Users/julian/Library/Mathematica/Kernel/init.m" and added:

            (* CognitoZoo additions *)
            $Path=AppendTo[$Path,"/users/julian/CognitoZoo"];

You should alter this to the location where you pulled the repository. If this is installed successfully you should see your folder in the $Path variable when you next restart Mathematica.

Each of the 4 models implemented needs a weight file to initialise the neural network:

These models can be found in the following folder:
https://drive.google.com/drive/folders/0Bzhe0pgVZtNUVGJJak1GWDQ3S1U?usp=sharing

Please note, while all source code for CognitoZoo is subject to the MIT license attached to the
CognitoZoo project, the neural net weights are the ownership of the respective creators. Please see the
relevant source code file for each project for details.

These are the neural net weight files for each respective project:

AlexNet: alexnet.hdf, alexnet_names.json

FaceNet: FaceNet.wlnet, GenderNet.wlnet

Yolo: TinyYolov2.wlnet

SSD: SSDVGG300.wlnet


These weight files should be saved into a subfolder named "CZModels" searched by $PATH, e.g. your home directory, so
for me: "c:\users\julian\CZModels"
