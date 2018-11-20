# Welcome to Deeplearning-Lesson-5

**Main points to be remembered:**
* Image classification with CNN
* evaluation with the model layers 


1. CNN are very similar to the ordinary neural networks they are made up of neurons that have learn able weights.Each neuron receives some inputs, performs a dot product and optionally follows it with a non-linearity

2. The whole network still expresses a single differentiable score function: from the raw image pixels on one end to class scores at the other. And they still have a loss function (e.g. Softmax) on the last (fully-connected) layer and all the tips/tricks we developed for learning regular Neural Networks still apply.

After learning about the CNN the source is downloaded and tested the accuracy is noted as 49% at first.

after adding the the following layers:

1. Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.

2. Dropout layer at 20%.

3. Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.

4. Max Pool layer with size 2×2.

5. Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

6. Dropout layer at 20%.

7. Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

8. Max Pool layer with size 2×2.

9. Convolutionallayer, 128 feature maps with a size of 3×3 and a rectifier activation function.

10. Dropout layer at 20%.

11. Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.

12. Max Pool layer with size 2×2.

13. Flatten layer.

14. Dropout layer at 20%.

15. Fully connected layer with 1024 units and a rectifier activation function.

16. Dropout layer at 20%.

17. Fully connected layer with 512 units and a rectifier activation function.

18. Dropout layer at 20%.

19. Fully connected output layer with 10 units and a softmax activation function

![](https://github.com/Saikumar5679/Python_Deep_Learning/blob/master/Deeplearning-Lesson-5/Documentation/2-code.JPG)

we get the output as :


For 1 epoch we the low accuracy  

![](https://github.com/Saikumar5679/Python_Deep_Learning/blob/master/Deeplearning-Lesson-5/Documentation/2-code-op-1.jpg)


and after changing the epochs to 3 we get the output as:

![](https://github.com/Saikumar5679/Python_Deep_Learning/blob/master/Deeplearning-Lesson-5/Documentation/2-code-op-2.JPG)

with accuracy increased as the layers increased and with the epochs the accuracy is increased.

after finding the accuracy we determine the graphs as follows:

1. activate by the following ways:

![](https://github.com/Saikumar5679/Python_Deep_Learning/blob/master/Deeplearning-Lesson-5/Documentation/graphs-1.JPG)

2.graphs online at the local server:

![](https://github.com/Saikumar5679/Python_Deep_Learning/blob/master/Deeplearning-Lesson-5/Documentation/graphs-2.JPG)