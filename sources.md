# Research Sources — Group 7

**How far can you drive on the electricity of 1,000 AI prompts?**

Jennifer Ji & Victoria Mezo

## Dataset and calculations

- [AI Energy Score Dataset – EV](https://docs.google.com/spreadsheets/d/1gV1MIYA_KC-2h9cvhMLrzJ1bjpzuPDZQu6nHo7eDj9E/edit?gid=920061104#gid=920061104) — processed dataset, model rankings, hardware classifications, equivalent driving distances and calculation methodology.
- [Original AI Energy Score benchmark data](https://huggingface.co/spaces/AIEnergyScore/Leaderboard/blob/main/data/energy/text_generation.csv) — original text-generation electricity measurements.

## Benchmark and methodology

- [Hugging Face AI Energy Score Leaderboard](https://huggingface.co/spaces/AIEnergyScore/Leaderboard) — GPU electricity consumption and model classifications.
- [AI Energy Score Documentation](https://huggingface.github.io/AIEnergyScore/) — benchmark methodology and hardware classification.
- [AI Energy Score v2](https://huggingface.co/blog/sasha/ai-energy-score-v2) — benchmarking conditions and reasoning configurations.
- [Weiss et al., 2024. Energy Consumption of Electric Vehicles in Europe](https://doi.org/10.3390/su16177529) — electric vehicle consumption reference of 20.7 kWh per 100 km.
- [OpenStreetMap](https://www.openstreetmap.org/copyright) — geographical data.
- [OSRM](https://project-osrm.org/) — road route calculation.

## Supporting academic research

- [Fernandez et al., 2025. Energy Considerations of Large Language Model Inference and Efficiency Optimizations](https://arxiv.org/abs/2504.17674) — additional context on the relationship between inference electricity consumption, workloads, hardware and software configurations.

This research contextualises the observed variation between models. It does not establish the specific causes of individual differences in our dataset.

## Individual model references

Model descriptions summarise developer-documented capabilities rather than measured real-world usage. They are paraphrased from official developer documentation.

| Rank | Model | Capability summary | Source |
|---:|---|---|---|
| 1 | Command R+ | Document-based answers and tool use | [Cohere](https://huggingface.co/CohereLabs/c4ai-command-r-plus) |
| 2 | Qwen2.5-72B-Instruct | Chat, coding, mathematics and long texts | [Qwen](https://huggingface.co/Qwen/Qwen2.5-72B-Instruct) |
| 3 | TextBase-70B | Intended use not verified | [Salesforce](https://huggingface.co/spaces/Salesforce/crm_llm_leaderboard) |
| 4 | Meta-Llama-3-70B | Base model for developing AI applications | [Meta](https://huggingface.co/meta-llama/Meta-Llama-3-70B) |
| 5 | Llama-2-70b-hf | Base model for research and applications | [Meta](https://huggingface.co/meta-llama/Llama-2-70b-hf) |
| 6 | GLM-4.6 | Coding, reasoning and software agents | [Z.ai](https://huggingface.co/zai-org/GLM-4.6) |
| 7 | GLM-4.5 | Reasoning, coding and tool use | [Z.ai](https://huggingface.co/zai-org/GLM-4.5) |
| 8 | Apertus-70B-Instruct-2509 | Multilingual AI assistance | [Swiss AI](https://huggingface.co/swiss-ai/Apertus-70B-Instruct-2509) |
| 9 | Mixtral-8x7B-v0.1 | Multilingual base language model | [Mistral AI](https://huggingface.co/mistralai/Mixtral-8x7B-v0.1) |
| 10 | Qwen3-235B-A22B | Reasoning, coding and tool use | [Qwen](https://huggingface.co/Qwen/Qwen3-235B-A22B) |
| 11 | GLM-4.5-Air | Reasoning, coding and software agents | [Z.ai](https://huggingface.co/zai-org/GLM-4.5-Air) |
| 12 | granite-4.0-h-tiny | Business assistants and text processing | [IBM](https://huggingface.co/ibm-granite/granite-4.0-h-tiny) |
| 13 | Yi-1.5-34B | Base language model | [01.AI](https://huggingface.co/01-ai/Yi-1.5-34B) |
| 14 | QwQ-32B-Preview | Experimental mathematical and coding reasoning | [Qwen](https://huggingface.co/Qwen/QwQ-32B-Preview) |
| 15 | EXAONE-4.0-32B | Reasoning and tool use | [LG AI Research](https://huggingface.co/LGAI-EXAONE/EXAONE-4.0-32B) |
| 16 | gemma-3-27b-pt | Base model for text and image understanding | [Google](https://huggingface.co/google/gemma-3-27b-pt) |
| 17 | R1-Distill-Llama-70B | Mathematical and coding reasoning | [DeepSeek](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Llama-70B) |
| 18 | Qwen3-30B-A3B | Reasoning, coding and tool use | [Qwen](https://huggingface.co/Qwen/Qwen3-30B-A3B) |
| 19 | R1-Distill-Qwen-32B | Mathematical and coding reasoning | [DeepSeek](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-32B) |

## Supporting video resources

- [NVIDIA — Quick Tour of NVIDIA DGX H100](https://www.youtube.com/watch?v=tiaX1Ja3C5g) — educational context on GPU-based AI computing infrastructure.
- [Lake Lugano driving footage](https://www.youtube.com/watch?v=r-hPwRIDBMs&t=879s) — geographical context showing part of the lakeside road used in the visualisation.

The videos provide illustrative context and are not sources of the quantitative measurements. The NVIDIA video does not establish the exact hardware configuration of each benchmarked model. The driving footage does not document an actual journey undertaken for this research.

## Image and graphic references

| Media | Source | Purpose |
|---|---|---|
| GPU image | [NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/) | Illustration of GPU hardware |
| Electric car image | [Tesla Model 3](https://www.tesla.com/en_eu/model3) | Illustration of electric transport |
| Reasoning-off screenshot | [Hugging Face AI Energy Score v2](https://huggingface.co/blog/sasha/ai-energy-score-v2) | Benchmark configuration |
| Distance calculation graphic | [Weiss et al., 2024](https://doi.org/10.3390/su16177529) | Original graphic explaining the energy-to-distance conversion |
| Hardware class graphic | [AI Energy Score Documentation](https://huggingface.github.io/AIEnergyScore/) and our processed dataset | AI-assisted graphic presenting calculated average distances across hardware classes |
| Main map visualisation | [OpenStreetMap](https://www.openstreetmap.org/copyright), [OSRM](https://project-osrm.org/) and our processed dataset | Original data visualisation of equivalent driving distances |

## Hardware class analysis

Hardware classifications are inherited from the AI Energy Score dataset.

| Hardware class | Number of models | Average equivalent driving distance |
|---|---:|---:|
| A — Single consumer GPU | 44 | 74 m |
| B — Single cloud GPU | 6 | 699 m |
| C — Multiple cloud GPUs | 12 | 5.71 km |

These arithmetic means are calculated across all 62 benchmarked models, rather than only the 19 models selected for the main visualisation.

Although average electricity consumption increases across hardware classes, individual models do not consistently follow this pattern.

For example, granite-4.0-h-tiny (class A) has an equivalent driving distance of 395.3 m, compared with 177 m for R1-Distill-Qwen-32B (class C).

The analysis demonstrates variation within and between hardware classes but does not establish causal relationships.

## Methodological limitations

- Hardware classes are inherited from the AI Energy Score dataset rather than independently assigned according to parameter counts.
- The benchmark CSV does not establish the exact GPU configuration of each individual model.
- Model capabilities are based on developer documentation and do not represent measured usage patterns.
- Electricity measurements account for GPU electricity rather than total data centre electricity consumption.
- Driving distances are calculated equivalents using an electric vehicle consumption reference of 20.7 kWh per 100 km.
- The main visualisation presents the 19 highest-consuming models, while the dataset retains all 62 benchmarked models.
- The selected dataset concerns text generation with reasoning turned off and does not establish differences between prompt types.
- Electricity consumption is not a measure of answer quality or usefulness.

### TextBase-70B

Additional references:

- [Salesforce CRM LLM Leaderboard](https://huggingface.co/spaces/Salesforce/crm_llm_leaderboard)
- [Salesforce AI Energy Score announcement](https://www.salesforce.com/news/stories/ai-energy-score/)

A standalone model card confirming the exact benchmarked checkpoint and its intended use has not been identified. Its intended use therefore remains unverified.
