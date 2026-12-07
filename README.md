
# Project Title: Evaluating Grid Stability Using a Feed-Forward Neural Network (FFNN)
________________________________________
Objective
This project aims to develop a Feed-Forward Neural Network (FFNN)-based model to predict and classify the stability of a grid system using a dataset containing multiple input parameters and stability labels. The project will enhance students' understanding of data exploration, evaluation, and the practical application of machine learning techniques in energy systems.
Dataset
The local stability analysis of the 4-node star system (electricity producer is in the center) implementing Decentral Smart Grid Control concept was performed. This dataset contains simulations regarding electrical grid stability. The model is composed of a generator model and an economic model. The analysis is performed for different sets of input values. Several input values are kept the same: averaging time - 2s, coupling strength - 8s^-2, damping - 0.1s^-1. 
The goal is to estimate the stability of the system. Attribute Description 14 features describing the system:
 1. *tau[1-4]* - reaction time of participant (real from the range [0.5,10]s), tau1 - value for electricity producer 
2. *p[1-4]* - nominal power consumed(negative) / produced(positive)(real). For consumers from the range [-0.5,-2]s^-2; p1 = abs(p2 + p3 + p4) 
3. *g[1-4]* - coefficient (gamma) proportional to price elasticity (real from the range [0.05,1]s^-1), g1 - the value for electricity producer 
4. *stab* - the maximal real part of the characteristic equation root (if positive - the system is linearly unstable), target feature 
5. *stabf* - the stability label of the system (categorical: stable/unstable), alternate target feature for a classification task
The data set can be found here: https://archive.ics.uci.edu/dataset/471/electrical+grid+stability+simulated+data
In addition, to read more about the usage of the dataset, check-out the research paper: Towards Concise Models of Grid Stability: (https://dbis.ipd.kit.edu/download/DSGC_simulations.pdf)
Background: Feed-Forward-Neural-Networks
To complete the project, students will need to familiarize themselves with Feed-Forward-Neural-Networks. Here are some tutorials:
•	https://youtu.be/aircAruvnKk
•	https://kundan-reads.readthedocs.io/en/latest/aiml/deep_learning/05_build_feed-forward_nn_pytorch/
•	https://youtu.be/JHWqWIoac2I________________________________________
Project Tasks
Part 1: Data Cleaning and Preprocessing (Using pandas)
1.	Data Loading and Initial Inspection
o	Load the dataset into a panda DataFrame.
o	Display the first few rows, check columns, data types, and any irregularities in the data.
2.	Data Cleaning
o	Handle Missing Values: Handle Missing Values: Address missing values in the dataset by imputation or removal, particularly for the tau[1-4], p[1-4], g[1-4], and stab columns.
o	Check for any outliers or inconsistencies, especially in the ranges of tau, p, and g values.
________________________________________
Part 2: Exploratory Data Analysis (EDA) Using pandas
o	Question 1: What is the distribution of the system's stability (stabf) across the dataset?
o	Question 2: What is the average reaction time (tau[1-4]) for stable and unstable systems?
o	Question 3: Which power coefficient (p[1-4]) has the highest variance?
o	Question 4: What is the maximum and minimum reaction time (tau[1-4]) across all systems?
________________________________________
Part 3: Data Visualization (Using matplotlib)
1.	Power vs. Stability
o	Plot power consumption/production (p[1-4]) vs. system stability (stabf): Use a scatter plot to examine if any power values are associated with system stability. You could color-code the points by their stability label (stabf).
2.	Power Consumption by System Stability
o	Bar chart for the average power consumption (p[1-4]) in stable vs. unstable systems: Create a bar chart comparing the average power consumed or produced by stable and unstable systems to identify any patterns.
3.	Reaction Time Trends Across All Systems
o	Plot the reaction times (tau[1-4]) across all systems: Use line plots or histograms to visualize the distribution of reaction times across the dataset, and observe how they vary across the different system setups.
________________________________________
Part 4: Model Development
•	Feature Selection:
o	Input Features: Use relevant input parameters such as tau[1-4] (reaction times), p[1-4] (power consumption/production), and g[1-4] (price elasticity coefficients) as features.
•	Model Design:
o	Neural Network Architecture: Build a deep neural network (DNN) with fully connected layers.
o	Activation Functions: Use ReLU (Rectified Linear Unit) activation functions for all intermediate layers and a softmax activation function for the output layer to handle multi-class classification (stabf).
•	Loss Function and Metrics:
o	Loss Function: Use cross-entropy loss to train the model, as this is standard for multi-class classification tasks.
o	Evaluation Metrics: Track accuracy to assess model performance and classification quality. These metrics are crucial for understanding how well the model distinguishes between stable and unstable grid systems.
•	Data Splitting:
o	Split the dataset into training, validation, and test sets to ensure the model is trained on one subset, validated on another, and evaluated on unseen data to test its generalizability.
•	Model Training:
o	Train the DNN model using an appropriate optimizer (e.g., Adam) and tune hyperparameters such as the learning rate, number of layers, and number of neurons per layer.
o	After training, evaluate the model on the test set to check its performance on unseen data.
•	Evaluation: Comparison with Ground Truth:
o	Compare the model’s predicted stability (stabf) with the true stability labels in the test set (stabf).

________________________________________
Deliverables
1.	Codes Submission
2.	Presentationlass.

