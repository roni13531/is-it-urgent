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
| `findings.md` | What we learned: scores, mistakes, Ruth's unwritten rules |
| `langsmith-experiments.png` | Screenshot of the `always-now` and `genesis` experiments in LangSmith |
| `prompt.md` | The instructions given to Claude Code |

## Results (16 train messages)

| Experiment | urgency_match | not_too_late |
|---|---|---|
| `always-now` | 7/16 | 16/16 |
| `genesis` | 10/16 | 12/16 |
| `by-hand` (bonus) | 12/16 | 14/16 |

`by-hand` adds one of Ruth's rules (water close to electricity) to the prompt. The rule was taken from these same messages and each experiment ran once, so this doesn't show that it works on new messages. See [findings.md](findings.md).

![LangSmith experiments](langsmith-experiments.png)

## How to run

1. Open the notebook in Colab (badge above).
2. In Colab Secrets (key icon), add `OPENAI_API_KEY` and `LANGSMITH_API_KEY`, and give the notebook access.
3. The notebook uses a LangSmith account in the **EU**. For a US account, remove the `LANGSMITH_ENDPOINT` line.
4. Run all cells from top to bottom.

The experiments use only the train split. Each full run creates three new experiments in LangSmith (`always-now`, `genesis` and `by-hand`) and calls the model 32 times.
