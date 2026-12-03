# local-ai-linkfarm
Link farm &amp; notes for using AI/LLM on local hardware.

<sub>Mostly focusing on less popular inference engines, models, and related tools & tips for hardware I & friends own: RTX3090, RTX30880, M4 MacMini, etc.  Opinionated, small scoped, & edited constantly currently. </sub>

# FREE apis

 * https://github.com/tashfeenahmed/freellmapi
 

# RTX

RTX3090, 3080, 4060...

## inference engines

### Multi

 * rust: https://github.com/RustingStudio/RustingStrata

#### Swarm
(use many computers)

 * https://superfluid.sh/

## MOE

### Inkling 2 Mini
'new kid on the block`

#### finetunes/quants

 * https://huggingface.co/caveman-so/caveling-2-mini

#### Engines

 * current fork of Basalt fork:  https://github.com/Artiik373/adamant
 * vLLM fork for RTX3090: https://github.com/Pento95/HyperInkling
 * llamma.cpp forks:
   + mixed 2-3 bit quant: https://github.com/hridaya423/inkling-2-mini-12gb , [reddit](https://www.reddit.com/r/LocalLLaMA/comments/1y2owzq/comment/19t15mfcq6vsx/?context=1)
   + [Unsloth has their own fixed faster fork](https://www.reddit.com/r/unsloth/comments/1y3mds7/run_inkling_2_mini_ggufs_19x_faster_locally/) & [small quants](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF)

### [Strata](https://github.com/Niko1221/Strata) forks

* https://github.com/VecSzn/PolyStrata/ for several MoE models
* https://github.com/eddoursul/Lamina
* https://github.com/mw00/project-maya DS, MM, Hy4

### Qwen3.8-Flash-Next

 * https://github.com/Niko1221/Strata 12-24GB VRAM,  + 64GB sRAM, [prep helper](https://www.reddit.com/r/LocalLLM/comments/1xdkrt4/a_small_helper_to_run_your_own_qwen38flashnext/)

### small
 * https://github.com/Edge0-AI/Edge0 for Linux, macOS & phone, trained at 4bit

## dense

### Qwen3.8-27B+
(Maybe other models, & sometimes they have their own quants/finetunes)
 * https://github.com/iamwavecut/ninfer-all: NInfer for the RTX3090+t: GGUF block formats, ternary Bonsai 2, device route profiles, MTP and DFlash2
 * https://github.com/syv-ai/HyperQwen
 * https://github.com/JakeATX/llamAmpere
 * https://github.com/signalnine/q27 3090+Apple, author works at NVIDIA, used by [potemkin](https://github.com/signalnine/potemkin
 * https://github.com/sybil-solutions/trellis-serve SGLang serving [EXL3](https://github.com/turboderp-org/exllamav3) quants for 3090 & B70
 * https://github.com/magnitudedev/magnitude tunes kernals for GPU/CPU all platforms

#### (too immature)
 * https://github.com/BlockWayz/agens-engine [heavily customized model](https://huggingface.co/Blockway/Agens-Volundr-32B-v1)

#### (not updated frequently)

 * https://github.com/Don-Chad/ninfer-3090
 * https://github.com/Sandermage/sndr_core_engine
 * https://github.com/noonghunna/club-3090/)
 * https://github.com/r0b0tlab/qwen38-exl3-dflash2 DFlash2 for [ExLlamaV3](https://github.com/turboderp-org/exllamav3/tree/master), 262k context

### Models/finetunes/quants

#### MoE

 * https://huggingface.co/KRAFTON/Raon-1-mini-preview

#### Qwen3.8-27B

 * https://huggingface.co/ukisai/Swift-Qwen3.8-27B-GGUF [Reddit](https://www.reddit.com/r/LocalLLaMA/comments/1wrv6bp/swift_15_qwen38_27b_a_musthave_for_low_thinking/)
 * https://huggingface.co/Wa1k3r/Qwen3.8-27b-CODER-4q_xs-24GB-262k-Optimalcardfit#how-lexipanel-made-it fitted by LexiPanel
 * https://huggingface.co/DavidAU/Qwen3.8-27B-Jumbo-Fusion-IQ-747-900-Turbo-Brilliance-50X-Reasoning-Instruct-NEO-MAX-MTP-GGUF
 * [Qwen3.8 27B GSQ-RCO IQ3_S for 16GB VRAM](https://www.reddit.com/r/LocalLLaMA/comments/1wzfv45/just_my_how_i_run_qwen38_27b_on_16gb_experience/) 
 * https://huggingface.co/RedHatAI/Qwen3.8-27B-INT4#accuracy
 * https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF [reddit](https://www.reddit.com/r/LocalLLaMA/comments/1y4mech/prismmlternarybonsai2527bgguf_hugging_face/)

 #### small

  * https://huggingface.co/bartowski/MiMo-V2.6-Distill-Qwen-9B-GGUF
  * https://github.com/RandoTeam/StrataRealLowVRAM

# AMD

 * RDNA3 & RDNA4: https://codeberg.org/StillDeadcode/radiance
 * 9700: https://github.com/Eliovp-BV/paiton-vllm-plugin https://www.reddit.com/r/Qwen_AI/comments/1xraaey/while_everyone_waits_for_qwen_4_our_final_qwen38/

# 8Gb VRAM

* https://github.com/MistVVK/XeStrata Qwen3.8-Flash-Next

# MSC

 * ROCm Strata for EXL3 quant https://github.com/nasone32/Strata-EXL3-fork

## Prompts

 * https://github.com/DietrichGebert/ponytail efficent?
 * caveman: shorter

## tools

### capture-tune
 * https://github.com/sous-labs/songe
 * [LexiPanel](https://github.com/W61k3r/LexiPanel#lexipanel) captures local traffic to tune quants & engines

## code analysis

 * https://github.com/zzet/gortex

### drafters

 * https://github.com/eagle-hq/EAGLE-4

## isolation

 * https://github.com/pithings/unkernel WASM linux box

## AVI

ComfyUI is the most supported & flexalbe runtime for AVI.  Use INT8_ConvRot quants if available, then plain INT8... 

## Hardware

### unlocks
 * https://github.com/KohakuBlueleaf/KohakUnlock

### drivers
 * https://github.com/QuixiAI/nvdriver Linux OSS nVidia driver
.
 
