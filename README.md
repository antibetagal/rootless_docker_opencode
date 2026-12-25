# Run both opencode V1 and V2

## V1

```sh
docker compose run --rm opencode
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
