# S08 — owner-reported hardware inventory, 2026-12-05
Owner pasted actual PowerShell inventory output in coordinator chat. This is owner-supplied measurement of capacity/free space at one instant, not independent machine access or representative load/throughput benchmark. Scope existing hardware inventory only; no paid cost, no dedicated jobs, no installation/download/training authorization. S08 candidate and frozen architecture unchanged.
```text
nvidia-smi --query-gpu=name,memory.total,memory.free,driver_version --format=csv
name, memory.total [MiB], memory.free [MiB], driver_version
NVIDIA GeForce RTX 3050 Laptop GPU, 4096 MiB, 3817 MiB, 511.65
Get-CimInstance Win32_ComputerSystem | Select-Object TotalPhysicalMemory
TotalPhysicalMemory
8277102592
Get-PSDrive -PSProvider FileSystem | Select-Object Name,Free
C 15268380672
D 9629347840
E 46468214784
```
VRAM total 4 GiB; free 3817 MiB (~3.728 GiB, 93.19% at observation); RAM reported 8277102592 bytes (7.709 GiB total, not available RAM); free C 14.220, D 8.968, E 43.277 GiB. E proposed artifact/cache volume, actual path/permissions pending. CPU/OS build, Python/framework environment, free RAM, GPU power/thermal conditions, actual CUDA runtime/driver compatibility, disk speed and available Colab remain unknown. Do not assume nominal total memory equals usable budget.
Driver 511.65 is below NVIDIA's documented Windows minimum 527.41 for CUDA 12.x minor-version compatibility (CUDA 12.1 release notes https://docs.nvidia.com/cuda/archive/12.1.0/cuda-toolkit-release-notes/index.html). CUDA 11.x minor compatibility minimum 452.39 (https://docs.nvidia.com/cuda/archive/11.8.0/cuda-toolkit-release-notes/), but this alone does not validate specific kernels, PyTorch, PEFT or Windows stack. Prefer checking laptop vendor/NVIDIA compatible current driver before choosing isolated environment; no actual installation or update yet. Qwen3 card specifies transformers >=4.51.0 (https://huggingface.co/Qwen/Qwen3-0.6B-Base); exact compatible revisions still require separate approved stack. Qwen3-0.6B-Base nominal 16-bit weights ~1.2 GB decimal, not full peak; full-FT optimizer/grads/activations not expected to fit. LoRA candidate plausible, QLoRA fallback not automatic or assumed better. 8 GiB class RAM also a constraint. 
Next non-load inventory only: Get-CimInstance Win32_Processor | Select-Object Name; Get-CimInstance Win32_OperatingSystem | Select-Object Caption,Version,BuildNumber,FreePhysicalMemory; py -0p; nvidia-smi. No package install or model download until separately admitted. Measured representative load/forward/backward/optimizer/save/reload, CPU RSS, VRAM peaks, throughput, energy and full costs remain mandatory prior to scored-dev. G0-HW partially resolved (capacity measured; fit/benchmark pending); G0-ROLE/BUDGET/rights/thresholds/DS-A2 and review gates unresolved. No actual smoke or scored work. 
