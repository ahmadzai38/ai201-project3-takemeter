# TakeMeter Planning

## Community

I chose soccer online discussion communities, especially public Reddit-style soccer posts and comments. This community is a good fit because soccer fans constantly post different types of opinions: some posts use tactics and reasoning, some are bold hot takes, and some are emotional reactions during or after matches.

These distinctions matter because soccer fans often debate whether a take is actually thoughtful or just emotional reaction, bias, or hype.

## Labels

### analysis

A post is labeled `analysis` when it makes a clear argument using reasoning, statistics, tactical observation, player/team context, or historical comparison.

Examples:
1. "Arsenal struggled because their midfield could not progress the ball quickly enough, so the opponent was able to press high and force turnovers."
2. "Messi's impact is not only goals because his passing, chance creation, and movement open space for other attackers."

### hot_take

A post is labeled `hot_take` when it makes a bold or confident soccer opinion without enough evidence or reasoning. The claim may be true or false, but the post mostly asserts instead of explaining.

Examples:
1. "Haaland disappears in every big game and is completely overrated."
2. "England will never win anything because their players are all hype."

### reaction

A post is labeled `reaction` when it mainly expresses emotion, hype, frustration, shock, celebration, or a quick response to a match/event, without making a real argument.

Examples:
1. "WHAT A GOAL. I cannot believe he scored from there."
2. "This team is killing me. Same mistake every match."

## Hard Edge Cases

The hardest edge case is when a post gives one statistic but still feels like a hot take.

Example:
"Ronaldo is finished because he only scored against weak teams this season."

This could look like `analysis` because it mentions performance, but it may still be a `hot_take` if the post uses the claim only to attack the player without deeper reasoning.

Decision rule: If the evidence would still support the argument even if the emotional/opinion words were removed, I will label it `analysis`. If the evidence is vague, cherry-picked, or only decorative, I will label it `hot_take`.

Another hard edge case is when a reaction includes a short opinion, like:

"That was terrible defending."

If the post does not explain why the defending was bad, I will label it `reaction`, not `analysis`.

## Data Collection Plan

I will collect at least 200 public soccer posts or comments. I will use only public text and avoid private communities or anything behind authentication.

Target distribution:
- analysis: about 65–75 examples
- hot_take: about 65–75 examples
- reaction: about 65–75 examples

If one label is underrepresented, I will collect more examples specifically for that label before running the model. I will make sure no single label is more than 70% of the dataset.

The dataset will be saved as one CSV file named `takemeter_dataset.csv` with these columns:

- `text`
- `label`
- `notes`

## Evaluation Metrics

I will use overall accuracy because it gives a simple picture of how often the classifier is correct. However, accuracy alone is not enough because the model could perform well by overpredicting one label. I will also use per-class F1 scores to see whether the model learns each label fairly.

I will also use a confusion matrix because it shows which labels the model mixes up. This is important because the main challenge is not just being right or wrong, but understanding whether the model confuses `analysis` with `hot_take` or `hot_take` with `reaction`.

## Definition of Success

A useful classifier should beat the zero-shot Groq baseline on the same test set. My target is at least 70% overall accuracy and at least 0.60 F1 for each label.

For a real community tool, I would want stronger performance, but for this project, this would show that the model learned a meaningful distinction from my labeled examples.

## AI Tool Plan

### Label Stress Testing

I will ask an AI tool to generate 5–10 borderline soccer posts that could fit between `analysis`, `hot_take`, and `reaction`. I will use those examples to check whether my label definitions are clear. If the examples are too hard to label consistently, I will tighten my decision rules before labeling the full dataset.

### Annotation Assistance

I may use an LLM to suggest labels for some examples, but I will review every label myself. I will not accept labels automatically. If I use AI pre-labeling, I will disclose it in the README.

### Failure Analysis

After training, I will give the wrong predictions to an AI tool and ask it to identify patterns. I will verify the patterns myself by rereading the examples before including them in the README.

## Final Dataset Status

I collected and labeled 200 soccer discussion examples.

Final label distribution:

| Label    | Count |
| -------- | ----: |
| analysis |    67 |
| hot_take |    67 |
| reaction |    66 |
| Total    |   200 |

No single label dominates the dataset, so the model should not simply learn to predict one majority class.

## Difficult Labeling Examples

### Difficult Example 1

Text: "France got lucky in the world cup. Performances wise they were probably 5th best in the world cup"

Possible labels: `hot_take` or `analysis`

Decision: I labeled this as `hot_take`.

Reason: The comment makes a strong claim about France’s World Cup performance, but it does not give enough match evidence, statistics, or detailed reasoning. It sounds more like a bold opinion than a structured argument.

### Difficult Example 2

Text: "That was terrible defending."

Possible labels: `reaction` or `analysis`

Decision: I labeled this kind of post as `reaction`.

Reason: The comment gives a quick judgment, but it does not explain why the defending was bad. If it explained positioning, marking, space, or tactical mistakes, then it could be `analysis`.

### Difficult Example 3

Text: "He is the most overrated player in the league right now."

Possible labels: `hot_take` or `reaction`

Decision: I labeled this as `hot_take`.

Reason: The comment is a bold player judgment without support. It is emotional, but it is mainly making a confident claim about the player’s quality, so `hot_take` fits better than `reaction`.
