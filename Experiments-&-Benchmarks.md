# Experiments

For these experiments we used the language models tested in [this article](https://tangibleai.com/benchmarking-bert-based-transformers-for-question-answering-and-reading-comprehension-tests/) (available at [huggingface](https://huggingface.co/models)), which are BERT-type language models. We also tested 2 language models for large inputs of text, which are [mrm8488/longformer-base-4096-finetuned-squadv2](https://huggingface.co/mrm8488/longformer-base-4096-finetuned-squadv2) and [google/bigbird-base-trivia-itc](https://huggingface.co/google/bigbird-base-trivia-itc)

The experiments are available at [experiments.pdf](https://github.com/xatkit-bot-platform/labs-qa/blob/main/docs/experiments.pdf), where, for each example text, we make some questions and collect the answers (note that all the questions are answerable). The green cells contain correct answers, and the yellow ones contain half-correct answers.

To be able to input texts with >512 tokens in the BERT-type models, we split the text into paragraphs (and if a paragraph was >512 tokens, we split it again), execute the QA pipeline on each paragraph and get the best scored answer (i.e. given one answer per paragraph, we get the one with the highest probability to be the correct one). This process adds an extra execution time since we need to run the QA pipeline several times (this problem doesn't happen with the language models for large inputs, since they can deal with texts up to 4096 tokens). Another approach could be to split the text in equal parts, which would reduce the execution time (there are more paragraphs than 512-tokens splits), but it may be worse since we could split a paragraph in the middle, where there could be the answer.

The next table shows the % of correct answers for each tested model (the total number of questions is 26).

||ktrapeznikov/albert-xlarge-v2-squad-v2|twmkn9/albert-base-v2-squad2 |mrm8488/bert-tiny-5-finetuned-squadv2 |bert-large-uncased-whole-word-masking-finetuned-squad |distilbert-base-cased-distilled-squad|mrm8488/longformer-base-4096-finetuned-squadv2|google/bigbird-base-trivia-itc
|-----|-----|-----|-----|-----|-----|-----|-----|
|Correct answers (%)|92.300|69.200|48.100|73.100|78.800|67.300|15.400|ç

# Benchmarks