# Q&A Language models

This page shows a list of some of the most popular [transformers](https://arxiv.org/pdf/1706.03762.pdf),(i.e. language models based on the Transformer architecture).

A more complete list cam be found [here](https://huggingface.co/transformers/pretrained_models.html) (including some details of the models), and all language models checkpoints can be found in the [huggingface web page](https://huggingface.co/models)

* Attention: ......

Since self-attention can link (or "attend") each item in the sequence to every other item, the computational and memory complexity of self-attention is O(n^2), where n is the maximum sequence length that can be processed. This puts a practical limit on sequence length, around 512 items, that can be handled by current hardware. (BERT's maximum length is 512 tokens)

## ALBERT

Paper: [ALBERT: A Lite BERT for Self-supervised Learning of Language Representations](https://arxiv.org/pdf/1909.11942.pdf)

Code: https://github.com/google-research/ALBERT

HF Doc: https://huggingface.co/transformers/model_doc/albert.html

max_position_embeddings = 512

## BERT

Paper: [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://arxiv.org/pdf/1810.04805.pdf)

Code: https://github.com/google-research/bert

HF Doc: https://huggingface.co/transformers/model_doc/bert.html

max_position_embeddings = 512

## DeBERTa

Paper: [DeBERTa: Decoding-enhanced BERT with Disentangled Attention](https://arxiv.org/pdf/2006.03654.pdf)

Code: https://github.com/microsoft/DeBERTa

HF Doc: https://huggingface.co/transformers/model_doc/deberta.html

max_position_embeddings = 512

## DistilBERT

Paper: [DistilBERT, a distilled version of BERT: smaller, faster, cheaper and lighter.](https://arxiv.org/pdf/1910.01108.pdf)

Blog post: [Smaller, faster, cheaper, lighter: Introducing DistilBERT, a distilled version of BERT](https://medium.com/huggingface/distilbert-8cf3380435b5)

Code: 

HF Doc: https://huggingface.co/transformers/model_doc/distilbert.html

max_position_embeddings = 512

## DPR

Paper: [Dense Passage Retrieval for Open-Domain Question Answering](https://arxiv.org/pdf/2004.04906.pdf)

Code: https://github.com/facebookresearch/DPR

HF Doc: https://huggingface.co/transformers/model_doc/dpr.html

max_position_embeddings = 512 (?)

## GPT-2

Paper: [Language Models are Unsupervised Multitask Learners](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf)

Code: 

HF Doc: https://huggingface.co/transformers/model_doc/gpt2.html

max_position_embeddings = 1024 ?

[Original blog post](https://openai.com/blog/better-language-models/), [6 months follow-up post](https://openai.com/blog/gpt-2-6-month-follow-up/) and [final post](https://www.openai.com/blog/gpt-2-1-5b-release/)

## Reformer

Paper: [Reformer: The Efficient Transformer](https://arxiv.org/pdf/2001.04451.pdf)

Code: https://github.com/google/trax/tree/master/trax/models/reformer

HF Doc: https://huggingface.co/transformers/model_doc/reformer.html

max_position_embeddings = 4096

## RoBERTa

Paper: [RoBERTa: A Robustly Optimized BERT Pretraining Approach](https://arxiv.org/pdf/1907.11692.pdf)

Code: https://github.com/pytorch/fairseq/tree/master/examples/roberta

HF Doc: https://huggingface.co/transformers/model_doc/roberta.html

max_position_embeddings = 512

## TAPAS

Paper: [TAPAS: Weakly Supervised Table Parsing via Pre-training](https://www.aclweb.org/anthology/2020.acl-main.398.pdf)

Code: https://github.com/google-research/tapas

HF Doc: https://huggingface.co/transformers/model_doc/tapas.html

max_position_embeddings = 1024

## Transformer XL

Paper: [Transformer-XL: Attentive Language Models Beyond a Fixed-Length Context](https://arxiv.org/pdf/1901.02860.pdf)

Code: https://github.com/kimiyoung/transformer-xl

HF Doc: https://huggingface.co/transformers/model_doc/transformerxl.html

## XLM

Paper: [Cross-lingual Language Model Pretraining](https://arxiv.org/pdf/1901.07291.pdf)

Code: https://github.com/facebookresearch/XLM/

HF Doc: https://huggingface.co/transformers/model_doc/xlm.html

max_position_embeddings = 512

## XLNet

Paper: [XLNet: Generalized Autoregressive Pretraining for Language Understanding](https://arxiv.org/pdf/1906.08237.pdf)

Code: https://github.com/zihangdai/xlnet/

HF Doc: https://huggingface.co/transformers/model_doc/xlnet.html

max_position_embeddings = ?


# Links

LONG RANGE ARENA: A BENCHMARK FOR EFFICIENT TRANSFORMERS

* https://arxiv.org/pdf/2011.04006.pdf