Model 3: RNN-Based Next Word Prediction
Overview
Model 3 is a Recurrent Neural Network (RNN)-based language model developed to predict the next word in a sentence. It is trained on the Flickr8k caption dataset and focuses on learning sequential patterns in textual data.

Objective
The objective of this model is to take a sequence of words as input and predict the most probable next word, thereby demonstrating the fundamentals of sequence modeling.

Model Architecture
Embedding Layer for word representation
SimpleRNN Layer for sequence learning
Dense Layer with softmax activation for prediction

Results
Achieved an accuracy of approximately 24%
Loss decreased consistently during training
The model successfully learned basic sequential dependencies in text

Limitations
SimpleRNN has limited memory and struggles with long-term dependencies
Performance is constrained by the size of the vocabulary
Accuracy remains moderate due to the complexity of next-word prediction

Conclusion
Model 3 serves as a foundational implementation of sequence modeling using RNNs. It provides a baseline for evaluating more advanced architectures such as LSTM.



Model 4: LSTM-Based Next Word Prediction

Overview
Model 4 improves upon the previous model by using Long Short-Term Memory (LSTM) networks instead of SimpleRNN. LSTM is designed to capture long-term dependencies in sequential data, making it more suitable for language modeling tasks.

Objective
The objective is to improve prediction accuracy and model performance by leveraging LSTM’s ability to retain information over longer sequences.

Methodology
Data Preprocessing
The same preprocessing pipeline from Model 3 was used
Text tokenization and sequence generation were applied
Padding ensured consistent input length across samples

Model Architecture
Embedding Layer with 128-dimensional vectors
LSTM Layer with 256 units
Dense Layer with softmax activation for classification

Results
Achieved an accuracy of approximately 45%
Demonstrated a significant improvement over the RNN model
Loss decreased steadily, indicating effective learning
Improvements Over Model 3
Better handling of long-term dependencies
Higher prediction accuracy
More stable and efficient learning process

Conclusion
Model 4 highlights the advantages of LSTM over traditional RNNs in natural language processing tasks. It provides improved performance and demonstrates the importance of advanced architectures in sequence prediction problems.
Together, Model 3 and Model 4 illustrate the progression from basic to more advanced sequence modeling techniques in deep learning.
