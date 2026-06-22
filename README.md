# TakeMeter: Soccer Discourse Quality Classifier

## Project Overview

TakeMeter is a text classifier that evaluates the type of take in soccer online discussion. The classifier predicts whether a post is `analysis`, `hot_take`, or `reaction`.

I chose soccer discourse because soccer communities contain many different types of comments: tactical analysis, bold unsupported opinions, and emotional match reactions. This makes soccer a good community for studying discourse quality.

## Community Choice and Reasoning

The community I chose is public soccer discussion, especially Reddit-style soccer posts and comments. Soccer fans constantly debate players, managers, tactics, referees, and match results. Some comments are thoughtful and explain the game, while others are emotional or reactionary.

This community is a good fit for classification because the difference between a real argument, a hot take, and a quick emotional reaction matters to how people judge the quality of football discussion.

## Label Taxonomy

### analysis

Definition: A post is labeled `analysis` when it makes a clear argument using reasoning, statistics, tactical observation, player/team context, or historical comparison.

Examples:

1. "Arsenal struggled because their midfield could not progress the ball quickly enough, so the opponent was able to press high and force turnovers."
2. "Messi's impact is not only goals because his passing, chance creation, and movement open space for other attackers."

### hot_take

Definition: A post is labeled `hot_take` when it makes a bold or confident soccer opinion without enough evidence or reasoning. The claim may be true or false, but the post mostly asserts instead of explaining.

Examples:

1. "Haaland disappears in every big game and is completely overrated."
2. "England will never win anything because their players are all hype."

### reaction

Definition: A post is labeled `reaction` when it mainly expresses emotion, hype, frustration, shock, celebration, or a quick response to a match/event, without making a real argument.

Examples:

1. "WHAT A GOAL. I cannot believe he scored from there."
2. "This team is killing me. Same mistake every match."

## Data Collection

I collected and labeled 200 soccer discussion examples from public soccer Reddit-style discussion spaces. The dataset is saved in this repository as:

```text
takemeter_dataset.csv
```

The CSV has three columns:

* `text`
* `label`
* `notes`

I labeled each example using the definitions in `planning.md`. The notes column explains why I chose the label, especially for comments that were more difficult to classify.

## Label Distribution

| Label    | Count |
| -------- | ----: |
| analysis |    67 |
| hot_take |    67 |
| reaction |    66 |
| Total    |   200 |

The dataset is balanced because no single label dominates the dataset.

## Difficult-to-Label Examples

### Difficult Example 1

Text: "France got lucky in the world cup. Performances wise they were probably 5th best in the world cup"

Possible labels: `hot_take` or `analysis`

Decision: I labeled this as `hot_take`.

Reason: The comment makes a strong claim about France’s World Cup performance, but it does not provide enough match evidence, statistics, or detailed reasoning. It sounds more like a bold opinion than a structured argument.

### Difficult Example 2

Text: "That was terrible defending."

Possible labels: `reaction` or `analysis`

Decision: I labeled this kind of post as `reaction`.

Reason: The comment gives a quick judgment, but it does not explain why the defending was bad. If it explained positioning, marking, space, or tactical mistakes, then it could be `analysis`.

### Difficult Example 3

Text: "He is the most overrated player in the league right now."

Possible labels: `hot_take` or `reaction`

Decision: I labeled this as `hot_take`.

Reason: The comment is emotional, but it is mainly making a confident claim about the player’s quality without support, so `hot_take` fits better than `reaction`.

## Fine-Tuning Approach

I fine-tuned `distilbert-base-uncased` for a 3-class text classification task.
I trained the model in Google Colab using a T4 GPU runtime.
The labels were:

* `analysis`
* `hot_take`
* `reaction`

The notebook split the dataset into train, validation, and test sets using a 70/15/15 split:

| Split      | Size |
| ---------- | ---: |
| Train      |  140 |
| Validation |   30 |
| Test       |   30 |

### Hyperparameters

| Hyperparameter        | Value                   |
| --------------------- | ----------------------- |
| Base model            | distilbert-base-uncased |
| Epochs                | 3                       |
| Learning rate         | 2e-5                    |
| Train batch size      | 16                      |
| Evaluation batch size | 32                      |

I kept the default hyperparameters because the dataset is small. I did not increase the number of epochs because that could cause the model to overfit to only 200 examples.

## Baseline Description

For the baseline, I used Groq's `llama-3.3-70b-versatile` as a zero-shot classifier. The baseline used the same test set as the fine-tuned DistilBERT model.

The prompt described the soccer community, defined the three labels, gave one example per label, and instructed the model to output only one label name.

Baseline prompt:

```text
You are classifying soccer online discussion posts.

Assign each post to exactly one of the following labels:

analysis: The post makes a clear argument using reasoning, statistics, tactical observation, player/team context, or historical comparison.
Example: "Arsenal struggled because their midfield could not progress the ball quickly enough, so the opponent was able to press high and force turnovers."

hot_take: The post makes a bold or confident soccer opinion without enough evidence or reasoning. The claim may be true or false, but the post mostly asserts instead of explaining.
Example: "Haaland disappears in every big game and is completely overrated."

reaction: The post mainly expresses emotion, hype, frustration, shock, celebration, or a quick response to a match/event, without making a real argument.
Example: "WHAT A GOAL. I cannot believe he scored from there."

Respond with ONLY one label name.
Do not explain your reasoning.

Valid labels:
analysis
hot_take
reaction
```

## Evaluation Results

### Overall Accuracy

| Model                   | Accuracy |
| ----------------------- | -------: |
| Groq zero-shot baseline |    0.733 |
| Fine-tuned DistilBERT   |    0.367 |

The Groq zero-shot baseline performed much better than the fine-tuned DistilBERT model. The fine-tuned model had a regression of `-0.367` compared to the baseline.

### Groq Baseline Per-Class Metrics

| Label    | Precision | Recall |   F1 |
| -------- | --------: | -----: | ---: |
| analysis |      0.71 |   0.50 | 0.59 |
| hot_take |      0.71 |   1.00 | 0.83 |
| reaction |      0.78 |   0.70 | 0.74 |

### Fine-Tuned DistilBERT Per-Class Metrics

| Label    | Precision | Recall |   F1 |
| -------- | --------: | -----: | ---: |
| analysis |      0.36 |   1.00 | 0.53 |
| hot_take |      0.50 |   0.10 | 0.17 |
| reaction |      0.00 |   0.00 | 0.00 |

## Confusion Matrix

Rows are true labels. Columns are predicted labels.

| True \ Predicted | analysis | hot_take | reaction |
| ---------------- | -------: | -------: | -------: |
| analysis         |       10 |        0 |        0 |
| hot_take         |        9 |        1 |        0 |
| reaction         |        9 |        1 |        0 |

The confusion matrix shows that the fine-tuned DistilBERT model mostly predicted `analysis`. It correctly identified all 10 true `analysis` examples, but it failed to learn the `reaction` class and almost completely failed to learn the `hot_take` class.

The confusion matrix image is also saved in the repository as:

```text
confusion_matrix.png
```

The summary metrics are saved as:

```text
evaluation_results.json
```

## Wrong Prediction Analysis

### Wrong Example 1

Text: "No serious club starts him in a big match."

True label: `hot_take`
Predicted label: `analysis`
Confidence: 0.35

Analysis: This is a bold unsupported claim about a player. It should be `hot_take`, but the model predicted `analysis`. The model may have learned that comments about clubs, starters, and big matches sound like serious football discussion, even when the comment gives no evidence.

### Wrong Example 2

Text: "The manager got every substitution wrong."

True label: `hot_take`
Predicted label: `analysis`
Confidence: 0.36

Analysis: This comment criticizes the manager but does not explain which substitutions were wrong or why they changed the match. The model may have treated manager/tactical vocabulary as a signal for `analysis`, even though the comment is actually an unsupported claim.

### Wrong Example 3

Text: "That defending was Sunday league level."

True label: `reaction`
Predicted label: `analysis`
Confidence: 0.37

Analysis: This is a quick emotional criticism of defending. It does not explain positioning, marking, or tactical mistakes. The model probably associated the word "defending" with analysis, but the structure of the comment is more like a reaction.

## Sample Classifications

| Text                                                     | True Label | Predicted Label | Confidence |
| -------------------------------------------------------- | ---------- | --------------- | ---------: |
| "No serious club starts him in a big match."             | hot_take   | analysis        |       0.35 |
| "The manager got every substitution wrong."              | hot_take   | analysis        |       0.36 |
| "Spain had 23 shots and 8 on target."                    | reaction   | analysis        |       0.37 |
| "That defending was Sunday league level."                | reaction   | analysis        |       0.37 |
| "Croatia got lucky by going past group stages in wc2022" | hot_take   | analysis        |       0.35 |

One correct pattern from the evaluation was that the model identified the `analysis` class very strongly: it got all 10 true analysis examples correct. However, this was not fully useful because the model over-predicted `analysis` for many examples that were actually `hot_take` or `reaction`.

## Reflection: What the Model Learned vs. What I Intended

I intended the model to learn the difference between evidence-based soccer reasoning, unsupported bold opinions, and emotional reactions. However, the fine-tuned model mostly learned to predict `analysis`.

The model seemed to treat soccer vocabulary such as "manager," "defending," "substitution," "match," and "club" as signals for `analysis`, even when the comment was actually a hot take or reaction. This means the model learned some surface-level topic signals instead of the deeper distinction I intended: whether the comment actually explains its claim.

The Groq baseline performed better because it could use the label definitions more directly and reason about the difference between a supported argument and an unsupported claim. The fine-tuned DistilBERT model likely needed more data, more varied examples, or better label consistency to learn the difference.

## What Would Improve the Model

To improve the fine-tuned model, I would collect more examples, especially short comments that contain football vocabulary but are not analysis. I would also add more difficult boundary cases to the training set, such as:
* short hot takes about managers
* emotional comments using tactical words
* one-stat comments that are not really analysis
* reaction comments about defending, referees, or substitutions

I would also consider training for more than 3 epochs or testing different hyperparameters, but I would first improve the dataset because the biggest problem appears to be the model’s decision boundary, not only the training settings.

## Spec Reflection

One way the spec helped was that it forced me to define the labels before collecting the dataset. This made the annotation process more consistent because I had rules for edge cases like one-stat hot takes and quick emotional comments.

One way my implementation diverged from the original plan was that the fine-tuned model did not beat the Groq baseline. My definition of success was at least 70% accuracy and 0.60 F1 for each label, but the fine-tuned model only reached 0.367 accuracy. I did not change the results to make the model look better. Instead, I used the failure as part of the evaluation report.

## AI Usage

I used AI assistance in the following ways:

1. Label design and planning: I used AI to help turn my soccer community idea into a clear 3-label taxonomy: `analysis`, `hot_take`, and `reaction`. I reviewed the definitions myself and adjusted them so they matched soccer discussion.

2. Dataset workflow support: I used AI to help format the CSV rows and keep the label distribution balanced. I still reviewed and assigned labels myself, and I added notes for why each label was chosen.

3. Failure analysis: After training, I used AI to help interpret the wrong predictions and confusion matrix. I checked the model output myself and wrote the final analysis based on the actual errors.

## Demo Video

Demo video link: https://drive.google.com/file/d/1Tjd-o9gPzzzCSVBZ1GZAW2UvbzZ43Rev/view?usp=sharing