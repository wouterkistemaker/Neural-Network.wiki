Welcome to the Neural-Network wiki!

In this wiki, I will shortly describe how one can reproduce a training-process like I did in the `test` package:

I will briefly describe the following

* How to construct a neural network
* How to train the network
* How to save/load the network


### How to construct a neural network

An instance of `NeuralNetwork` is obtained by using the `NeuralNetwork.Builder` class, which obviously is a `Builder` pattern class.
A neural network must always have at least 
* One input-layer (type= `InputLayer`)
* One output-layer (type= `DenseLayer`)

The input-layer is required as a buffer for the input-values and without an output-layer, one can never access the output of the network.

Knowing this, moving on to constructing your very first instance of `NeuralNetwork` as follows:

```java
        final InputLayer inputLayer = new InputLayer(2); // size is 2, so the network needs two input-values to work with
        final DenseLayer outputLayer = new DenseLayer(1); // size is 1, so the network will compute one output value
        
        final NeuralNetwork network = new NeuralNetwork.Builder(inputLayer, outputLayer)
               .withInput(0.3, 0.5) // input values
               .withTargetOutput(0.1) // wanted output value
               .build();
```

Congratulations, you now created your first `NeuralNetwork`-object. You can mess around with the settings using the builder-pattern, such as:
* Change the initial weights to a fixed number or to random weights
* Specify the learning rate (the stepsize of the gradient descent process, default = 0.1)
* Add hidden-layers (type=`DenseLayer`)


### How to train the network
// TODO
### How to save/load the network
// TODO


