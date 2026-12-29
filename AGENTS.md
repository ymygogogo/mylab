# Repository Guidelines

## Project Structure

This repository hosts local experiments. The current focus is Kubernetes Dynamic Resource Allocation (DRA) with NVIDIA’s driver and simulated GPUs. Follow the [NVIDIA Mokka DRA guide](https://nvidia.github.io/k8s-test-infra/guides/dra/) for the baseline scenario.

Use one directory per experiment under `labs/`, starting with `labs/nvidia-dra/`. Keep setup instructions in `README.md`, Kubernetes resources in `manifests/`, and reusable commands in `scripts/`. Store small, sanitized examples of expected output in `fixtures/`. Create directories as needed.

## Local Setup and Commands

There is no repository-wide build or test runner. Document the tested tool, image, and chart versions in each lab’s README. For DRA, follow the upstream steps to create the local kind cluster, install Mokka and the NVIDIA DRA driver, and deploy the sample Pod.

Before applying manifests, run `kind get clusters` and `kubectl config current-context`. Stop if the context points outside the intended lab. Keep kubeconfigs, credentials, and raw cluster dumps out of Git.

## Coding Style and Naming

Use lowercase, hyphenated names such as `gpu-claim.yaml` and `verify-gpu.sh`. Indent YAML with two spaces. Quote shell variables, set explicit wait timeouts, and run `bash -n` on each Bash script before testing it.

## Testing and Cleanup

For the upstream single-GPU example, run these checks in the sample Pod’s namespace.

- `kubectl get resourceslices` checks device discovery.
- `kubectl get resourceclaims -o yaml` shows which device and pool the scheduler allocated.
- `kubectl exec gpu-test-pod -- nvidia-smi -L` lists GPUs visible inside the container.

Expect exactly one GPU. Match the claim’s pool and device to the corresponding ResourceSlice and compare its GPU UUID with the container output. Record any mismatch. Simulation verifies allocation and visibility, not hardware performance.

After testing, delete the disposable cluster with `kind delete cluster --name mokka-dra` only if this run created it. Confirm removal with `kind get clusters`.

## Commits and Pull Requests

No commit history was available. Use short, scoped subjects such as `nvidia-dra: verify claimed GPU visibility`. Include the experiment goal, reproduction steps, expected and observed results, and cleanup status in the pull request. Link related issues and flag skipped checks.
