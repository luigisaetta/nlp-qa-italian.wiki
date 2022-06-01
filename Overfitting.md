One of the things that could surprise people with more experience, especially in the Computer Vision and Deep Learning, is that when you train these NLP models the number of epochs is not high.

For example, in my model, I have trained for 3 epochs and the best evaluation metrics are given from epochs 2.

The reason is that the Network provided by BERT-deriving architectures are really powerful and the training dataset not so big (we're talking about around 50000 samples). Therefore it is **easy to overfit to the training dataset**.

Well, good news. Increase the size of the training dataset and you'll get better results.

Who is going to create a better dataset, for Italian?
