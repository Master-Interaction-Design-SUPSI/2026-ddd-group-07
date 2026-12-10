# Research Sources — Group 7

**How far can you drive on the electricity of 1,000 AI prompts?**

Jennifer Ji & Victoria Mezo

## Benchmark and methodology

- [Hugging Face AI Energy Score Leaderboard](https://huggingface.co/spaces/AIEnergyScore/Leaderboard) — GPU electricity consumption and model classifications.
- [AI Energy Score Documentation](https://huggingface.github.io/AIEnergyScore/) — benchmark methodology and hardware classification.
- [AI Energy Score v2](https://huggingface.co/blog/sasha/ai-energy-score-v2) — benchmarking conditions.
- [Weiss et al., 2024. Energy Consumption of Electric Vehicles in Europe](https://doi.org/10.3390/su16177529) — electric vehicle consumption reference.
- [OpenStreetMap](https://www.openstreetmap.org/copyright) — geographical data.
- [OSRM](https://project-osrm.org/) — road route calculation.

## Individual model references

Model descriptions summarise developer-documented capabilities rather than measured real-world usage. They are paraphrased from official developer documentation.

| Rank | Model | Capability summary | Source |
|---:|---|---|---|
| 1 | Command R+ | Document-based answers and tool use | [Cohere](https://huggingface.co/CohereLabs/c4ai-command-r-plus) |
| 2 | Qwen2.5-72B-Instruct | Chat, coding, mathematics and long texts | [Qwen](https://huggingface.co/Qwen/Qwen2.5-72B-Instruct) |
| 3 | TextBase-70B | Sales and customer service tasks (provisional) | [Salesforce](https://huggingface.co/spaces/Salesforce/crm_llm_leaderboard) |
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

## Methodological limitations

- Hardware classes are inherited from the AI Energy Score dataset rather than independently assigned according to parameter counts.
- The benchmark CSV does not establish the exact GPU configuration of each individual model.
- Model capabilities are based on developer documentation and do not represent measured usage patterns.
- Electricity measurements account for GPU electricity rather than total data centre electricity consumption.
- Driving distances are calculated equivalents using an electric vehicle consumption reference of 20.7 kWh per 100 km.

### TextBase-70B

Additional references:

- [Salesforce CRM LLM Leaderboard](https://huggingface.co/spaces/Salesforce/crm_llm_leaderboard)
- [Salesforce AI Energy Score announcement](https://www.salesforce.com/news/stories/ai-energy-score/)

The CRM-oriented description remains provisional because a standalone model card confirming the exact benchmarked checkpoint and its intended use has not been identified.