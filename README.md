# Learning NN From Scratch (derived from [WiDS 2024](https://github.com/sushantpadha/Generative-AI-Transformer))

I tried to learn neural networks from scratch.

Side note: [Michael Nielsen's website](https://michaelnielsen.org/) is an absolute gem. His web-medium based explanations of QC (at [Quantum Country](https://quantum.country/)) and neural networks (at [Neural Networks and Deep Learning](http://neuralnetworksanddeeplearning.com/)) which serve only as additions to the textbooks, served as really beautiful introductions to those subjects.

## What I did

1. `Week 1`: some assignments learning numpy, scipy usage for basic tasks (i covered more extensive scipy usage including FFT in the CPP assignment forked from the [MnP repo](https://github.com/mnp-club/computational-physics-tutorials))
2. `Week 2`: reading on how [perceptrons](https://en.wikipedia.org/wiki/Perceptron) were first conceived and then implementing them. went as far as to implement basic digital gates and create a ripple carry adder, all hand-trained ofc.<br>
  Attempted to apply it to the XOR problem and learning about learning boundary and convergence. wrote some simple code to visualize it (*i'm actually proud of the level of documentation in this repo*).<br>
1. `Week 3`: basic tutorial in tensorflow and reading on how basic FFNN architecture followed by full implementation in numpy (using keras!).<br>
   I use TF to train on MNIST dataset and also my implementation achieving >98% accuracy (at times ;)).<br>
   Additionally, I attempted to benchmark performance between standard stochastic gradient descent and momentum based techniques like Adam