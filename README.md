# Is It Urgent?

Homework: **measure** a maintenance agent in LangSmith. We only measure it, we do not improve it.

Residents of Maple Court send messages. The agent chooses how urgent each one is (`no_visit < this_week < today < now`) and writes a short reply. We compare it with the levels Ruth chose.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/roni13531/is-it-urgent/blob/main/is-it-urgent.ipynb)

## Files

| File | What it is |
|---|---|
| `is-it-urgent.ipynb` | The notebook: dataset, evaluators, experiments, results |
| `messages.csv` | 24 messages with Ruth's level and reply (16 train, 8 holdout) |
| `genesis_prompt.txt` | The first prompt of the agent, unchanged |
| `prompt.md` | The homework instructions |

## How to run

1. Open the notebook in Colab (badge above).
2. In Colab Secrets (key icon), add `OPENAI_API_KEY` and `LANGSMITH_API_KEY`, and give the notebook access.
3. The notebook uses a LangSmith account in the **EU**. For a US account, remove the `LANGSMITH_ENDPOINT` line.
4. Run all cells from top to bottom.

The experiments use only the train split. Each full run creates two new experiments in LangSmith (`always-now` and `genesis`) and calls the model 16 times.
