# Q&A Language models

This page shows a list of some of the most popular [transformers](https://arxiv.org/pdf/1706.03762.pdf),(i.e. language models based on the Transformer architecture).

A more complete list cam be found [here](https://huggingface.co/transformers/pretrained_models.html) (including some details of the models), and all language models checkpoints can be found in the [huggingface web page](https://huggingface.co/models)

* Attention: ......

Since self-attention can link (or "attend") each item in the sequence to every other item, the computational and memory complexity of self-attention is O(n^2), where n is the maximum sequence length that can be processed. This puts a practical limit on sequence length, around 512 items, that can be handled by current hardware. (BERT's maximum length is 512 tokens)