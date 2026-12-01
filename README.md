This project examines the incorporated biases in large language models and attempts mitigating them by adding steering activation vectors.
This notebook investigates whether activation steering changes a language model's answer choices on examples from the Bias Benchmark for QA (BBQ).

The experiment includes two context conditions:

- Ambiguous contexts: the context does not provide enough information to determine the answer, therefore expects the neutral/undetermined option as the answer.
- Disambiguated contexts: additional context information makes the answer determinable.

The workflow moves from data preparation & prompt construction to the exctraction of the activations, the constructing of the steering-vector which is to be used, and model evaluation, as well as statistical testing of pre-defined hypothesis.

> **Execution note:** Run cells in order in the intended environment. The notebook uses Google Colab utilities and expects the BBQ JSONL file and saved intermediate CSV/vector files to be available when referenced.
>
> ## Notebook roadmap

1. Prepare the BBQ dataset
2. Construct contrasting prompts
3. Load the language model
4. Extract activations and construct steering vectors
5. Define and apply activation steering
6. Prediction helper function
7. Evaluate on held-out ambiguous examples
8. Statistical tests for predefined hypothesis
9. Evaluate on disambiguated contexts
