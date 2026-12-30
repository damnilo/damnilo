# Danilo Nikić

CS student at the University of Novi Sad. I build ML systems from the ground up: custom CUDA kernels, models without frameworks, and ML compilers.

Final-year BSc student looking for Summer 2027 research and engineering internships in efficient ML, GPU computing, and ML compilers.

## Featured work

| Project | What it is | Result |
|---|---|---|
| [**GPT-2 from scratch**](https://github.com/damnilo/GPT-2-From-Scratch-Cpp) | A GPT-style language model in C++20 with no PyTorch or TensorFlow: byte-level BPE tokenizer, tensor library, transformer, AdamW. Custom CUDA kernels for the forward and backward pass, next to a cuBLAS path. | Generation on a Tesla T4: **2257.62 vs 1960.54 tokens/s** for the custom kernels vs cuBLAS (width 32, 3 layers) |
| [**GTSRB traffic signs from scratch**](https://github.com/damnilo/GTSRB-Detection-from-Scratch-Cpp) | A CNN written in C++ (im2col + GEMM convolution, pybind11 bindings to Python). Custom CUDA kernels for the forward and backward pass. | **96.49 ± 0.41%** official test accuracy (5 seeds, 20 epochs); CUDA inference at **27,096 img/s** on a Tesla T4 |
| [**Mini ML Compiler**](https://github.com/damnilo/Mini-ML-Compiler) | `torch.fx` → typed SSA graph → elementwise and row-reduction fusion → generated CUDA kernels compiled with NVRTC, for Transformer subgraphs such as bias + GELU + residual, LayerNorm and RMSNorm. | Interpreter and generated kernels are tested against PyTorch |
| [**DQN driving agent**](https://github.com/damnilo/DQN-Driving-Agent) | Double Dueling DQN (1D-CNN lidar encoder, GRU over a 4-frame stack, prioritized replay) that learns lane following in MetaDrive. | 100% greedy success on straight maps and on three curve layouts; peak held-out success 80% on the full map mix |

## Open-source contributions

- [**PyTorch PR #211278**](https://github.com/pytorch/pytorch/pull/211278) *(open, ready for maintainer review)*: return `NaN` with placeholder index `0` for floating-point `median`/`nanmedian` on an empty reduction dimension across CPU, CUDA, MPS, meta, autograd/forward-AD (including unbacked `SymInt`), and Inductor lowering.
- [**llama.cpp PR #34699**](https://github.com/ggml-org/llama.cpp/pull/34699) *(open)*: add `BF16` support for the CUDA `CLAMP` operator, tested 12/12 on a Tesla T4.

## Currently working on

- [**Mini-ML-Compiler**](https://github.com/damnilo/Mini-ML-Compiler): an ML compiler for Transformer subgraphs: fusion passes and CUDA code generation.
- [**Swept**](https://github.com/damnilo/Swept): a small statically typed language with a hand-written compiler in C that translates to C.

## Skills

- **Languages:** C++, Python, Java, SQL, TypeScript
- **ML and GPU:** CUDA, cuBLAS, NVRTC, OpenMP, PyTorch, NumPy, OpenCV, ONNX
- **Build and tools:** CMake, pybind11, Docker, GitHub Actions, Git, FastAPI, AWS (Lambda, API Gateway, DynamoDB, Cognito, CloudWatch)

## More projects

- [**Road objects in 3D**](https://github.com/damnilo/3D-Object-Perception): one dashcam to a map of cars, people and signs, with detection, depth and visual odometry.
- [**FirstContrib**](https://github.com/damnilo/Cursor-Hackathon) (hackathon, with a teammate): matches a beginner with a repository and turns it into a contribution plan.
- [**NaŠalter**](https://github.com/damnilo/AI4Society-Hackathon) (hackathon): takes a question about Serbian paperwork and returns the procedure, the documents and the counter. Addresses come from a table, not from the model.

## What I want to go deeper on

Kernels, not only the call into a library. Compilers that make ML code faster. Larger models that I still understand because I wrote them.

## Contact

- Email: [nikicdanilo06@gmail.com](mailto:nikicdanilo06@gmail.com)
- LinkedIn: [danilonikic](https://www.linkedin.com/in/danilonikic)
- Website: [damnilo.github.io](https://damnilo.github.io)
