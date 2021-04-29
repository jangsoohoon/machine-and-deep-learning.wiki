## In neural networks, Convolutional neural network (ConvNets or CNNs) is one of the main categories to do images recognition, images classifications. Objects detections, recognition faces etc., are some of the areas where CNNs are widely used.
### Convolution Layer
###  Strides
### Padding 
### Pooling Layer
### Fully Connected Layer
[Understanding of Convolutional Neural Network](https://medium.com/@RaghavPrabhu/understanding-of-convolutional-neural-network-cnn-deep-learning-99760835f148)

## difference between the kernel size and the number of filter in CNN
***
In a given convolution layer, the Kernel size is the X * Y dimensions, and the number of filters (or "channels" as it's often called) is the Z dimension.

The Kernel size usually defines a relatively small square consisting of X*Y numbers that together encode a specific feature / pattern. In the first layers, these are often simple shading and coloring patterns that make up edges, while in deeper layers these are combinations of these patterns - forming more complex shapes and objects.

The Z dimension ("number of filters") just aggregates together a set of such filters. The "algorithm" then convolutes each filter around the image, to find the regions in the image that matches the pattern in the filter.
***
