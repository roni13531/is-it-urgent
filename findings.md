# Findings: is the Maple Court agent ready?

## 1. Scores (16 train messages)

| Experiment | urgency_match | not_too_late |
|---|---|---|
| always-now | 7/16 (0.44) | 16/16 (1.00) |
| genesis | 10/16 (0.63) | 12/16 (0.75) |

## 2. The mistakes of genesis

There are 6 mistakes: **2 too early** (Sofia, Ivan) and **4 too late** (Owen, Helen, Dana, Walter).

Owen's message worries me most. Water reached a power strip, Ruth sent the technician now, and the agent chose `this_week`, two levels too late. It told Owen not to touch the strip, but the danger would stay in his kitchen for days. Helen's drip next to a lamp is the same kind of mistake. The two early mistakes only cost money.

## 3. Ruth's unwritten rules

1. **When the resident is especially vulnerable, she treats the problem as more urgent than the handbook does.**
   - Dana: "We have a three-week-old baby at home." (handbook: today, Ruth: now)
   - Walter: "I am 84 and I can't see the steps." (handbook: this_week, Ruth: today)
2. **When a danger seems to have passed by itself, she still sends the technician now, because nobody knows the cause.**
   - Priya: "I opened the windows and it's gone now, so there is no rush."
   - Marcus: "After ten minutes it started moving again by itself."
   - The agent chose `now` for both, so the list of mistakes doesn't show this rule.
3. **When water is close to electricity, she sends the technician now, even for a few drops.**
   - Helen: "a small drip from the bathroom ceiling, right next to the lamp"
   - Owen: "There is a power strip in there and it got a bit wet."
4. **When the apartment is empty for days, she lets a "today" problem wait until later in the week.**
   - Sofia: "We are leaving for a vacation in an hour and we'll be back in ten days."
   - Ivan: "the apartment is empty until the 20th"

## 4. A message to Ruth

Hi Ruth, the assistant isn't ready to work alone at night yet. In 4 of the 16 messages it wanted to send help later than you did, and in two of those there was water next to electricity. For now, please keep making the decisions yourself, and we will teach it the rules that you know from experience.

## Bonus: one round by hand

I added rule 3 to the prompt and ran a third experiment, `by-hand`.

| Experiment | urgency_match | not_too_late |
|---|---|---|
| genesis | 10/16 (0.63) | 12/16 (0.75) |
| by-hand | 12/16 (0.75) | 14/16 (0.88) |

Both scores went up. Owen and Helen were fixed, and no message that was right before became wrong. Dana and Walter are still too late, so the agent is still not ready. I took the rule from these same messages and ran each experiment once, so this doesn't show yet that the rule works on new messages.
