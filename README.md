# Modular LLM Agents: The Effects of Functional and Temporal Decomposition on Performance, Efficiency, and Interpretability

This repository accompanies the paper *Modular LLM Agents: The Effects of Functional and Temporal Decomposition on Performance, Efficiency, and Interpretability*. It contains the code, evals, results, and analysis needed to reproduce or verify the reported experiments.

## Abstract
ReAct is a widely used architecture for large language model (LLM) agents. 
However, ReAct agents retain their full trajectory in context, which increases token use and makes behavior harder to interpret on long-horizon tasks.

To address these limitations, we introduce a modular LLM agent architecture based on functional and temporal decomposition. 
Functional decomposition separates the agent's cognitive functions into individual modules: planner, summarizer, memorizer, reasoner, and actor. 
Temporal decomposition limits the agent's context to only the previous and current step rather than the full step history. 
These modules share explicit cognitive artifacts at each step, including a plan, episodic memories, semantic memories, and a reasoning trace. 

We evaluated this architecture using eight LLMs across 100 multi-step TextWorld tasks, yielding 800 paired ReAct-vs-modular comparisons. 
We also ran additive and ablative studies on a single representative model to estimate each module's contribution.

The modular agent achieved statistically comparable task-completion and reward performance to a full-context ReAct agent. 
It showed a small but statistically significant increase in steps per task. 
It used substantially more cumulative tokens on the evaluated short-horizon tasks, but extrapolated token-growth trends suggest this trade-off may reverse on longer tasks.
Finally, its explicit cognitive artifacts and temporally focused context qualitatively supported interpretability through transparency, explainability, and diagnostics.

Overall, modularity preserves task performance while trading short-horizon token efficiency for improved interpretability.


## Resources

- [Code](code/) - source code for the agent framework and experiment runner
- [Analysis](analysis/) - analysis scripts used to aggregate results and generate tables/plots
- [Evals](data/evals/) - custom TextWorld evaluation tasks used in the experiments
- [Summaries](data/summaries.csv) - aggregate summaries used for the paper's reported metrics
- [Plots](data/plots/) - generated visualizations used in the paper
- [Examples](data/examples/) - examples of the system prompts used for the ReAct and modular agents
- [Artifacts](data/artifacts/) - additional artifacts from the runs, including logs, reasoning traces, etc.
- [Architecture](architecture.png) - diagram of the modular agent architecture

## Requirements

- Python 3.x
- Required Python packages listed in `requirements.txt`
- API keys for the LLM providers used in the paper: OpenAI, Anthropic, Google, and Fireworks AI

## Reproducibility

The released assets include the code, evaluation tasks, configuration files, result files, summaries, and plots needed to reproduce or verify the main experimental results.

To reproduce the experiments, install the required dependencies, configure API credentials for the relevant LLM providers, and run the `1_run_evals.py` script from the `code/` directory.

To reproduce the analysis, run the analysis scripts from the `analysis/` directory against `data/summaries.csv`.

Full evals, logs and other diagnostic artifacts have been omitted because of their size.
