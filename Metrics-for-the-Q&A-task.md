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

**Exact Match** means that the answer provided by the model is exactly equal to (one of) the answer provided in the labeled dataset. Character by character.
As you can see from the metrics I have achieved (comparable if not better than the few published in works with the Italian Language) it is not possible (today) to get 100%. With SQuAD (English) you see better results. The main reason is that the Italian dataset should be bigger.

**F1 score** is appropriate when we care **equally** about precision and recall.
In the case of Q&A it is computed considering the number of shared words between the prediction and the ground truth (the answer in the dataset).
"precision is the ratio of the number of shared words to the total number of words in the prediction, and recall is the ratio of the number of shared words to the total number of words in the ground truth." [see also.]( https://qa.fastforwardlabs.com/no%20answer/null%20threshold/bert/distilbert/exact%20match/f1/robust%20predictions/2020/06/09/Evaluating_BERT_on_SQuAD.html#Metrics-for-QA)



