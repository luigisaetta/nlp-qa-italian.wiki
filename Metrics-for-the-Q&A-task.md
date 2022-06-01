The metrics most commonly used to evaluate the performance of a model trained for the Extracting Q&A task are:
* EM: Exact Match
* F1 (score)

In the evaluation (and test) dataset you provide a set of records where you have:
* A text (the context)
* A question, based on the text
* one (or more) answers, extracted from the text

therefore, given the context and the question the model must provide:
* one (or more) answer: a piece of text
* the point (index) in the text where the answer start

Exact Match means that the answer provided by the model is exactly equal to the answer provided in the labeled dataset.
