# Haystack

https://github.com/deepset-ai/haystack

With Haystack it is possible to use a [retriever](https://haystack.deepset.ai/docs/latest/retrievermd) that, given a set of documents/texts previously splitted into paragraphs (this is optional), it filters the pieces of text that are likely to contain the answer. The retrievers available are:

* BM25
* TF-IDF
* Embedding
* DPR

# DPR

Paper: [Dense Passage Retrieval for Open-Domain Question Answering](https://arxiv.org/pdf/2004.04906.pdf)

Code: https://github.com/facebookresearch/DPR

HF Doc: https://huggingface.co/transformers/model_doc/dpr.html

max_position_embeddings = 512 (?)

# TAPAS

Paper: [TAPAS: Weakly Supervised Table Parsing via Pre-training](https://www.aclweb.org/anthology/2020.acl-main.398.pdf)

Code: https://github.com/google-research/tapas

HF Doc: https://huggingface.co/transformers/model_doc/tapas.html

max_position_embeddings = 1024

# Multi-lingual models

https://huggingface.co/transformers/multilingual.html

# Links

[LONG RANGE ARENA: A BENCHMARK FOR EFFICIENT TRANSFORMERS](https://arxiv.org/pdf/2011.04006.pdf)