
* Theano
* Torch
* TensorFlow
* Caffe

Theano and Ecosystem
====================

Most academic researchers in the field of deep learning rely on Theano, the grand-daddy of deep-learning frameworks, which is written in Python. Theano is a library that handles multidimensional arrays, like Numpy. Used with other libs, it is well suited to data exploration and intended for research.

Numerous open-source deep-libraries have been built on top of Theano, including Keras, Lasagne and Blocks. These libs attempt to layer an easier to use API on top of Theano’s occasionally non-intuitive interface. (As of March 2016, another Theano-related library, Pylearn2, appears to be dead.)

In contrast, Deeplearning4j intends to be the equivalent of Scikit-learn in the deep-learning space. It aims to automate as many knobs as possible in a scalable fashion on parallel GPUs or CPUs, integrating as needed with Hadoop and Spark.

Pros and Cons 
-------------

* (+) Python + Numpy
* (+) Computational graph is nice abstraction
* (+) RNNs fit nicely in computational graph
* (-) Raw Theano is somewhat low-level
* (+) High level wrappers (Keras, Lasagne) ease the pain
* (-) Error messages can be unhelpful
* (-) Large models can have long compile times
* (-) Much “fatter” than Torch; more magic
* (-) Patchy support for pretrained models
* (-) Buggy on AWS
* (-) No commercial support


Torch
=====

Torch is a computational framework written in Lua that supports machine-learning algorithms. Some version of it is used by large tech companies such as Facebook and Twitter, which devote in-house teams to customizing their deep learning platforms. Lua is a multi-paradigm scripting language that was developed in Brazil in the early 1990s.

Torch7, while powerful, was not designed to be widely accessible to the Python-based academic community, nor to corporate software engineers, whose lingua franca is Java. Deeplearning4j was written in Java to reflect our focus on industry and ease of use. We believe usability is the limiting parameter that inhibits more widespread deep-learning implementations. We believe scalability ought to be automated with open-source distributed run-times like Hadoop and Spark. And we believe that a commercially supported open-source framework is the appropriate solution to ensure working tools and building a community.

Pros and Cons:
--------------

* (+) Lots of modular pieces that are easy to combine
* (+) Easy to write your own layer types and run on GPU
* (+) Lua. ;) (Most of the library code is in Lua, easy to read)
* (+) Lots of pretrained models!
* (-) Let’s deploy in Lua, said nobody ever.
* (-) You usually write your own training code (Less plug and play)
* (-) Not good for recurrent neural networks
* (-) No commercial support
 
TensorFlow
==========

Google created TensorFlow to replace Theano. The two libraries are very similar. Some of the creators of Theano, such as Ian Goodfellow, went on to create Tensorflow at Google.

For the moment, TensorFlow does not support so-called “inline” matrix operations, but forces you to copy a matrix in order to perform an operation on it. Copying very large matrices is costly in every sense. TF takes 4x as long as the state of the art deep learning tools. Google says it’s working on the problem.

Like most deep-learning frameworks, TensorFlow is written with a Python API over a C/C++ engine that makes it run fast. It is not a solution for the Java and Scala communities.

TensorFlow is about more than deep learning. TensorFlow actually has tools to support reinforcement learning and other algos.

Google’s acknowledged goal with Tensorflow seems to be recruiting, making their researchers’ code shareable, standardizing how software engineers approach deep learning, and creating an additional draw to Google Cloud services, on which TensorFlow is optimized.

TensorFlow is not commercially supported, and it’s unlikely that Google will go into the business of supporting open-source enterprise software. It’s giving a new tool to researchers.

Like Theano, TensforFlow generates a computational graph (e.g. a series of matrix operations such as z = simoid(x) where x and z are matrices) and performs automatic differentiation. Automatic differentiation is important because you don’t want to have to hand-code a new variation of backpropagation every time you’re experimenting with a new arrangement of neural networks. In Google’s ecosystem, the computational graph is then used by Google Brain for the heavy lifting, but Google hasn’t open-sourced those tools yet. TensorFlow is one half of Google’s in-house DL solution.

From an enterprise perspective, the question some companies will need to answer is whether they want to depend upon Google for these tools.

Caveat: Not all operations in Tensorflow work as they do in Numpy.

Pros and Cons
-------------

* (+) Python + Numpy
* (+) Computational graph abstraction, like Theano
* (+) Faster compile times than Theano
* (+) TensorBoard for visualization
* (+) Data and model parallelism
* (-) Slower than other frameworks
* (-) Much “fatter” than Torch; more magic
* (-) Not many pretrained models
* (-) Computational graph is pure Python, therefore slow
* (-) No commercial support
* (-) Inefficient: Drops out to Python to load each new training batch
* (-) Not very toolable
* (-) Dynamic typing is error-prone on large software projects

Caffe
=====

Caffe is a well-known and widely used machine-vision library that ported Matlab’s implementation of fast convolutional nets to C and C++ (see Steve Yegge’s rant about porting C++ from chip to chip if you want to consider the tradeoffs between speed and this particular form of technical debt). Caffe is not intended for other deep-learning applications such as text, sound or time series data. Like other frameworks mentioned here, Caffe has chosen Python for its API.

Both Deeplearning4j and Caffe perform image classification with convolutional nets, which represent the state of the art. In contrast to Caffe, Deeplearning4j offers parallel GPU support for an arbitrary number of chips, as well as many, seemingly trivial, features that make deep learning run more smoothly on multiple GPU clusters in parallel. While it is widely cited in papers, Caffe is chiefly used as a source of pre-trained models hosted on its Model Zoo site. Deeplearning4j is building a parser to import Caffe models to Spark.

Pros and Cons:
--------------

* (+) Good for feedforward networks and image processing
* (+) Good for finetuning existing networks
* (+) Train models without writing any code
* (+) Python interface is pretty useful
* (-) Need to write C++ / CUDA for new GPU layers
* (-) Not good for recurrent networks
* (-) Cumbersome for big networks (GoogLeNet, ResNet)
* (-) Not extensible, bit of a hairball
* (-) No commercial support

