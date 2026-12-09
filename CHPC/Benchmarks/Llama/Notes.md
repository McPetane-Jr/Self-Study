# Llama 

## Goal
The goal is to build the fastest AI interface system without sacrifising the intelligence of the model.

### Tests
How fast the cluster can:
1. Run the AI model
2. Process prompts
3. Generate responses

T1: Tests speed of a single user's request (1 node, **weighs 20%**)
T2: Test speed of mulitple users at the same time (1 node, **weighs 30%**)
T3: Testing its ablility to answer questions about images and docs (Entire cluster, **Weighs 40%**)

Interview: Understanding our decisions (**weighs 10%**)

---

## How it works
```mermaid

flowchart TD
    A["<b>You Send a Prompt</br><br/>Why is the sky blue"]
    B["<b>Prefill (PP)</br><br/>The model processes the input tokens"]
    C["<b>Decode (TG)</br><br/>The model generates new tokens, one at a time"]
    D["<b>Response</br><br/>Because God did"]
    A --> B --> C --> D

```

### Processes
- **Prefill**: Used for reading and understanding the question. Many tokens can be processed in parallel.
- **Decode**: Generate: Generating the response. Each new token depends on the previous so its sequential.

#### Bottlenecks
- **Prefill**: Computational performance
```text
Generating each new token requires performing mathematical operations involving billions of weights. For single-user generation, the CPU repeatedly needs to retrieve much of this weight data from RAM.
```
- **Decode** (single user): Memory Bandwith
```text

```
- **Batched Inteference**: Compute, memory bandwith and cached capacity

## What Llama.cp is
It's an **engine** that runs an AI model.

- **Llama.cp**: The engine that runs the AI model
- **Gemma 3 4B**: The AI model 
- **GGUF**: Format storing model
- **Cluster**: The hardware executing the calculations

The AI model (Gemma 3 4B) has ~4 billion parameters. These **parameters** are numerical weights that are used to perform calculations that describe what the model should produce (output).

## Quantization -- Biggest Optimization Opportunity
The original model is stored in **F16** . This means its weights 16 bits of precision
**We dont need that much precision to produce good answers**

F16- represents the highest precision (16**2 represented values) (kinda like the closest value from the original weight if you divive the space by 16)
Q8- represents 8bit quantized weight which the 2nd most precise
Q4- 3rd most precise
q2- Least precise (makes the least )

### Example
Say bandwith = 100 GB/s

| Format | Theoretical Size | Idealized Generation Speed |
| --- | --- | --- |
| F16 | 8 GB  | 12.5 tokens/s | slowest but most precise
| Q8 | 4 GB | 25 tokens/s | slower but more precise
| Q4 | 2 GB | 50 tokens/s | Faster but less precise
| Q2 | 1 GB | 100 tokens/s | Fastest but least precise

**By reducing the precision, we reduce the amount of data that needs to travel between RAM and the CPU.**

- So we fotta know our cluster's bandwith?

Quantization introduces decoding overhead, and CPU instruction support also affects performance.

For T1 and T2, we can use the standard llama-quantize tool to create different versions of our model.

---
---
---
---

# AI Notes Response: 

# **llama.cpp — Competition study guide**

The easiest way to understand this benchmark is that **you are competing to build the fastest AI inference system without sacrificing the intelligence of the model.**

Unlike HPL, where we are solving a large system of linear equations, llama.cpp is testing how efficiently our cluster can run an AI model, process prompts and generate responses.

There are three main things we are testing:

| Test      | What we're testing                            | Hardware      | Weight |
| --------- | --------------------------------------------- | ------------- | ------ |
| T1        | Speed of a single user's AI request           | 1 node        | 20%    |
| T2        | Speed of multiple simultaneous users          | 1 node        | 30%    |
| T3        | Answering questions about images of documents | Whole cluster | 40%    |
| Interview | Understanding our decisions                   | —             | 10%    |

## **1. Understanding how an AI model works**

When you send ChatGPT a message, two major computational processes happen.

**User prompt**

What is the derivative of x²?

**Prefill (PP)**

The model processes the input tokens.

**Decode (TG)**

The model generates new tokens, one at a time.

The derivative is 2x.

**Prefill:** Reading and understanding your question. Many input tokens can be processed in parallel.

**Decode:** Generating the response. Each new token depends on the preceding tokens, making this process more sequential.

These two processes have different hardware bottlenecks.

| Process              | Primary bottleneck                           |
| -------------------- | -------------------------------------------- |
| Prefill              | Computational performance                    |
| Decode (single user) | Memory bandwidth                             |
| Batched inference    | Compute, memory bandwidth and cache capacity |

## **2. What is llama.cpp?**

llama.cpp is the engine that runs the AI model. It is not the AI model itself.

Think of it like this:

- **llama.cpp:** The engine.
- **Gemma 3 4B:** The AI model.
- **GGUF:** The file format storing the model.
- **Our cluster:** The hardware executing the calculations.

Gemma 3 4B contains approximately four billion parameters. These parameters are essentially numerical weights used in mathematical operations to determine what the model should output.

Every time the model generates a token, it needs to access a large proportion of these weights.

That is why moving data from RAM to the CPU is so important.

## **3. Quantization — our biggest optimization opportunity**

The original model is stored in F16, meaning its weights use 16 bits of precision.

However, we don't necessarily need that much precision to generate good answers.

### **Approximate weight storage for 4 billion parameters**

**F16**

8 GB

**Q8**

4 GB

**Q6**

3 GB

**Q4**

2 GB

**Q2**

1 GB

Theoretical weight sizes, excluding metadata, mixed precision and quantization overhead.

By reducing the precision, we reduce the amount of data that needs to travel between RAM and the CPU.

This can significantly increase token generation speed.

However, reducing precision too much makes the model less accurate.

For T1 and T2, we can use the standard `llama-quantize` tool to create different versions of our model.

Good candidates to investigate are Q8_0, Q6_K, Q5_K_M and Q4_K_M.

**The goal is not to create the smallest model. It is to create the fastest model that retains sufficient quality.**

## **4. What is perplexity?**

Perplexity measures how well a model predicts text. Lower perplexity is better.

The competition uses the following scoring formula:

\\[ \text{Score}=\text{Speed}\times \min\left(1,\frac{PPL\_{\text{baseline}}}{PPL\_{\text{ours}}}\right)^{7.3} \\]

The exponent of 7.3 makes quality extremely important.

### **Interactive scoring example**

Inference speed

**200 tokens/s**

Increase in perplexity

**10%**

Final score (before normalization)

# **99.7**

Score lost to quality

# **50.1%**

For example, a model running at 200 tokens/s with 10% worse perplexity scores approximately 100.

A model running at 150 tokens/s with unchanged perplexity scores 150.

The slower model wins.

# **5. Test 1 — Single-user performance**

T1 uses `llama-bench`.

It measures how quickly the model can handle one user's request.

There are two separate tiers.

**T1-a — Prompt processing**

Tests how quickly the CPU processes a large prompt.

**T1-b — Token generation**

Tests how quickly the model generates tokens sequentially.

### **How we'll run it**

We will build llama.cpp, prepare our quantized model and configure the runtime flags for each tier.

An illustrative manual test would look like:

```
llama-bench -m model.gguf -p 1024 -n 0 -t 16
```

And for generation:

```
llama-bench -m model.gguf -p 0 -n 256 -t 16
```

These are practice commands. The official scoring script controls the blocked workload flags during submission.

### **What limits T1?**

T1-a is primarily compute-bound, whereas T1-b is typically memory-bandwidth-bound.

For T1-b, imagine that the model requires reading 4 GB of weights per generated token, and our CPU has 100 GB/s of sustained memory bandwidth.

The approximate bandwidth-limited speed would be:

$$
\frac{100\text{ GB/s}}{4\text{ GB/token}} = 25\text{ tokens/s}
$$
Halving the model size could theoretically double that speed.

This is a simplified upper-bound estimate, ignoring other overheads.

# **6. Test 2 — Multiple-user performance**

T2 uses `llama-batched-bench`.

Imagine that instead of one person using ChatGPT, eight people are using it simultaneously.

Instead of loading the same weights separately for every user, we can reuse the weights while processing multiple sequences.

This is called batching.

| Tier | Prompt per user | Generated per user |
| ---- | --------------- | ------------------ |
| T2-a | 512 tokens      | 256 tokens         |
| T2-b | 4096 tokens     | 256 tokens         |

The main difference is that T2-b has a much longer context.

### **What is the KV cache?**

The KV cache is the model's working memory of previously processed tokens.

Instead of recalculating information about previous tokens every time it generates a new one, it stores intermediate attention calculations in memory.

The problem is that each user needs their own sequence state.

### **KV cache workload calculator**

### Total Logical Tokens Across Sequences (8 Users)

**34,816 tokens**

$$
8 \times (4096 + 256) = 34,816
$$

> *Note: Actual KV cache memory usage depends on the model architecture, attention windows, and cache precision.*

### **What limits T2?**

- Too many users increase memory consumption.
- Longer prompts increase attention calculations.
- The KV cache can become expensive to access.
- Too small a batch wastes computational capacity.
- Too large a batch can reduce performance or cause an out-of-memory error.

We need to find the sweet spot between parallelism and memory consumption.

# **7. What did the mentor mean by configuring T1 and T2?**

He was referring to tuning llama.cpp specifically for our hardware.

Our cluster has three nodes with 16 physical CPU cores per node. T1 and T2 are restricted to one node, so we need to make the best possible use of that node.&#x20;

The important configuration options include:

| Option       | What it controls                           |
| ------------ | ------------------------------------------ |
| `-t`         | CPU threads used for inference             |
| `-tb`        | Threads used for batch processing          |
| `-b`         | Logical token batch size                   |
| `-ub`        | Physical token microbatch size             |
| `-fa`        | Flash Attention                            |
| `-ctk`       | Precision of the key cache                 |
| `-ctv`       | Precision of the value cache               |
| `-npl`       | Parallel sequences in batched benchmarking |
| CPU affinity | Which CPU cores execute the work           |
| Quantization | Precision and storage of model weights     |

The exact available values and permitted flags must be checked against the pinned release and scoring script.

### **Why wouldn't we simply use all the threads?**

More threads do not automatically mean better performance.

If 16 cores already saturate the memory bandwidth, adding more threads may introduce additional contention without increasing throughput.

#### **Illustrative thread scaling**

Conceptual illustration, not measured results from our cluster.

We should test 4, 8, 12 and 16 threads, and potentially SMT threads if available.

We can also optimize the build for our processor's supported instruction sets, such as AVX-512, where supported.

### **What is Flash Attention?**

Flash Attention is a more memory-efficient way of performing attention calculations.

It reduces unnecessary movement of intermediate data through memory.

This could be particularly beneficial for T2-b because it has a much longer prompt.

### **What is KV cache quantization?**

Just as we can reduce the precision of model weights, we can reduce the precision of the KV cache.

This can reduce memory usage and improve performance, but it can also affect quality.

That is why the organizers measure perplexity using each tier's own Flash Attention and KV cache settings.

# **8. What is score.sh?**

This is probably what Lokwe was trying to explain.

`score.sh` is a shell script provided by the organizers that automates the official benchmarking process.

Instead of manually running every benchmark, calculating perplexity and calculating scores, the script handles those steps.

**config.yaml**

Our model, cores and tuning choices per tier

**score.sh**

**llama-bench**

T1-a and T1-b

**llama-batched-bench**

T2-a and T2-b

**llama-perplexity**

Evaluate model quality for each tier

**Calculate scores and save results**

Our job is essentially to provide the best configuration possible.

For example, we might decide that T1-a benefits from one thread configuration, whereas T1-b benefits from another.

The script runs the tests using those configurations.

**One important distinction:** according to the README, T1 and T2 use `score.sh`, whereas T3 uses `serve_bench.py`. Lokwe may have been referring to the overall scoring system or an additional wrapper script.

We haven't seen the actual scoring scripts yet, so their exact invocation and configuration syntax are not confirmed.

# **9. Test 3 — Vision inference across the cluster**

This is where the JSON objects Lokwe mentioned come into play.

T3 is much closer to running an actual commercial AI service.

The organizers will send us images of documents and ask our model questions about them.

Question

**What is the total invoice amount?**

Expected model response

**R600**

The model needs to understand both the image and the question.

That is why we have two model files:

| File                        | Purpose                                    |
| --------------------------- | ------------------------------------------ |
| `gemma-3-4b-it-Q4_K_M.gguf` | Language model                             |
| `mmproj-model-f16.gguf`     | Vision processing and projection component |

The vision component converts image information into representations that the language model can process.

Unlike T1 and T2, we cannot change these model files.

## **10. What did he mean by JSON requests?**

When you use an AI chatbot, your message is typically sent to a server in a structured format.

JSON is one such format.

The organizers will send something similar to this:

```
{
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "What is the total invoice amount?"
        },
        {
          "type": "image_url",
          "image_url": {
            "url": "data:image/jpeg;base64,..."
          }
        }
      ]
    }
  ],
  "max_tokens": 32,
  "temperature": 0
}
```

The image is encoded as Base64 text so it can be transported inside the JSON request.

Our server receives the request, processes the image and question, generates an answer and sends back another JSON object.

```
{
  "choices": [
    {
      "message": {
        "content": "R600"
      }
    }
  ]
}
```

This is essentially how an AI API works.

We do not have to write the AI server ourselves. `llama-server` already implements this functionality.

We also cannot modify the incoming requests to make them easier to process.

## **11. How we'll use all three nodes for T3**

Because every question is independent, we don't necessarily need MPI or to split the model across nodes.

Instead, we can run an independent copy of the model on each node and distribute requests between them.

Proposed architecture: three independent model replicas behind one load balancer.

The scoring script only needs one URL. It doesn't need to know which node actually answers the question.

We can use something like HAProxy or Nginx as our load balancer.

The load balancer forwards each request unchanged to an available server.

### **How we'll start the servers**

An illustrative starting configuration on each node would be:

```
llama-server \
  -m gemma-3-4b-it-Q4_K_M.gguf \
  --mmproj mmproj-model-f16.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  -t 16 \
  -np 4 \
  -c 8192 \
  --metrics
```

Here:

- `-t 16` uses 16 CPU threads for generation.
- `-np 4` allows four parallel processing slots.
- `-c 8192` configures the total context capacity.
- `--metrics` exposes performance statistics required by the organizers.

These are starting values for testing, not an optimized configuration.

We can use Slurm to allocate the nodes and launch the servers, then start the load balancer and run the scoring script from the head node.

### **Why is this different from HPL?**

HPL requires nodes to cooperate on one large mathematical problem, constantly exchanging information through MPI.

T3 allows each node to solve completely independent problems.

This is called **embarrassingly parallel computing**.

It means we can potentially achieve much better scaling across nodes because very little communication is required between them.

# **12. What limits T3?**

| Bottleneck       | Why it matters                                           |
| ---------------- | -------------------------------------------------------- |
| Image processing | Every document must be processed by the vision component |
| CPU performance  | Determines how quickly prompts and images are processed  |
| Memory bandwidth | Determines how quickly weights can be accessed           |
| KV cache         | Multiple concurrent requests consume memory              |
| Load balancing   | Poor distribution can leave some nodes idle              |
| Parallel slots   | Too few limit throughput; too many create contention     |
| Network          | Images and requests must be transported between nodes    |
| Accuracy         | Falling below the required threshold results in zero     |
| Reliability      | Even one failed request fails the run                    |

The important distinction is that we are not trying to minimize the response time of one user. We are trying to maximize the total number of questions answered per minute.

For example:

| Setup         | Time for 100 questions | Score               |
| ------------- | ---------------------- | ------------------- |
| One server    | 20 min                 | 5 questions/min     |
| Two servers   | 10 min                 | 10 questions/min    |
| Three servers | 7 min                  | 14.29 questions/min |

These are hypothetical results illustrating scaling.

The accuracy must also be at least 95% of the organizers' baseline ANLS score.

# **13. Our competition-day workflow**

1. **Build llama.cpp**

   Use the required commit and optimize compilation for our CPUs without modifying source code.
2. **Prepare quantized models**

   Create several versions from the official F16 model and record every command in the recipe.
3. **Establish a baseline**

   Run the official model and measure initial performance and perplexity.
4. **Tune T1**

   Experiment with thread counts, model quantization, CPU affinity and runtime flags.
5. **Tune T2**

   Experiment with batch sizes, parallel sequences, Flash Attention and KV cache precision.
6. **Run score.sh**

   Evaluate our configurations and retain the highest valid scores.
7. **Establish a T3 baseline**

   Start one vision-enabled llama-server and verify that it answers requests correctly.
8. **Scale T3**

   Start servers across all three nodes, configure the load balancer and tune concurrency.
9. **Run serve_bench.py**

   Measure throughput, accuracy and reliability.
10. **Submit**

    Preserve the final results, configurations, model recipe and serving documentation.

# **14. Interview revision**

Flashcard 1 of 12

Interview preparation

## **Why is token generation memory-bandwidth-bound?**

Reveal answer

&#x20;Previous

Next&#x20;

## **The main things to remember while walking**

**T1:** How fast can one node serve one user?

**T2:** How fast can one node serve multiple users?

**T3:** How fast can our entire cluster answer questions about images?

**Quantization:** Reduce the size of the model without sacrificing too much quality.

**Prefill:** Compute-intensive.

**Decode:** Generally memory-bandwidth-intensive for single-user inference.

**KV cache:** Saves previous attention calculations but consumes memory.

**score.sh:** Automates standard benchmark scoring.

**llama-server:** Turns our model into an accessible AI service.

**Load balancer:** Distributes the workload across our three nodes.

Ultimately, this benchmark is testing our understanding of CPU performance, memory bandwidth, parallelism, numerical precision and distributed systems — all through the practical application of running an AI model.


---
---


A **token is a small unit of information that an AI model processes.** It can be an entire word, part of a word, a number, a punctuation mark or even a space.

LLMs do not directly read sentences the way humans do. They first break text into tokens through a process called **tokenization**.

## **1. What does tokenization look like?**

Suppose you send the following prompt:

**"What is the derivative of x²?"**

What

&#x20;is

&#x20;the

&#x20;derivative

&#x20;of

&#x20;x

²

?

8 tokens in this illustrative example. Exact tokenization depends on the model.

More complicated words can be broken into multiple tokens.

Unbelievable

Un

believ

able

Illustrative split into three tokens.

Each token is then represented by a numerical ID, which the model converts into a vector of numbers for mathematical processing.

## **2. How does the model generate tokens?**

An LLM is fundamentally a next-token prediction system.

Suppose the prompt is:

"The capital of South Africa is"

The model calculates a probability distribution over possible next tokens.

Illustrative next-token probabilities

&#x20;Pretoria

75%

&#x20;Cape

15%

&#x20;Bloem

8%

&#x20;Johannesburg

2%

It selects a token, adds it to the sequence, and repeats the process until it finishes its response.

This is why generating tokens is sequential: the next token depends on the previous ones.

## **3. How big is a token?**

As a rough rule of thumb for English:

| Tokens | Approximate words |
| ------ | ----------------- |
| 1      | 0.75              |
| 100    | 75                |
| 256    | 192               |
| 512    | 384               |
| 1024   | 768               |
| 4096   | 3072              |

These are estimates, not fixed conversions.

## **4. How does this relate to our benchmark?**

Now the tiers should make more sense.

| Tier | What the model is doing                                                            |
| ---- | ---------------------------------------------------------------------------------- |
| T1-a | Reading 1024 tokens                                                                |
| T1-b | Generating 256 tokens                                                              |
| T2-a | Reading 512 and generating 256 tokens per user                                     |
| T2-b | Reading 4096 and generating 256 tokens per user                                    |
| T3   | Processing image and text inputs and generating up to 32 answer tokens per request |

If our model generates 256 tokens in 8 seconds, its generation speed is:

\\[ \frac{256}{8}=32\text{ tokens/s} \\]

That is what we are trying to maximize.

## **5. How can images have tokens?**

For T3, the vision component divides an image into patches and converts visual information into numerical representations that the language model can process as visual tokens.

Original image

Image patches

Visual tokens

The model can then process both the document and the question together.

## **6. Why are tokens computationally expensive?**

Gemma 3 4B has approximately four billion parameters.

Generating each new token requires performing mathematical operations involving billions of weights. For single-user generation, the CPU repeatedly needs to retrieve much of this weight data from RAM.

This is precisely why:

- **Quantization** helps by reducing the amount of weight data transferred.
- **Memory bandwidth** determines how quickly that data can be transferred.
- **Batching** allows multiple users to benefit from shared weight accesses.
- **The KV cache** avoids repeating previous attention calculations.

**The key thing to remember:** a token is the fundamental unit of information an LLM processes. Tokens per second measures how quickly our hardware performs that processing.

---





