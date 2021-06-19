This page shows a list with some solutions or approaches to make transformers able to deal with large inputs (that is, > 512 tokens at least), making them more efficient, reducing the self-attention mechanism of the transformers (O(n^2)) which makes it difficult to scale to long inputs. 

# Some readings

[Hugging Face Reads, Feb. 2021 - Long-range Transformers](https://huggingface.co/blog/long-range-transformers)

[Understanding BigBird's Block Sparse Attention](https://huggingface.co/blog/big-bird)

[Efficient Transformers: A Survey](https://arxiv.org/pdf/2009.06732.pdf)

# BigBird

Paper: [Big Bird: Transformers for Longer Sequences](https://arxiv.org/pdf/2007.14062.pdf)

Code: https://github.com/google-research/bigbird

HF Doc: https://huggingface.co/transformers/model_doc/bigbird.html

max_position_embeddings = 4096

BigBird is a new self-attention scheme that has complexity of O(n), which allows for sequence lengths of up to 4,096 items

"Right now, BigBird is encoder only so it doesn't generate text. Causal attention with the global memory is a bit weird, but we could probably do it. GPT-3 is only using a sequence length of 2048. In most of our paper, we use 4096, but we can go much larger 16k+. Of course, we don't nearly have as many parameters as GPT-3, so our generalization may not be as good." - Philip Pham

BigBird is just an attention mechanism and could actually be complementary to GPT-3.

# Longformer

Paper: [Longformer: The Long-Document Transformer](https://arxiv.org/pdf/2004.05150.pdf)

Code: https://github.com/allenai/longformer

HF Doc: https://huggingface.co/transformers/model_doc/longformer.html

max_position_embeddings = 4096

# Performer

Paper: [Rethinking Attention with Performers](https://arxiv.org/pdf/2009.14794.pdf)

# Reformer

Paper: [Reformer: The Efficient Transformer](https://arxiv.org/pdf/2001.04451.pdf)

Code: https://github.com/google/trax/tree/master/trax/models/reformer

HF Doc: https://huggingface.co/transformers/model_doc/reformer.html

max_position_embeddings = 4096

# Transformer XL 

(not a checkpoint for Q&A)

Paper: [Transformer-XL: Attentive Language Models Beyond a Fixed-Length Context](https://arxiv.org/pdf/1901.02860.pdf)

Code: https://github.com/kimiyoung/transformer-xl

HF Doc: https://huggingface.co/transformers/model_doc/transformerxl.html