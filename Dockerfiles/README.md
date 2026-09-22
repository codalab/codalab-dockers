# CPU images

Base CPU images for CodaLab and Codabench.

### Legacy Python 3.7

Dockerfile: [Dockerfile-py37](Dockerfile-py37)

DockerHub image: `codalab/codalab-legacy:py37`

Image containing Python 3.7 (with Anaconda 3-2019.07 libraries), R, C#

Python librairies: theano, Cython, numpy, scipy, scikit-learn, pandas, pyyaml, imutils and tensorflow.

The associated DockerHub image is `codalab/codalab-legacy:py37`

*NOTE: You have to run your script with `python3` not `python`*


### Legacy Python 3.9

Dockerfile: [Dockerfile-py39](Dockerfile-py39)

DockerHub image: `codalab/codalab-legacy:py39`

Image containing Python 3.9 (with Anaconda 3-2022.05 libraries), R, C#

Python librairies: theano, Cython, numpy, scipy, scikit-learn, pandas, pyyaml, imutils and tensorflow.

*NOTE: You have to run your script with `python3` not `python`*



### Legacy Python 3.12

Dockerfile: [Dockerfile-py312](Dockerfile-py312)

DockerHub image: `codalab/codalab-legacy:py312`

Image containing Python 3.12, R, C#
Python libraries: Cython, numpy, scipy, scikit-learn, pandas, pyyaml and imutils.


# GPU images

Docker images for submissions sent on GPU workers

### Legacy GPU Python 3

Dockerfile: [Dockerfile-gpu](Dockerfile-gpu)

DockerHub image: `codalab/codalab-legacy:gpu`

* Based on `tensorflow/tensorflow:latest-gpu-py3`
* Common Python librairies


### Legacy GPU Python 3.10

Dockerfile: [Dockerfile-gpu310](Dockerfile-gpu310)

DockerHub image: `codalab/codalab-legacy:gpu310`

* Based on `nvidia/cuda:12.4.1-cudnn-runtime-ubuntu20.04`
* Common Python librairies

# GPU images for LLM backends

`Dockerfile-gpu310` (CUDA 12.4, Python 3.10, torch 2.3.1) is enough for
**Transformers** submissions. Three other backends benefit from — or
require — a custom image that pre-bakes their runtime, because the
submission container runs on the worker **without setuid/setgid
capabilities** and with `/var/lib/apt` read-only (and the base is Ubuntu
20.04, whose apt repos are EOL). Everything a submission needs must come
from `pip` or already be baked into the image:

* **Ollama** can't run its `install.sh` (needs apt-installed `zstd`) — the
  server binary has to be baked in, or downloaded raw on every run.
* **llama.cpp** can't compile its CUDA extension on the worker (no `nvcc`,
  no toolchain) — the CUDA wheel has to be baked in, or it falls back to
  CPU-only.
* **vLLM** *can* `pip install` at run time, but re-downloading its
  multi-GB torch build on every submission wastes most of the time budget.


### vLLM

Dockerfile: [Dockerfile-vllm](Dockerfile-vllm)

Reference image: `moujar/codabench-gpu-vllm:0.6.3`

* Based on `codalab/codalab-legacy:gpu310`
* Pre-installs `vllm` (build arg `VLLM_VERSION`, default `0.6.3`) and its
  matching torch build, plus `huggingface_hub`

### llama.cpp

Dockerfile: [Dockerfile-llama_cpp](Dockerfile-llama_cpp)

Reference image: `moujar/codabench-llama_cpp:0.1`

* Multi-stage build: compiles `llama-cpp-python` with CUDA support
  (`nvidia/cuda:12.4.1-devel-ubuntu20.04`, build args
  `LLAMA_CPP_PYTHON_VERSION` and `CUDA_ARCHITECTURES`), then installs the
  wheel onto `codalab/codalab-legacy:gpu310`

### Ollama

Dockerfile: [Dockerfile-ollama](Dockerfile-ollama)

Reference image: `moujar/codabench-gpu-ollama:0.32.0`

* Fetches the Ollama server binary (build arg `OLLAMA_VERSION`) in a
  build stage, then copies it onto `codalab/codalab-legacy:gpu310`
* Installs the `ollama` Python client

