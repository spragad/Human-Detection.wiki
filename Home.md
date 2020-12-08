Welcome to the Human-Detection wiki!

Human detection is an important task in the surveillance & CCTV business.
This code [here](https://github.com/spragad/Human-Detection/blob/main/Human%20Detect%20Yolo.py) is a simple code in python which uses OpenCV and Yolov3 to detect humans in the given frame. 
Thanks to Yolov3.
Yolov3 is a model trained on the COCO dataset.
Yolov3 files can be downloaded from its own [website](https://pjreddie.com/darknet/yolo/). 

Steps:
First, we need to import the required packages.
Read the desired image.
Create a list of objects that are trained in YOLOv3 using coco.names [file](https://github.com/pjreddie/darknet/blob/master/data/coco.names).
Read the pre-trained model i.e. the weights and config downloaded form its [website](https://pjreddie.com/darknet/yolo/).
Set the input to the image that is read before.
Run the image though the model to get the prediction.
Check if it is a person.
Draw the bounding boxes around the human predicted.
Display the result.
________________________________________________________________________________________________________________________________________________________
