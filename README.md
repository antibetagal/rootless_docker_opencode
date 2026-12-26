# Run both opencode V1 and V2

## V1
```sh
docker compose run --rm opencode1
```

## V2
```sh
docker compose run --rm opencode2
```

## Set up rootless docker with NVIDIA CUDA

[How-to set up rootless docker and CUDA](https://singularity.sg/2026/08/ubuntu-26.04-nvidia-cuda-13.3-and-rootless-docker/)

### Ubuntu way of install NVIDIA driver
```md
NVIDIA version 580 supports both GTX 1050 Ti 4GB and RTX 3060 12 GB
```

```sh
sudo ubuntu-drivers install nvidia-driver-580-server
```

## Use Access Control Lists (ACLs):
```md
Find the exact host-side mapped UID by checking /etc/subuid (the formula is subuid_start + container_uid - 1). For example, if /etc/subuid has youruser:100000:65536 and the container uses UID 1000, the mapped UID is 100999.
```

```sh
mkdir -p workspace
setfacl -R -m u:100999:rwx workspace
setfacl -R -d -m u:100999:rwx workspace
```
## Install llama.cpp to pull models
```sh
curl -LsSf https://llama.app/install.sh | sh
```
## Pull models from Hugging Face
```sh
llama download -hf google/gemma-4-12B-it-qat-q4_0-gguf:Q4_0
llama download -hf ggml-org/Qwen3.5-0.8B-GGUF:Q8_0
```