## THEORY AND LEARNING OUTCOMES

Python, Machine Learning and Deep Learning Laboratory Practicals

This document provides five concise theory points and two measurable learning outcomes for each of the ten practicals supplied in the topic list.

## Practical 1: Setting up the Spyder IDE Environment and Executing a Python Program

## Theory

- 1. Python and its execution model: Python is a high-level, interpreted programming language. A Python program is generally executed by an interpreter, which reads and runs statements and reports syntax or runtime errors.

- 2. Integrated Development Environment (IDE): An IDE combines a code editor and tools for running, testing, and debugging programs. It helps organize program development in one workspace.

- 3. Spyder IDE: Spyder is a Python IDE designed for scientific computing. Its editor, IPython console, variable explorer, and help pane support interactive development and inspection of program data.

- 4. Writing and executing a program: A Python script is commonly saved with the .py extension. It can contain statements, variables, expressions, input/output operations, and control structures, and can be run from the IDE.

- 5. Debugging and error handling: Syntax errors arise from invalid code structure, while runtime errors occur during execution. Reading error messages, using breakpoints, and checking variable values help locate and correct problems.

## Learning Outcomes

LO1.1 Set up the Spyder environment and create, save, and execute a basic Python program.

LO1.2 Use the Spyder console and debugging facilities to inspect program output and identify common errors.


## Practical 2: Installing Keras, TensorFlow and PyTorch Libraries and Making Use of Them

## Theory

1. Python packages and environments: Libraries extend Python with reusable functionality. Package managers such as pip install libraries, while virtual environments help isolate project dependencies and avoid version conflicts.

- 2. TensorFlow: TensorFlow is a machine-learning framework that provides tools for representing computations as tensors and building, training, and evaluating neural networks.

3. Keras: Keras provides a high-level interface for constructing neural networks. It offers layers, model-building APIs, loss functions, optimizers, and training utilities.

4. PyTorch: PyTorch is a deep-learning framework built around tensors and automatic differentiation. Its neural-network modules and optimization tools support flexible model development.

5. Using and comparing frameworks: A typical workflow includes importing a library, preparing data, defining a model, selecting a loss function and optimizer, training, and evaluating. Framework choice depends on project needs, ecosystem, and familiarity.

## Learning Outcomes

LO2.1 Install and import Keras, TensorFlow, and PyTorch in a suitable Python environment.

LO2.2 Build and run a simple machine-learning or neural-network example using the libraries.

## Practical 3: Implement Q-Learning with Pure Python to Play a Game

## Theory

1. Reinforcement learning: Reinforcement learning studies how an agent learns to make decisions by interacting with an environment and receiving rewards or penalties.

- 2. Agent, environment, state and action: The agent observes the current state, chooses an action, and receives a reward and a new state from the environment. These interactions form the experience used for learning.

- 3. Markov decision process: A Markov decision process models sequential decision-making using states, actions, transition probabilities, and rewards. The objective is to maximize expected cumulative reward.

- 4. Q-values and Bellman update: A Q-value estimates the expected future return from taking an action in a state. Q-learning updates this estimate using the immediate reward and the best estimated value of the next state.

5. Exploration and exploitation: An agent must balance trying unfamiliar actions with selecting actions that currently appear best. An epsilon-greedy policy performs random exploration with probability epsilon and otherwise chooses the highest-valued action.

## Learning Outcomes

LO3.1 Represent a simple game environment and implement the Q-learning update rule using core Python data structures.

LO3.2 Train an agent, observe its gameplay, and explain how rewards and exploration affect its learned policy.


## Practical 4: Implement Deep Q-Network with PyTorch

## Theory

1. From Q-tables to function approximation: A Q-table stores a value for each state-action pair, but becomes impractical when the state space is large or continuous. A neural network can approximate Q-values from state inputs.

- 2. Deep Q-Network architecture: A Deep Q-Network (DQN) receives a state and produces estimated Q-values for the available actions. The action with the largest estimated value is commonly selected during exploitation.

- 3. Experience replay: The agent stores transitions containing state, action, reward, next state, and termination information in a replay buffer. Random mini-batches reduce correlation between consecutive training samples.

- 4. Target network: DQN commonly uses a separate target network to calculate learning targets. Its parameters are updated periodically or gradually from the online network to improve training stability.

5. Loss and optimization: The network is trained to reduce the difference between predicted Q-values and target values, often using a temporal-difference loss. PyTorch automatic differentiation and optimizers update the network parameters.

## Learning Outcomes

LO4.1 Build a Q-value neural network and implement core DQN components, including replay memory and a target network, in PyTorch.

LO4.2 Train and evaluate the agent, interpreting reward trends and the effect of key hyperparameters.

## Practical 5: Python Implementation of Iterative Policy Evaluation and Update Theory

- 1. Policy and value function: A policy specifies the action-selection rule for an agent. A state-value function estimates the expected return from a state when the agent follows a given policy.

- 2. Bellman expectation equation: The value of a state under a fixed policy is the expected immediate reward plus the discounted value of the next state, averaged over possible actions and transitions.

- 3. Iterative policy evaluation: Policy evaluation repeatedly updates state values using the Bellman expectation equation until the values change by less than a chosen tolerance or a maximum number of iterations is reached.

- 4. Policy improvement: Policy improvement uses the current value estimates to select actions with higher expected returns. This produces a policy that is at least as good under the standard policy-iteration assumptions.

- 5. Policy iteration and convergence: Policy iteration alternates policy evaluation and policy improvement. In finite, suitably defined Markov decision processes, the process converges to an optimal policy.

## Learning Outcomes

LO5.1 Implement iterative policy evaluation in Python for a small, defined Markov decision process.

LO5.2 Perform policy improvement and explain how repeated evaluation and improvement lead toward an optimal policy.


## Practical 6: Chatbot Using Bi-Directional LSTMs

## Theory

- 1. Sequence modelling in language: A chatbot processes language as a sequence of tokens. Sequence models learn patterns in token order and use context to represent meaning and generate or select responses.

- 2. Recurrent neural networks: An RNN processes sequence elements step by step while maintaining a hidden state. Basic RNNs can struggle to preserve information over long sequences because of vanishing or exploding gradients.

- 3. Long Short-Term Memory networks: An LSTM uses a cell state and input, forget, and output gates to regulate information flow. This structure helps it learn longer-range dependencies than a basic RNN.

- 4. Bidirectional LSTM: A bidirectional LSTM processes a sequence in both forward and backward directions. Combining both representations gives each position access to preceding and following context in the input.

- 5. Chatbot data and response generation: A supervised chatbot can be trained on paired input and response examples. Text is tokenized and padded, converted to numerical sequences, and used to train a model; response decoding and evaluation are important parts of the pipeline.

## Learning Outcomes

- LO6.1 Prepare conversational text data and construct a chatbot model that uses a bidirectional LSTM.

LO6.2 Train and test the model on sample inputs, assessing the relevance and limitations of its generated responses.

## Practical 7: Image Classification on MNIST Dataset (CNN Model with Fully Connected Layer)

## Theory

- 1. MNIST dataset: MNIST is a benchmark dataset of handwritten digit images from classes 0 through 9. Images are grayscale and commonly represented as 28-by-28 pixel arrays.

- 2. Image preprocessing: Image values are commonly converted to floating-point numbers and normalized. Data may be reshaped into the channel format expected by the deep-learning framework.

- 3. Convolutional layers: A convolution applies learnable filters across an image to detect local patterns such as edges, curves, and textures. Shared weights make convolution efficient for image data.

- 4. Pooling and feature extraction: Pooling operations reduce spatial dimensions and can make learned features less sensitive to small shifts. Stacked convolution and pooling layers build increasingly abstract feature representations.

- 5. Fully connected classification layer: Flattened features are passed to one or more dense layers. A final layer produces class scores for the ten digits, and a suitable classification loss is used during training.

## Learning Outcomes

- LO7.1 Develop a CNN with convolutional, pooling, and fully connected layers to classify MNIST handwritten digits.

- LO7.2 Train and evaluate the classifier using suitable metrics, such as test accuracy and a confusion matrix.


## Practical 8: Train a Sentiment Analysis Model on IMDB Dataset Using RNN Layers with LSTM/GRU

## Theory

1. Sentiment analysis: Sentiment analysis is a natural language processing task that identifies the polarity or opinion expressed in text. In binary classification, reviews are commonly labelled positive or negative.

- 2. IMDB movie review dataset: The IMDB dataset contains movie reviews with sentiment labels. Text is converted into tokens and numerical sequences so it can be processed by a neural network.

- 3. Text preprocessing and embeddings: Preprocessing may include vocabulary selection, integer encoding, truncation, and padding. An embedding layer maps token IDs to dense vectors that can represent relationships between words.

- 4. LSTM and GRU layers: LSTM and GRU are gated recurrent units designed to learn dependencies in sequences. LSTMs use a cell state and three main gates, while GRUs use update and reset gates with a simpler structure.

- 5. Training and evaluation: A sentiment model is trained using labelled examples and a classification loss. Performance can be assessed with accuracy, precision, recall, F1-score, and a confusion matrix; validation data helps monitor overfitting.

## Learning Outcomes

LO8.1 Preprocess the IMDB reviews and build a sentiment classifier using an RNN architecture with LSTM or GRU layers.

LO8.2 Train and evaluate the model, interpreting classification metrics and examples of positive and negative predictions.

## Practical 9: Applying Deep Learning Models in the Field of Natural Language Processing

## Theory

- 1. Natural Language Processing: NLP enables computers to process, interpret, and generate human language. Common tasks include classification, translation, summarization, question answering, and named-entity recognition.

- 2. Text representation: Computers require numerical representations of text. Approaches include token counts, TF-IDF, word embeddings, and contextual representations produced by neural models.

- 3. Neural sequence models: RNNs, LSTMs, and GRUs process ordered tokens and can model context across a sequence. They have been used for tasks such as language modelling, tagging, and text classification.

- 4. Attention and Transformers: Attention allows a model to focus on relevant parts of an input when forming a representation. Transformer architectures use self-attention and feed-forward layers to model relationships among tokens in parallel.

- 5. NLP workflow and evaluation: A typical workflow includes collecting and cleaning text, tokenization, selecting or building a model, training, and evaluating. Metrics depend on the task, such as accuracy and F1 for classification or task-specific measures for generation.

## Learning Outcomes

LO9.1 Identify suitable deep-learning architectures and text representations for common NLP tasks.

LO9.2 Develop and evaluate a basic deep-learning NLP application, explaining its preprocessing, model choice, and evaluation method.


## Practical 10: Applying Convolutional Neural Networks on Computer Vision Problems

## Theory

1. Computer vision: Computer vision develops methods that enable computers to interpret images and video. Tasks include image classification, object detection, segmentation, and image recognition.

- 2. Image representation and preprocessing: Digital images are represented as arrays of pixel values and channels. Resizing, normalization, augmentation, and correct train-validation-test splitting prepare data for learning.

- 3. Convolution and receptive fields: Convolutional filters learn local visual patterns, while deeper layers combine them into higher-level features. The receptive field describes the region of the input that can influence a feature.

- 4. Pooling, padding and stride: Pooling reduces feature-map dimensions, while padding and stride control how convolution operations cover the input and determine output size. These choices affect computational cost and retained spatial information.

5. CNN training, transfer learning and evaluation: CNNs are trained by minimizing a task-specific loss with gradient-based optimization. Transfer learning reuses features from a pretrained model, while metrics such as accuracy, precision, recall, IoU, or mAP are selected according to the vision task.

## Learning Outcomes

LO10.1 Explain the main CNN components and prepare image data for a computer-vision task.

LO10.2 Implement, train, and evaluate a CNN-based solution for an image classification or other suitable vision problem.
