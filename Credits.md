The Mathematica code in this repository is subject to the following license: https://github.com/jfrancis71/CognitoZoo/License

The weights within the neural net models used by CZDetectObject.m are the copyright of the respective owners.

Details as follows:

## SSDVGG512COCONet

   See model reference: COCO models trainval35K SSD512* 

   Copyright and license details: https://github.com/weiliu89/caffe/blob/ssd/LICENSE

## SSDVGG300PascalNet

   See model reference: Pascal VOC 07++12+COCO SSD512
   Copyright and license details: https://github.com/weiliu89/caffe/blob/ssd/LICENSE


## SSDVGG512PascalNet

   See model reference: Pascal VOC 07++12+COCO SSD512
   Copyright and license details: https://github.com/weiliu89/caffe/blob/ssd/LICENSE


## TinyYolo

   The code is based on the tiny YOLO model from Darknet, Joseph Redmon:
      https://pjreddie.com/darknet/yolo/

      Citation:
      @misc{darknet13,
      author =   {Joseph Redmon},
      title =    {Darknet: Open Source Neural Networks in C},
      howpublished = {\url{http://pjreddie.com/darknet/}},
      year = {2013--2016}
      }

## Yolo9000

@article{yolov3, 
  title={YOLOv3: An Incremental Improvement},
  author={Redmon, Joseph and Farhadi, Ali},
  journal = {arXiv},
  year={2018}
}

## RetinaNet

Facebook Detectron model: R-101-FPN LRN 2
https: https://github.com/facebookresearch/Detectron/blob/master/MODEL_ZOO.md

@misc{Detectron2018,
  author =       {Ross Girshick and Ilija Radosavovic and Georgia Gkioxari and
                  Piotr Doll\'{a}r and Kaiming He},
  title =        {Detectron},
  howpublished = {\url{https://github.com/facebookresearch/detectron}},
  year =         {2018}

## MobileNet

   Tensorflow Detection Model Zoo was the reference model for this Mathematica implementation:
      https://https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/detection_model_zoo.md (Downloaded 06/11/2018)
   and uses weights from ssd_mobilenet_v2_coco_2018_03_29 (Downloaded 06/11/2018)

   SSD MobileNet 300 is based on the following paper:
   https://https://arxiv.org/pdf/1801.04381.pdf
   Title: MobileNetV2: Inverted Residuals and Linear Bottlenecks
   Authors: Mark Sandler Andrew Howard Menglong Zhu Andrey Zhmoginov Liang-Chieh Chen
   Year: 2018
