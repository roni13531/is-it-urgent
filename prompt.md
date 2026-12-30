Homework "Is It Urgent?": measure a maintenance agent in LangSmith. We only measure the agent, we do not improve it.

STEP 0 - Setup
- Clone https://github.com/roni13531/is-it-urgent into this folder and work only inside it. Do not touch the other project folders.
- Find is-it-urgent.zip in ~/Downloads (the name may have a suffix; the unzipped folder may also be there). Copy messages.csv and genesis_prompt.txt into the repo root, unchanged. If you can't find them, stop and ask me.
- Save this whole message, word for word, as prompt.md.
- Style reference: https://github.com/ronihorowitz/self-improving-agent (1-upload-examples.ipynb and 2-first-experiment.ipynb). Follow its simple style.

RULES
- Never print, read or analyse the text of the holdout rows. Only count them.
- Never change the text of genesis_prompt.txt, even if you see how to improve it.
- Never ask me for a key, and never write a key in any file.

STEP 1 - Build one Google Colab notebook, is-it-urgent.ipynb, in simple English, with a short markdown explanation before each code cell and an "Open in Colab" badge:
1. Install langsmith, langchain, langchain-openai.
2. Load OPENAI_API_KEY and LANGSMITH_API_KEY from Colab Secrets (only these two). My LangSmith account is in the EU: set LANGSMITH_ENDPOINT to https://eu.api.smith.langchain.com before creating the client, and explain in markdown that a US account must remove that line.
3. Download messages.csv and genesis_prompt.txt from the raw GitHub URLs of this repo (branch main).
4. Create the dataset maple-court-messages: inputs = message; outputs = urgency and reply; split = train or holdout. If the dataset already exists, reuse it and don't add duplicates. Print the counts and assert 24 examples: 16 train, 8 holdout.
5. Two evaluators in plain Python, no model call: urgency_match (exactly the same level) and not_too_late (at least as urgent as Ruth). Write the order explicitly: no_visit < this_week < today < now. Use the LangSmith argument names outputs and reference_outputs.
6. Test both evaluators before any experiment, and print a table (agent, Ruth, urgency_match, not_too_late), with asserts:
   today / today -> 1, 1
   now / this_week -> 0, 1
   this_week / now -> 0, 0
   no_visit / today -> 0, 0
7. Experiment "always-now", train split only: a function that calls no model and always returns now with a fixed reply. Assert 16 runs, urgency_match 7 of 16, not_too_late 16 of 16.
8. The real agent: make_agent(prompt), one model call (openai:gpt-6-luna) with structured output: urgency (Literal of the four levels) and reply.
9. Experiment "genesis", train split only, with the unmodified prompt and both evaluators. Stop with a clear message if a run failed or if there are not 16 runs.
10. Print both genesis scores as a fraction and a decimal, then every mistake: the message, the agent's level, Ruth's level, the agent's reply, and "too early" or "too late". Print how many of each, and assert that the number of mistakes is 16 minus the exact matches.
11. Print a small table with the scores of both experiments.
Read evaluator scores by their name, not by their position in the list.

STEP 2 - Check locally, without keys
- Test the evaluators, the CSV counts (without showing holdout text) and the mistakes logic with fake results. Check that the notebook is valid and has no outputs yet.

STEP 3 - Write a short README.md: what this is, the files, how to run it. Do not create findings.md yet, because we don't have the scores.

STEP 4 - Scan for secrets, show me the list of files, then commit and push to main.

At the end, tell me briefly in Hebrew what you built, what you checked, and the Colab link.

## Prompt 2

The bonus cell (experiment "by-hand") was written with Claude in chat and pasted into Colab.

I ran the notebook in Colab, and I added one bonus cell at the end (experiment "by-hand"). Now save the results in the is-it-urgent repo.

1. In ~/Downloads find the newest is_it_urgent*.ipynb. It must contain outputs with genesis 10/16 and 12/16, and by-hand 12/16 and 14/16. If it doesn't, stop and tell me. Use it to replace is-it-urgent.ipynb in the repo. Keep all outputs exactly as they are, and don't run anything again.
2. Before the last code cell add a short markdown cell: "## 12. Bonus: one round by hand", saying that we add one of Ruth's rules (water close to electricity) to the prompt, that genesis_prompt.txt does not change, and that we compare the result with genesis. Remove empty cells at the end, if there are any.
3. Copy findings.md and langsmith-experiments.png from ~/Downloads to the repo root, unchanged.
4. Check that the scores in findings.md are the same as in the notebook outputs.
5. Update README.md: list the new files and add a small table with the scores of the three experiments.
6. Add this message, word for word, to the end of prompt.md under the title "Prompt 2". Add one line saying that the bonus cell was written with Claude in chat and pasted into Colab.
7. Check that genesis_prompt.txt and messages.csv did not change, that no holdout message appears in the notebook outputs (check with code, without printing them), and that there are no secrets in the files, the outputs or the Git history.
8. Show me the list of files, then commit and push to main.

At the end, tell me briefly in Hebrew what you did and what you checked.
