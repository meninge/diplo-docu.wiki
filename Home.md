Welcome to the dauphin wiki!

## What is the project about ?

This project is part of the Embedded Systems and Software education at [Grenoble Institute of Technology](http://www.grenoble-inp.fr/welcome/), and in cooperation with [TIMA laboratory](http://tima.imag.fr/tima/en/index.html).

The goal is to design and implement a neural network on a FPGA board. The test application of our project will be [MNIST](http://yann.lecun.com/exdb/mnist/) digits recognition.

## Test application

As mentionned before, we will test our design on [MNIST](http://yann.lecun.com/exdb/mnist/) database.
It is composed of handwritten digits on 28x28 pixels images and is a reference in machine learning and image processing, with 60,000 images in training set and 10,000 in test set. It is commonly used to train and test in the field of machine learning.

FPGA test board will be a [Zedboard](http://zedboard.org/product/zedboard), which can contain up to about 200 neurons. Training has been made by an TIMA intervenant.

## Project Architecture

Our project is divided in 3 subprojects:
* [Dauphin](https://github.com/meninge/dauphin), containing all HDL files for our design and implementation on the target board.
* [Lion](https://github.com/meninge/lion), containing monitoring program for our test application on target board.
* [Moineau](https://github.com/meninge/moineau) is a C reference program to compare our results on FPGA board to 
validate the design, and compute a FPGA vs CPU speedup.
