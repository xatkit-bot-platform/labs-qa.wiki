# Cosas

Since self-attention can link (or "attend") each item in the sequence to every other item, the computational and memory complexity of self-attention is O(n^2), where n is the maximum sequence length that can be processed. This puts a practical limit on sequence length, around 512 items, that can be handled by current hardware. (BERT's maximum length is 512 tokens)

## ALBERT

Paper: https://arxiv.org/pdf/1909.11942.pdf

Code: https://github.com/google-research/ALBERT

HF Doc: https://huggingface.co/transformers/model_doc/albert.html

max_position_embeddings = 512

## 

Paper: 

Code: 

HF Doc: 

max_position_embeddings = 

## 

Paper: 

Code: 

HF Doc: 

max_position_embeddings = 

## 

Paper: 

Code: 

HF Doc: 

max_position_embeddings = 

## 

Paper: 

Code: 

HF Doc: 

max_position_embeddings = 

## 

Paper: 

Code: 

HF Doc: 

max_position_embeddings = 

## 

Paper: 

Code: 

HF Doc: 

max_position_embeddings = 

# Language models for large inputs

## Haystack

https://github.com/deepset-ai/haystack

With Haystack it is possible to use a [retriever](https://haystack.deepset.ai/docs/latest/retrievermd) that, given a set of documents/texts previously splitted into paragraphs (this is optional), it filters the pieces of text that are likely to contain the answer. The retrievers available are:

* BM25
* TF-IDF
* Embedding
* DPR

## BigBird

Paper: https://arxiv.org/pdf/2007.14062.pdf

Code: https://github.com/google-research/bigbird

BigBird is a new self-attention scheme that has complexity of O(n), which allows for sequence lengths of up to 4,096 items

"Right now, BigBird is encoder only so it doesn't generate text. Causal attention with the global memory is a bit weird, but we could probably do it. GPT-3 is only using a sequence length of 2048. In most of our paper, we use 4096, but we can go much larger 16k+. Of course, we don't nearly have as many parameters as GPT-3, so our generalization may not be as good." - Philip Pham

BigBird is just an attention mechanism and could actually be complementary to GPT-3.

## Longformer

Paper: https://arxiv.org/pdf/2004.05150.pdf

Code: https://github.com/allenai/longformer
# Links

LONG RANGE ARENA: A BENCHMARK FOR EFFICIENT TRANSFORMERS

* https://arxiv.org/pdf/2011.04006.pdf