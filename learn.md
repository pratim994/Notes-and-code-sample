[[ max pooling ]] operation is a downsampling operation used in CNN that slides a window across a feature map and only keeps the largest value in each region, shrinking spatial dimensions while making the number if channesl unchanged 

feature maps: when a cnn applies a filter to an umage or previous layer , it outputs a new 2d grid of numbers called a feature map 


hyper parameter : Parameters are the weights and biases the models learns from , hyper parameters are the architechtural and training knobs you set unbefore running training rather than the values update in backpropagation .


finetuning : unfreeze a few layers of the top of a frozen model base for feature extraction and jointly training both the newly added part of the model and these top layers .

Deep learning model take input of text as ngrams ; n grams are ovelapping groups of multiple consecutive words or characters

these ngrams are then transformed into a vector.

now vectorization involves some level of tokenization scheme then associating numeric values with said generated tokens 

one hot encoding : very simple way of tokenizing , way outdated but good to know 
. There is a variant of it  called one hashed encoding . 

token embedding : 

