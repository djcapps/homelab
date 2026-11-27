# Local AI

The two desktops under my desk and my Fedora ThinkPad all run Qwen. I can ask the 5090 about a PDF, run a 27B model on the desktop 4090, or edit code on the ThinkPad without waking either tower. For the 80B model I use both desktops.

## RTX 5090 desktop

I run Qwen3.8 Flash-Next in Basalt on this machine. I open the chat in Open WebUI on the Fedora NAS. If I give it a PDF, Docling extracts the text, the NAS finds relevant passages, and the 5090 runs Qwen on them. The NAS keeps the files and search index when I shut down the model.

I check document answers against the page they came from. On one scanned test sheet, OCR read the C in a temperature as a euro sign. Switching OCR to English fixed the unit.

Getting a 32,768-token context working took a couple of tries. The first long request passed. On the second, the machine ran short of system RAM and my memory guard stopped the run. I kept the guard and capped the expert weights Basalt holds in RAM at 26 GiB. All 71 requests in the next test passed with the same `IQ3_XXS` model, including one with 32,492 tokens of input.

## RTX 4090 desktop

I run the `Q4_K_M` build of `Qwen3.8-27B-OBLITERATED` in Ollama on this card. The model file is 16.8 GB. With a 65,536-token context configured, the warm-up used about 19.3 GiB of the card's 24 GB. I also tested the model with nine requests covering prose, code and documents. Llama 3.1 8B and Llama 3.3 70B are on disk here too.

I use this machine differently for the 80B run. The 48.4 GB model file lives on the 5090 desktop. The 4090 runs a llama.cpp worker over wired Ethernet and takes a share of the layers. Moving one more layer to the 4090 freed about 888 MiB on the 5090. I checked the buffer sizes on both machines before keeping the 56:44 split. [How I split Qwen3-Next-80B across the two desktops](gpu-inference.md)

## ThinkPad P1 Gen 6

My laptop's 4090 has 16 GB of VRAM. I pick a model from the GNOME top bar before I open my coding CLI.

| Menu | Model and runtime |
| --- | --- |
| 27B | Unsloth's `UD-IQ4_XS` build of Qwen3.8-27B, using NVIDIA PAIR and llama.cpp |
| Flash | Qwen3.8 Flash Next, original `IQ2_XS` build, using Strata |
| Open | Qwen3.8 Flash Next, abliterated `IQ2_XS` build, using Strata |
| IQ3 | The same variant in `IQ3_XXS`, using Strata |
| Forge | The same variant in `IQ3_S`, using Strata |
| Ink | Inkling 2 Mini, `SQ-20`, using Strata's Inkling CUDA runtime |

Forge is the one I use for coding. Its two weight files take up 83.9 GB on the internal SSD. Each token uses only some of the model's experts, which are groups of weights. Strata keeps a cache of those weights on the GPU and can use the CPU and Linux file cache for the rest. On one load the GPU cache held 4,375 of the 24,576 expert slots in 8.35 GiB.

With Forge running, I asked the CLI to change a test file. The edit took 14.7 seconds, and I checked what it wrote on disk. [ThinkPad hardware and travel kit](hardware.md#thinkpad-p1-gen-6)

## Images, video and 3D

On the desktop 4090 I used Qwen-Image-2512 in ComfyUI to generate a 1024 × 1024 image. On the 5090 I use KreaNoct with a Qwen3-VL 4B text encoder for stills. I also tested NoctQ V4 for image editing and Wan 2.2 for short video clips.

For 3D I used TRELLIS.2 on the 4090. The Wayfarer model on my rack screen started as one reference image. [From a local TRELLIS.2 run to Wayfarer's berth](network-orrery.md#making-the-fleet-with-trellis2)
