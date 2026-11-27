# Inference across two workstations

My RTX 5090 and RTX 4090 sit beside each other under my desk. They run Windows and talk over Ethernet. For my largest llama.cpp setup, the 5090 runs the server and the 4090 runs an RPC worker. I also run smaller models on each machine and on my Fedora laptop. [Local AI across the lab](local-ai.md)

<p align="center">
  <img src="../images/gpu-workstations.jpg" width="580" alt="My two GPU workstation towers beside an APC UPS under the desk">
</p>

## Why split the workload

I wanted to run a Q4_K_M build of Qwen3-Next-80B-A3B-Instruct. Even though the model uses about 3 billion parameters for each token, the weights I have to load take up 48.4 GB. The 5090 has 32 GB of VRAM and the 4090 has 24 GB. [Qwen's model card](https://huggingface.co/Qwen/Qwen3-Next-80B-A3B-Instruct)

I tried the automatic split first. It put 27,444 MiB of model buffers on the 5090. Moving one more layer to the 4090 brought that down to 26,556 MiB and put 19,439 MiB on the worker. I kept the 56:44 split with one request at a time. The load log reported `49/49 layers` on the GPUs. A 167 MiB token-embedding buffer stayed CPU-mapped.

I check that the worker is reachable over wired Ethernet and that both cards have enough free memory before I load the model. The chat API listens on loopback. The worker's RPC connection has no authentication or encryption, so I limit it to the coordinator on the wired network. [Run my offline preflight check](../automation/README.md#inference-preflight) · [llama.cpp RPC](https://github.com/ggml-org/llama.cpp/tree/master/tools/rpc) · [Multi-GPU documentation](https://github.com/ggml-org/llama.cpp/blob/master/docs/multi-gpu.md)

## The control window

<p align="center">
  <img src="../images/ai-control.png" width="353" alt="AI Control with the two-GPU llama.cpp profile and ComfyUI both stopped">
</p>

*I've selected the two-GPU profile here. Both workloads are still off.*

I use AI Control to start and stop the workloads. If I hide the window with Widget Dock, the model keeps running. When I switch to ComfyUI, the launcher checks that it owns the processes it's stopping, then checks that the GPUs are free. If the remote worker fails to stop, I want to see that before I try to load another model. [Widget Dock and AI Control](desktop-tools.md#widget-dock-and-ai-control) · [GPU readings in SysWidget](desktop-tools.md#syswidget) · [GPU history in Grafana](monitoring.md#following-a-reading)

## What has been tested

I first ran Qwen3-0.6B locally and then across both GPUs to check that the worker could actually do inference. The full run used the `abliterated` Q4_K_M build of Qwen3-Next-80B-A3B-Instruct and llama.cpp commit `785322d17f2d51e5185cf996a1f4e46d87640841`. I also switched from the LLM to a ComfyUI job on the 5090 and back again.

For a coding check, I gave OpenCode a small project with a failing Node test. At 8,192 tokens it kept compacting its context. At 32,768 it reproduced the failure, edited the source, and passed the test. I ran the test again outside the coding tool to check its work.

One thing I still haven't explained is why the cached model took longer to reload than it did the first time.
