### [Convolutional Neural Network](https://www.youtube.com/watch?v=ArPaAX_PhIs&list=PLkDaE6sCZn6Gl29AoE31iwdVwSG-KnDzF)
1. Padding
* valid convolution: p=0, n*n image, f*f filter, (n-f+1)*(n-f+1) filtered results
* same convolution: pad so that output size is the same as the input size, n+2p-f+1 = n => p = (f-1)/2
* f is usually odd, 1*1, 3*3, 5*5, 7*7
2. strided convolution: n*n input, f*f filter, padding p, stride s, output floor[(n+2p-f)/s + 1]* floor[(n+2p-f)/s + 1]
3. Convolution with volume: n*n*c input (c, # of channels or depth), f*f*c*d filters (d, # of filters used), (n-f+1)*(n-f+1)*d output

### [One layer CNN](https://www.youtube.com/watch?v=jPOAS7uCODQ&list=PLkDaE6sCZn6Gl29AoE31iwdVwSG-KnDzF&index=7)
[Filter, feature map, Max Pooling](https://www.youtube.com/watch?v=HGwBXDKFk9I)

### [Simple CNN example](https://www.youtube.com/watch?v=3PyJA9AfwSk&list=PLkDaE6sCZn6Gl29AoE31iwdVwSG-KnDzF&index=8)
1. Typical layers in a convolutional network
* convolution layer (conv)
* Max Pooling layer (pool)
* * hyper-params: filter size (f), s (stride), not learned from data
* * average pooling: not often used
* * when using Max pooling, padding to pooling filter is usually 0
2. There is no parameter to learn for pooling
* Fully connected layer (FC): a lot more parameters than conv layer
* typical structure: Conv->pooling->conv->pooling ... -> FC -> FC -> FC -> softmax
3. [Parameter sharing](https://www.youtube.com/watch?v=ay3zYUeuyhU&list=PLkDaE6sCZn6Gl29AoE31iwdVwSG-KnDzF&index=11): a feature detector (such as an edge detector) that's useful in one part of the image is probably useful in another part of the image
* also sparse connections
3. Classical CNN
* LeNet-5
* AlexNet
* VGG
* ResNet: to solve exploding/vanishing gradient problem
* * adding residual block to the end of a plain NN does not hurt the performance, because it is easy to learn a identity function such that the output before the residual block is just copied as the new output.
* * A lot of convolution layers choose the "same filter" so that the neighboring layers have the same dimension for residual blocks. If the neighboring dimensions are different, adding another matrix to learn and transform the two layers into the same dimensional. 

<img src=https://github.com/twang15/PlatoAcademy/blob/ad15245359a7144cf5130bbb0013d297127d6070/residual-block.png width="50%" height="50%">
<img src=https://github.com/twang15/PlatoAcademy/blob/ad15245359a7144cf5130bbb0013d297127d6070/one-layer-CNN.png width="50%" height="50%">
<img src=https://github.com/twang15/PlatoAcademy/blob/299188266adfb781e82ec18f4ae3b551f65a7777/resnet-performance.png width="50%" height="50%">

### [Inception](https://www.youtube.com/watch?v=C86ZXvgpejM&list=PLkDaE6sCZn6Gl29AoE31iwdVwSG-KnDzF&index=17)
* [1*1 convolution, also called network in network](https://www.youtube.com/watch?v=c1RBQzKsDCk&list=PLkDaE6sCZn6Gl29AoE31iwdVwSG-KnDzF&index=16)
* Pooling layers can shrink width and height, while #filters can shrink the number of channels in the output.


