This page provides an overview of the evaluated frameworks for the face recognition process.

## Overall Process
I used the following processing steps and frameworks for face recognition:

|Step|Face Detection|Pose Prediction|Face Encoding|Face Classification|
|---|---|---|---|---|
|Target|Find face locations in pictures|Align faces and crop|Generate 128byte encodings of face|Compare to other faces and classify|
|Lib|MTCNN Detector (Tensorflow)|Dlib Pose Predictor (C)|Dlib CNN Face Recognition (C)|KNN Classifier (scikit)|

## Face Detection
Frameworks to find faces in pictures.
I chose the MTCNN (david sandberg Tensorflow implementation) due to its performance and low resource demand.

|FW name|Implementation|Evaluation (FPS on Intel i5)|
|---|---|---|
|[Dlib HOG](http://dlib.net/face_detector.py.html)|History of Gradients detector implementation in C++.|Fast detector. Can only handle frontal faces. Difficulties with blurry faces 4 FPS|
|[Dlib CNN](http://dlib.net/cnn_face_detector.py.html)|Convolutional NN implementation (C++) of face detector|Excellent face detector, but unbelievably slow. (Made for GPU acceleration). 0.3 FPS|
|[OpenCV CNN](https://github.com/opencv/opencv/tree/master/samples/dnn/face_detector)|CNN Single Shot Detector implementation|Faster than Dlib HOG but worse performance. 14 FPS|
|[MTCNN](https://github.com/davidsandberg/facenet/blob/master/src/align/detect_face.py)|Multi Task CNN. 3 Cascaded deep CNN. Tensorflow implementation.| Does face detection and pose prediction simultaneously. Resource requirements similar to HOG, very good performance (detects as small as 20x20 faces) 3 FPS|


## Face Recognition
Frameworks to perform face enconding
I chose the Dlib ResNet implementation.

|Name|Implementation|Trained|Performance (on LFW data)|
|---|---|---|---|
|[OpenFace](https://github.com/cmusatyalab/openface)|Torch (LUA)|NN4 architecture from FaceNet paper 500k Images|0.9292 (but bad experience)|
|[Dlib](http://dlib.net/face_recognition.py.html)|C++ ResNet architecture (29 conv. layers)|3 Mio images, 7k identities (VGG, Facescrub)|0.9938|
|[FaceNet](https://github.com/davidsandberg/facenet) (DavidSandberg)|Tensorflow (Python) ResNet/Inception architecture|With VGG Face 2 dataset (3.3 Mio, 9k classes)|0.9956 |
|[VGG FaceDetector](http://www.robots.ox.ac.uk/~vgg/software/vgg_face/)|Matlab, Torch, Cafe CNN ResNet architecture.|VGG Face 2 dataset|0.9913|


