About lab 10 assignment:

This project is about training the data set using the technology inception

1x1 Convolution ? 5x5 Convolution ? Max Pooling ? Why not all !?

The module basically acts as multiple convolution filter inputs, that are processed on the same input. It also does pooling at the same time. All the results are then concatenated. This allows the model to take advantage of multi-level feature extraction from each input. For instance, it extracts general (5x5) and local (1x1) features at the same time.
I included the data sets in the named airplanes and motorbikes and cars.
 from these we need to extract the bottleneck first 
Deep Neural Networks (DNNs) are analyzed via the theoretical framework of the information bottleneck (IB) principle. We first show that any DNN can be quantified by the mutual information between the layers and the input and output variables. Using this representation we can calculate the optimal information theoretic limits of the DNN and obtain finite sample generalization bounds. The advantage of getting closer to the theoretical limit is quantifiable both by the generalization bound and by the network's simplicity. We argue that both the optimal architecture, number of layers and features/connections at each layer, are related to the bifurcation points of the information bottleneck tradeoff, namely, relevant compression of the input layer with respect to the output layer. The hierarchical representations at the layered network naturally correspond to the structural phase transitions along the information curve. We believe that this new insight can lead to new optimality bounds and deep learning algorithms. 



after these we need send the output of the bottle necks to the label.py
here we get the side score.
output  for the label.py
motorbikes side (score = 0.71495)
cars markus (score = 0.15052)
airplanes side (score = 0.13453)

We can find the graph and histograms in the documentation folder


