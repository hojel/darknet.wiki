### ILSVRC2012

#### training set

Make train.txt that contains absolute path of all jpeg files.  
Their class names should be in the path. Organizing in directories with class names is good.

#### validation set

Make valid.txt that contains absolute path of all jpeg files.  
If you want all images in one folder, you should follow direction in [here](http://pjreddie.com/darknet/imagenet/).

#### Run

__train__
```Shell
./darknet classifier train cfg/ilsvrc2012.dataset cfg/darknet.train.cfg
``` 

__train from pretrained model__
```Shell
./darknet partial cfg/darknet.cfg darknet.weights darknet.conv.weights 14   # cut off net 14 & above and reset counter
./darknet classifier train cfg/ilsvrc2012.dataset cfg/darknet.pt.cfg darknet.conv.weights
``` 
learning rate should be small in this case

__test__
```Shell
./darknet classifier predict cfg/ilsvrc2012.dataset cfg/darknet.cfg darknet.weights data/eagle.jpg
``` 

## Code

* darknet.c - main
* classifier.c - app: image classifier
* yolo.c - app: object detection* data.c - 
* detection_layer.c - loss for yolov1
* region_layer.c - loss for yolov2
* data.c - io
* image.c - image reader. scale to [0..1]
* parser.c - cfg, weights file parser
* blas.c - operation in cpu
* gemm.c - matrix multiplication