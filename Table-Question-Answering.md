# TAPAS

Paper: [TAPAS: Weakly Supervised Table Parsing via Pre-training](https://www.aclweb.org/anthology/2020.acl-main.398.pdf)

Code: https://github.com/google-research/tapas

HF Doc: https://huggingface.co/transformers/model_doc/tapas.html

max_position_embeddings = 1024

input: question + table

output: list of coords + aggregation operator

aggregation_operators = {0: "NONE", 1: "SUM", 2: "AVERAGE", 3:"COUNT"}

Problem: Limited number of rows, columns and tokens 