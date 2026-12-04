# Implementation Checklist

Build the application yourself using `PROJECT_BRIEF.md`.

## Initial setup

- [ ] Read the project specification.
- [ ] Review the architecture and data model.
- [ ] Create a Python virtual environment.
- [ ] Install and pin the required dependencies.
- [ ] Configure credentials through environment variables.
- [ ] Review the data privacy and security requirements.

## Project acceptance criteria

- [ ] Extracts hidden states across all intermediate layers for user-supplied contrastive pairs within 30 seconds for 50 pairs on 4GB VRAM
- [ ] Calculates and normalizes layer-wise steering vectors using both Mean-Difference and PCA methods
- [ ] Persists extracted vectors with layer indices and metadata to PostgreSQL with pgvector
- [ ] Applies activation addition hook exclusively to user-specified target layers (e.g., layers 8 through 16) during generation
- [ ] Supports dynamic steering coefficient alpha ranging from -5.0 to +5.0
- [ ] Ensures hook cleanly unregisters upon generation completion or exception to prevent GPU memory leaks
- [ ] Reports output perplexity computed against the base model for every steered completion
- [ ] Measures semantic similarity against unsteered baseline using Sentence-Transformers embedding cosine distance
- [ ] Returns a JSON validation payload indicating whether steering crossed the threshold into degenerate repetition or gibberish
- [ ] FastAPI service exposes typed endpoints validating inputs via Pydantic v2 schemas
- [ ] Layer sensitivity profiling endpoint benchmarks alphas from -2.0 to +2.0 across all layers and returns optimal intervention bounds
- [ ] Execution latency per generation request stays below 1.5x of baseline unsteered generation time
- [ ] Set up local model runtime with Hugging Face Transformers loading Qwen-2.5-1.5B or SmolLM2-1.7B in bfloat16/float32
- [ ] Write PyTorch hook utilities to intercept residual stream activations at every decoder layer
- [ ] Implement Mean-Difference vector extraction across 30 contrastive prompt pairs
- [ ] Verify vector mathematical validity (non-zero L2 norm, directional consistency)
- [ ] Implement forward hook injector with thread-safe activation addition and cleanup guards
- [ ] Build perplexity evaluation and Sentence-Transformers semantic drift scoring modules
- [ ] Develop FastAPI endpoints for extraction, steered generation, and parameter sweeping
- [ ] Containerize service with Docker Compose and verify end-to-end steering on sample concepts (Formality, Sycophancy)
- [ ] Unit tests for PyTorch forward hook registration, verification that hooks detach properly after exceptions
- [ ] Vector extraction math tests verifying correct tensor dimensionality, L2 normalization, and deterministic output
- [ ] Regression test ensuring steering with alpha = 0.0 yields identical tokens to unhooked baseline generation
- [ ] Degeneracy detection tests asserting the system flags high-perplexity (> 50.0) gibberish when alpha is set excessively high
- [ ] API integration tests checking request validation, error responses for invalid layer indices, and database transaction rollbacks
- [ ] Containerize FastAPI application and PyTorch dependencies using official PyTorch CUDA base image (or CPU fallback)
- [ ] Configure Docker Compose with one service container and one PostgreSQL 16 container with pgvector extension enabled
- [ ] Use Hugging Face cache mounting to avoid re-downloading model weights across container restarts
- [ ] Provide a single Makefile command (`make run`) for local development and a docker-compose.prod.yml for self-hosted GPU VM deployment

## Before completion

- [ ] Implement the planned MVP features.
- [ ] Add unit and integration tests.
- [ ] Run the test suite.
- [ ] Measure the evaluation metrics in the brief.
- [ ] Record actual results and known limitations.
- [ ] Document setup and deployment.
- [ ] Update the README to reflect the implemented features.
- [ ] Add only verified outcomes to your resume.
