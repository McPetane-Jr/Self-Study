# Llama Documentation

## Erin's conversation

### llama.cpp Build and Environment

The benchmark uses the GNU competition-specific llama.cpp v0.6.0 package built through Nix with GNU 16.2.0.

The initial `nix flake show` command encountered an unrelated ExaHyPE2 configuration issue. We bypassed this by querying the available package names directly using `nix eval`.

The llama.cpp package was built using `nix build .#llama-cpp-scc`, with an output link created at `~/uwc-gcroots/llama-cpp-scc`.

The build supports modern CPU instruction sets intended to accelerate vector and matrix operations.

The executables were verified on the head node and both compute nodes. The shared filesystem allows all nodes to access the same software and model files.

The Intel build has not yet been compared against the GNU build. The exact source revision must also be recorded from the Nix package configuration for final provenance.


### Model Preparation and Verification

Three official GGUF files were downloaded:

- `gemma-3-4b-it-f16.gguf`
- `gemma-3-4b-it-Q4_K_M.gguf`
- `mmproj-model-f16.gguf`

The F16 model serves as the original model for Tests 1 and 2. The supplied Q4_K_M model and F16 multimodal projector are reserved for Test 3.

All three files were verified against the organisers' SHA256 checksums. This confirms that the files match the expected official models and have not been corrupted or modified.

The models are stored in `~/uwc-nix-work/llama/models/`, which is accessible across the cluster through the shared filesystem.

The original model files are preserved unchanged.

### Model Quantisation

Six candidate quantisations were generated from the official Gemma 3 4B F16 model using the standard llama.cpp `llama-quantize` executable.

The generated formats were Q8_0, Q6_K, Q5_K_M, Q4_K_M, Q4_K_S and Q3_K_M.

Quantisation reduces the numerical precision and storage requirements of model weights. This reduces memory traffic during inference and can improve token generation throughput.

However, aggressive quantisation may reduce model quality. The final model will therefore be selected using both inference throughput and the competition's perplexity-adjusted scoring formula.

Quantisation was performed through Slurm using one node, one process and 16 CPU threads.

SHA256 checksums and individual reproduction recipes were generated for every candidate. The generated Q4_K_M model also matched the checksum of the supplied Q4_K_M model.

No final quantisation has been selected yet. The original F16 model remains unchanged.

### Test 1 — Individual Sequence Inference

Test 1 uses `llama-bench` to measure prompt processing and token generation performance on a single node.

The preliminary baseline configuration uses the official F16 model, 16 CPU threads, 1024 prompt tokens and 256 generated tokens. GPU offloading is disabled because the cluster uses CPU-based inference.

The original F16 model provides a reference against which quantised models can be compared.

Prompt processing is generally more computationally intensive, while single-sequence token generation is primarily limited by memory bandwidth.

The baseline command was prepared during the night shift, but its completion and numerical results remain unconfirmed.

Further experiments will compare the six quantised models and investigate thread counts, batch sizes and other permitted runtime settings.

### Test 2 — Batched Inference

Test 2 uses `llama-batched-bench` to measure the throughput of multiple simultaneous sequences on one node.

Batching improves hardware utilisation by allowing model weights to be reused across multiple sequences, increasing arithmetic intensity.

The preliminary F16 configuration uses:

- 16 generation threads
- 16 batch processing threads
- Context capacity of 17408 tokens
- Logical batch size of 2048
- Physical microbatch size of 512
- Prompt lengths of 512 and 4096 tokens
- Generation length of 256 tokens
- Parallel sequence counts of 1, 2 and 4

The context capacity was calculated as 4 × (4096 + 256), allowing four sequences to accommodate the longest preliminary workload.

Warnings concerning GPU availability and a control-looking token did not prevent execution.

The model loaded successfully, but the final baseline results still require verification.

Further optimisation will investigate model quantisation, thread counts, batch sizes, Flash Attention and KV cache precision, subject to the official competition rules.


### Test 3 — Distributed Vision Inference

Test 3 uses llama-server to answer questions about document images using the supplied Gemma 3 4B Q4_K_M model and F16 multimodal projector.

The cluster uses model replication rather than distributing individual model layers across nodes. Each node runs an independent model instance, allowing separate document questions to be processed concurrently.

A load balancer provides a single endpoint and distributes incoming requests across the servers without modifying their contents.

This architecture reduces inter-node communication because the individual questions are independent.

Server deployment, load balancing and preliminary synthetic testing were completed during the night shift.

The official benchmark remains outstanding. Final validation must confirm successful processing of all 100 requests, acceptable ANLS accuracy, enabled server metrics and compliance with the supplied model restrictions.

The exact server launch commands and load-balancer configuration must be recovered from the remaining T3 documentation or existing cluster files.

------