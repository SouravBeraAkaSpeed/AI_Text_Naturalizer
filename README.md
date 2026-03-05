# AI Text Naturalizer

An open toolkit for transforming AI-generated text into **more natural, human-like writing**.
This project provides tools to evaluate, refine, and rewrite machine-generated content so it reads more naturally and blends with human writing styles.

The goal of this repository is to help developers and researchers:

* Improve the **readability** of AI-generated text
* Make responses sound **more human and conversational**
* Evaluate text using multiple **AI detection benchmarks**
* Experiment with **automated rewriting pipelines**

---

# Features

* Human-style text rewriting
* Evaluation against AI-text detectors
* Automated testing pipelines
* Multi-process text transformation workflows
* Dataset evaluation utilities

---

# Project Structure

```
evaluation/
    eval_accuracy.py        # Detector evaluation script

attack/
    multi_flint_attack.py   # Multi-process transformation pipeline

train_detector.py           # Train a surrogate evaluation model
```

---

# Running Evaluation

Download the evaluation dataset:

```
https://drive.google.com/file/d/15rdZfNmnVeqEFKSu1A01DIvhYL30vadi
```

Extract it inside the project directory.

Run evaluation:

```
python evaluation/eval_accuracy.py \
    --detector hc3 \
    --tests ./output/hc3/**/*.jsonl \
    --output_file /tmp/evaluation_results.csv
```

This will generate a CSV report containing performance metrics.

---

# Using the Text Transformation Pipeline

You can run the transformation pipeline on your own text dataset.

Steps:

1. Train a detector model

```
python train_detector.py
```

2. Run the transformation process

```
python -m attack.multi_flint_attack
```

This will process input files and generate refined outputs.

---

# Use Cases

* AI content refinement
* Writing assistants
* AI research experiments
* Detector benchmarking
* Natural language generation evaluation

---

# License

MIT License

