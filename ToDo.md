Alter YOLO to use the newer tiny YOLO weights from Darknet.

Downloaded the weight file: https://pjreddie.com/media/files/tiny-yolo-voc.weights dated 27 Nov 2016.
Using the config file: cfg/tiny-yolo-voc.cfg, last changed March 27 2017.
cfg/voc.data last changed 04 Jan 2017.
My build downloaded from github 03 May 2017.


Test command line:
./darknet detector test cfg/voc.data cfg/tiny-yolo-voc.cfg ../tiny-yolo-voc.weights ../../Google\ Drive/Personal/Pictures/Iphone\ Pictures/20160104/IMG_0833.JPG