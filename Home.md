Welcome to the srnn-activity-anticipation wiki!
# srnn-activity-anticipation
# Overview
* Summary

* Dependencies

* Quickstart

* Video

* FAQ
# Summary
This is the package for human activities anticipation with S-RNN(Structural-Recurrent Neural Networks).It is a generic and principled approach for combining high-level spatio-temporal graphs with sequence modeling success of RNNs. With more information, please see https://arxiv.org/pdf/1511.05298.pdf
# Quickstart
## Dependencies

ubuntu16.04

Ros-Kinetic

theano >= 0.6

python2.7

numpy >= 1.9

matplotlib
## Neural Models (https://github.com/asheshjain399/NeuralModels)
You need to create a virtual environment 'srnn' with conda. Then install the dependencies(theano, python2.7, numpy and matplotlib) and activate the srnn environment. Afer that you need to '$ pip install rosinstall' and clone the Neural Models. Checkout to srnn and run '$ python setup.py develop'.
## Download the CAD-120 dataset according to http://pr.cs.cornell.edu/humanactivities/data.php
## Create the ROS workspace and clone my codes
mkdir -p rnn/src && cd rnn
catkin_make
source devel/setup.bash
## Run the codes:
First of all, you need to run the readData.py and generate the grount_truth_test_data file.

rosrun rnn readData.py

Secondly, run the activity-rnn-full-model.py to train models and generate checkpoints files. With GPU it will works faster.

rosrun rnn activity-rnn-full-model.py

Then, run the activity_prediction_sharedrnn.py and generate the anticipation files and test files about human and objects.

rosrun rnn activity_prediction_sharedrnn.py

Finally, run the picking_objects.py and rviz to visualize how does it work in detection and anticipation.

rosrun rnn picking_objects.py
# Video
https://www.youtube.com/embed/6UCVRUlNIb8
# FAQ
Where are the folds(fold1,fold2,fold3,fold4) coming from according to the codes?

  After downloading the CAD-120 dataset you need to cd to 'segements_svm_format' and run 'ls | tr -d '.txt' | split -l 32 - fold', which will generate 4 files. You need to rename these files.


