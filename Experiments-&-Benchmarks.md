# Experiments

For these experiments we used the language models tested in [this article](https://tangibleai.com/benchmarking-bert-based-transformers-for-question-answering-and-reading-comprehension-tests/) (available at [huggingface](https://huggingface.co/models)), which are BERT-type language models: 

* [ktrapeznikov/albert-xlarge-v2-squad-v2](https://huggingface.co/ktrapeznikov/albert-xlarge-v2-squad-v2)

* [twmkn9/albert-base-v2-squad2](https://huggingface.co/twmkn9/albert-base-v2-squad2)

* [mrm8488/bert-tiny-5-finetuned-squadv2](https://huggingface.co/mrm8488/bert-tiny-5-finetuned-squadv2)

* [bert-large-uncased-whole-word-masking-finetuned-squad](https://huggingface.co/bert-large-uncased-whole-word-masking-finetuned-squad)

* [distilbert-base-cased-distilled-squad](https://huggingface.co/distilbert-base-cased-distilled-squad)

We also tested 2 language models for large inputs of text, which are:

* [mrm8488/longformer-base-4096-finetuned-squadv2](https://huggingface.co/mrm8488/longformer-base-4096-finetuned-squadv2)

* [google/bigbird-base-trivia-itc](https://huggingface.co/google/bigbird-base-trivia-itc)

The experiments are available at [**experiments.pdf**](https://github.com/xatkit-bot-platform/labs-qa/blob/main/docs/experiments.pdf), where, for each example text, we make some questions and collect the answers (note that all the questions are answerable). The green cells contain correct answers, and the yellow ones contain half-correct answers.

To be able to input texts with >512 tokens in the BERT-type models, we split the text into paragraphs (and if a paragraph was >512 tokens, we split it again), execute the QA pipeline on each paragraph and get the best scored answer (i.e. given one answer per paragraph, we get the one with the highest probability to be the correct one). This process adds an extra execution time since we need to run the QA pipeline several times (this problem doesn't happen with the language models for large inputs, since they can deal with texts up to 4096 tokens). Another approach could be to split the text in equal parts, which would reduce the execution time (there are more paragraphs than 512-tokens splits), but it may be worse since we could split a paragraph in the middle, where there could be the answer.

The next table shows the % of correct answers for each tested model (the total number of questions is 26).

||ktrapeznikov/albert-xlarge-v2-squad-v2|twmkn9/albert-base-v2-squad2 |mrm8488/bert-tiny-5-finetuned-squadv2 |bert-large-uncased-whole-word-masking-finetuned-squad |distilbert-base-cased-distilled-squad|mrm8488/longformer-base-4096-finetuned-squadv2|google/bigbird-base-trivia-itc
|-----|-----|-----|-----|-----|-----|-----|-----|
|Correct answers (%)|92.300|69.200|48.100|73.100|78.800|67.300|15.400|ç

# Benchmarks

To evaluate the models, we have used the [run_squad.py](https://github.com/huggingface/transformers/blob/master/examples/legacy/question-answering/run_squad.py) script in a Colab notebook with a GPU runtime. To evaluate, we used the following command:

```
python run_squad.py \
  --model_type $MODEL_TYPE \
  --model_name_or_path $MODEL_NAME   \
  --output_dir $OUTPUT_DIR   \
  --do_eval \
  --do_lower_case \
  --predict_file $DEV_FILE \
  --threads 24 \
  --version_2_with_negative \ # This argument only when DEV_FILE = dev-v2.0.json
```

This will provide 2 main scores:

### exact

The % of correctly predicted answers

### f1

F1 = 2 * precision * recall / (precision + recall)

The precision is the number of true positive results divided by the number of all positive results, including those not identified correctly, and the recall is the number of true positive results divided by the number of all samples that should have been identified as positive. 

Since this is not a classic classification problem, precision and recall are computed in a more complex way. The number of shared words between the prediction and the truth is the basis of the F1 score: precision is the ratio of the number of shared words to the total number of words in the prediction, and recall is the ratio of the number of shared words to the total number of words in the ground truth. (extracted from [here](https://kierszbaumsamuel.medium.com/f1-score-in-nlp-span-based-qa-task-5b115a5e7d41))

Note that, given the definitions of *exact* and *f1*, we will have always *exact* <= *f1*

## Model sizes

||ktrapeznikov/albert-xlarge-v2-squad-v2|twmkn9/albert-base-v2-squad2 |mrm8488/bert-tiny-5-finetuned-squadv2 |bert-large-uncased-whole-word-masking-finetuned-squad |distilbert-base-cased-distilled-squad|mrm8488/longformer-base-4096-finetuned-squadv2|google/bigbird-base-trivia-itc
|-----|-----|-----|-----|-----|-----|-----|-----|
Size|224 MB|44.6 MB|24.34 MB|1.2 GB|248.7 MB|567.2 MB|502.2 MB


## SQuAD-v1.1

The evaluation of the models was made with the [dev-v1.1.json](https://deepai.org/dataset/squad1-1-dev) file, that contains 10570 examples (questions), and all have an answer.


||ktrapeznikov/albert-xlarge-v2-squad-v2|twmkn9/albert-base-v2-squad2 |mrm8488/bert-tiny-5-finetuned-squadv2 |bert-large-uncased-whole-word-masking-finetuned-squad |distilbert-base-cased-distilled-squad|mrm8488/longformer-base-4096-finetuned-squadv2|google/bigbird-base-trivia-itc
|-----|-----|-----|-----|-----|-----|-----|-----|
|exact|87.285|81.542|63.623|86.916|76.225|29.943|51.722
|f1|93.569|89.366|74.192|93.153|85.248|68.730|61.000

### Analysis

The best model seems to be **ktrapeznikov/albert-xlarge-v2-squad-v2**, followed very close by **bert-large-uncased-whole-word-masking-finetuned-squad**

## SQuAD-v2.0

The evaluation of the models was made with the [dev-v2.0.json](https://rajpurkar.github.io/SQuAD-explorer/dataset/dev-v2.0.json) file, that contains 11873 examples (questions) of which 5928 have an answer and 5945 not.

"HasAns" refers only to the examples that have an answer.

"NoAns" refers only to the examples that do not have an answer.

||ktrapeznikov/albert-xlarge-v2-squad-v2|twmkn9/albert-base-v2-squad2 |mrm8488/bert-tiny-5-finetuned-squadv2 |bert-large-uncased-whole-word-masking-finetuned-squad |distilbert-base-cased-distilled-squad|mrm8488/longformer-base-4096-finetuned-squadv2|google/bigbird-base-trivia-itc
|-----|-----|-----|-----|-----|-----|-----|-----|
**exact**|**84.418**|**77.925**|**57.214**|**43.039**|**38.802**|**54.746**|**24.754**
**f1**|**87.463**|**81.437**|**60.955**|**46.366**|**43.236**|**72.837**|**29.191**
HasAns_exact|80.685|73.836|53.020|85.931|76.366|28.408|49.578
HasAns_f1|86.782|80.871|60.513|92.596|85.247|64.641|58.466
NoAns_exact|88.141|82.002|61.396|0.269|1.346|81.009|0.000
NoAns_f1|88.141|82.002|61.396|0.269|1.346|81.009|0.000

### Analysis

Models that have not been fine-tuned in SQuAD v2 provided *NoAns* scores lower than 2%. So they are not useful to solve non-answerable questions.
