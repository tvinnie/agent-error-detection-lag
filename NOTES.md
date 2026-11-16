# Project Notes

## 1. Dataset Provenance

Dataset: Who_and_When
Source: Hugging Face(https://huggingface.co/datasets/Kevin355/Who_and_When)
Version/release: Main Branch
Download date:9/13/2026
License: -
Paper: Which Agent Causes Task Failures and When? On Automated Failure Attribution of LLM Multi-Agent Systems (https://proceedings.mlr.press/v267/zhang25cq.html)

Citation:
@article{zhang2025agent,
title={Which Agent Causes Task Failures and When? On Automated Failure Attribution of LLM Multi-Agent Systems},
author={Zhang, Shaokun and Yin, Ming and Zhang, Jieyu and Liu, Jiale and Han, Zhiguang and Zhang, Jingyang and Li, Beibin and Wang, Chi and Wang, Huazheng and Chen, Yiran and others},
journal={arXiv preprint arXiv:2505.00212},
year={2025}
}

The dataset was downloaded directly from the primary source.

## 2. Research Question

**How many steps typically pass between the decisive error in an AI-agent trajectory and the earliest point at which that error becomes detectable?**

Detection lag is defined as:

\[
\text{Detection Lag} = \text{Detection Step} - \text{Mistake Step}
\]

Where:

- **Mistake Step:** The human-annotated step at which the decisive error occurred.
- **Detection Step:** The earliest interaction at which sufficient evidence of the annotated error becomes observable.
- **Detection Lag:** The number of interactions between the decisive mistake and its earliest detectable manifestation.

The detection criterion must rely only on information available up to and including the evaluated step, without using future interactions.

## 3. Dataset Summary

### Data collection

Who_and_When contains failed multi-agent runs collected from systems solving
research-assistant-style tasks from GAIA and AssistantBench.

The systems include automatically assembled CaptainAgent systems and the
hand-built Magentic-One system.

### Unit of observation

The primary unit of observation is a failed multi-agent execution trajectory (trace).

Each trajectory represents a sequence of interactions or execution steps performed by agents while attempting to complete a task.

These trajectories provide the information needed to investigate:

- Which agent was responsible for a failure.

- At which step the decisive error occurred.

- How errors propagate through subsequent agent interactions.

- When evidence of an error first becomes observable.

### Ground-Truth Annotations

The dataset provides human-annotated failure information, including:

1. **`mistake_agent`:** The agent identified as responsible for the decisive mistake.
2. **`mistake_step`:** The annotated execution step at which the decisive mistake occurred.
3. **Mistake explanation:** A natural-language description explaining the error and its contribution to task failure.

### Dataset Categories

| Category            | Verified Traces | Percentage |
| ------------------- | --------------: | ---------: |
| Algorithm-Generated |             126 |     68.48% |
| Hand-Crafted        |              58 |     31.52% |
| **Total**           |         **184** |   **100%** |

### Project Reference Targets

As per the project brief, the expected dataset and baseline characteristics are:

| Metric                             |          Expected |
| ---------------------------------- | ----------------: |
| Failed multi-agent runs            |               184 |
| Agent attribution baseline         | Approximately 50% |
| Decisive-step attribution baseline |         Below 15% |

## 4. Dataset Verification

### Objective

The objective of this is to validate the dataset structure, inspect the available ground-truth annotations, and identify inconsistencies that could affect automated failure-attribution evaluation.

### Verification Results

| Metric                          | Expected            | Verified Finding                                         | Status                   |
| ------------------------------- | ------------------- | -------------------------------------------------------- | ------------------------ |
| Failed multi-agent traces       | 184                 | 184                                                      | Verified                 |
| Algorithm-Generated traces      | Not specified       | 126                                                      | Verified                 |
| Hand-Crafted traces             | Not specified       | 58                                                       | Verified                 |
| Dataset categories              | 2                   | 2                                                        | Verified                 |
| Responsible agent label         | Present             | `mistake_agent`                                          | Verified                 |
| Decisive error step label       | Present             | `mistake_step`                                           | Verified                 |
| Error explanation               | Present             | `mistake_reason`                                         | Verified                 |
| Mistake-step index bounds       | Valid               | 184/184 within bounds                                    | Verified                 |
| Structural agent-step alignment | Consistent          | 178/184 aligned                                          | Six exceptions           |
| Missing values                  | No target specified | Complete field-level counts not documented               | Pending documentation    |
| Local files                     | No target specified | 184 trace JSON files; additional Parquet representations | Verified for trace JSONs |

### Dataset Inventory

The verified dataset contains:

- 126 Algorithm-Generated JSON traces.
- 58 Hand-Crafted JSON traces.
- One Algorithm-Generated Parquet representation containing 126 records.
- One Hand-Crafted Parquet representation containing 58 records.

The Parquet representations are alternative dataset formats and should not be counted as additional independent trajectories.

The verified number of unique failed trajectories is **184**.

### Annotation Alignment Audit

A structural annotation audit compared the annotated `mistake_agent` with the agent recorded at the annotated `mistake_step`.

Agent identifiers were normalized to account for differences in formatting, including parenthetical role suffixes.

**Results:**

| Metric                            | Count | Percentage |
| --------------------------------- | ----: | ---------: |
| Total traces                      |   184 |       100% |
| Structurally aligned              |   178 |     96.74% |
| Alignment mismatches              |     6 |      3.26% |
| Mistake steps within trace bounds |   184 |       100% |

Structural alignment does not establish that an annotation is causally correct. A responsible agent may have initiated an error that became visible in a later tool response or another agent's interaction.

### Identified Annotation Exceptions

| Category            | File      | Annotated Agent        | Mistake Step | Agent at Annotated Step     |
| ------------------- | --------- | ---------------------- | -----------: | --------------------------- |
| Algorithm-Generated | `14.json` | Culinary_Awards_Expert |            2 | Computer_terminal           |
| Algorithm-Generated | `15.json` | Boggle_Board_Expert    |            6 | Verification_Expert         |
| Algorithm-Generated | `59.json` | DataExtraction_Expert  |            1 | Computer_terminal           |
| Hand-Crafted        | `20.json` | WebSurfer              |            3 | Orchestrator (-> WebSurfer) |
| Hand-Crafted        | `22.json` | FileSurfer             |            4 | WebSurfer                   |
| Hand-Crafted        | `49.json` | WebSurfer              |           12 | Assistant                   |

### Manual Review Findings

**Algorithm-Generated — `14.json`**

The annotated step corresponds to a Computer_terminal search result, while the mistake is attributed to Culinary_Awards_Expert.

This may reflect an earlier agent decision becoming observable in a subsequent tool response.

**Algorithm-Generated — `15.json`**

The annotated step corresponds to Verification_Expert rather than Boggle_Board_Expert.

The trace contains a programming error and subsequent attempts to correct the word-search algorithm. The precise causal onset requires further adjudication.

**Algorithm-Generated — `59.json`**

The annotated step is a Computer_terminal error response, while the responsible agent is DataExtraction_Expert.

The tool error may expose a defect introduced by the agent in an earlier step.

**Hand-Crafted — `20.json`**

The annotated step corresponds to an Orchestrator delegation to WebSurfer.

The trace contains later WebSurfer interactions and document-access difficulties. The distinction between delegation, underlying failure, and observable error requires review.

**Hand-Crafted — `22.json`**

The annotated FileSurfer mistake step corresponds to a WebSurfer interaction.

FileSurfer errors are visible later in the trace, including steps 19 and 23.

**Hand-Crafted — `49.json`**

The annotated WebSurfer mistake step corresponds to an Assistant interaction containing erroneous reasoning.

The agent attribution and step alignment require further investigation.

### Annotation Audit Decision

The six exceptions have been identified and manually reviewed, but their correct causal annotations have not been formally adjudicated.

Therefore:

- Original `mistake_agent` labels are preserved.
- Original `mistake_step` labels are preserved.
- The six cases are documented as structural alignment exceptions.
- Baseline evaluation is performed against the original dataset annotations.
- Any future corrected-label evaluation must be reported separately as a sensitivity analysis.

### Audit Artifacts

Files generated or specified during the audit include:

```text
results/baseline/
├── annotation_alignment_audit.csv
├── annotation_mismatch_review.csv
├── annotation_full_trace_timeline.csv
├── annotated_agent_interactions.csv
└── annotation_exception_register.csv
```

---

## 5. Automated Failure-Attribution Baseline Reproduction

### Objective

Reproduce an automated failure-attribution baseline using the Who_and_When dataset and compare the predictions against the dataset's human annotations.

The baseline evaluates two prediction tasks:

1. **Agent attribution:** Identify the agent responsible for the decisive mistake.
2. **Step attribution:** Identify the execution step associated with the decisive mistake.

### Reference Implementation

**Repository:** `ag2ai/Agents_Failure_Attribution`

**Relevant files:**

```text
Agents_Failure_Attribution/
└── Automated_FA/
    ├── inference.py
    ├── inference_openai.py
    ├── evaluate.py
    └── Lib/
        └── utils.py
```

The original repository uses an Azure OpenAI-based inference setup.

For this project, an adapted `inference_openai.py` script was used with the standard OpenAI API.

The existing step-by-step inference utility in `Lib/utils.py` was used for model evaluation.

### Experimental Configuration

| Component              | Configuration                    |
| ---------------------- | -------------------------------- |
| Dataset                | Who_and_When                     |
| Dataset size           | 184 failed trajectories          |
| Model                  | `gpt-4o`                         |
| Inference method       | `step_by_step`                   |
| API                    | Standard OpenAI Chat Completions |
| Maximum output tokens  | CLI default: 1024                |
| Temperature            | Not explicitly set               |
| Top-p                  | Not explicitly set               |
| Random seed            | Not specified                    |
| Evaluation script      | Original `evaluate.py`           |
| Evaluation denominator | All reference traces             |

The model configuration was inspected through the adapted inference script and its underlying API utility.

The exact model snapshot, API defaults at execution time, and complete equivalence to the published experiment remain unverified.

### Step-by-Step Inference Procedure

For each failed trajectory, the method:

1. Loads the task question and interaction history.
2. Selects the agent identifier according to the dataset category.
3. Iterates through interactions in chronological order.
4. Constructs a cumulative conversation prefix through the current step.
5. Prompts GPT-4o to determine whether the latest action contains a significant error.
6. Continues when the model responds negatively.
7. Stops when the model responds affirmatively.
8. Records the selected agent, step number, and model explanation.

The first affirmative response is treated as the predicted decisive error.

If no affirmative response occurs, the trace has no decisive-error prediction.

The baseline prompt also supplies the task's ground-truth answer when available.

This is relevant when interpreting the method because the baseline may have access to information unavailable to the original agents during task execution.

### Baseline Prediction Results

| Metric                     | Algorithm-Generated | Hand-Crafted |   Combined |
| -------------------------- | ------------------: | -----------: | ---------: |
| Reference traces           |                 126 |           58 |        184 |
| Parsed predictions         |                 124 |           52 |        176 |
| No decisive error detected |                   2 |            6 |          8 |
| Correct agent predictions  |                  40 |           27 |         67 |
| Correct step predictions   |                  25 |            5 |         30 |
| Agent attribution accuracy |              31.75% |       46.55% | **36.41%** |
| Decisive-step accuracy     |              19.84% |        8.62% | **16.30%** |

### Evaluation Methodology

The original evaluation script parses model predictions from the inference output files.

The evaluation compares:

- Predicted agent against `mistake_agent`.
- Predicted step against `mistake_step`.

The reported accuracy uses the total number of reference traces as its denominator.

\[
\text{Agent Accuracy} =
\frac{\text{Correct Agent Predictions}}{\text{Total Traces}}
\times 100
\]

\[
\text{Step Accuracy} =
\frac{\text{Correct Step Predictions}}{\text{Total Traces}}
\times 100
\]

Combined agent accuracy:

\[
\frac{67}{184}\times100=36.41\%
\]

Combined decisive-step accuracy:

\[
\frac{30}{184}\times100=16.30\%
\]

The evaluation uses the original annotations, including the six documented structural alignment exceptions.

### Prediction Coverage and Abstentions

The baseline produced 176 parsed predictions across 184 traces.

\[
\text{Prediction Coverage} =
\frac{176}{184}\times100=95.65\%
\]

Eight traces had no detected decisive error.

**Algorithm-Generated:**

```text
82.json
90.json
```

**Hand-Crafted:**

```text
4.json
5.json
21.json
29.json
31.json
48.json
```

These traces contained explicit messages indicating that no decisive error was detected by the step-by-step method.

They were identified as model abstentions rather than missing dataset files.

Under the original evaluation procedure, these traces contribute to the denominator but do not contribute correct predictions.

The API utility also catches request exceptions and returns `None`. Although the eight listed cases were identified as abstentions, a separate complete audit of all API failure messages has not been documented.

### Comparison with Project Reference Targets

| Metric                    | Project Reference | Reproduced Result |
| ------------------------- | ----------------: | ----------------: |
| Agent attribution         | Approximately 50% |            36.41% |
| Decisive-step attribution |         Below 15% |            16.30% |

The reproduced agent accuracy is approximately 13.59 percentage points below the illustrative 50% reference value.

The reproduced step accuracy is 1.30 percentage points above the 15% threshold.

However, the reference targets are approximate and may reflect different models, settings, inference methods, or evaluation conditions.

Consequently, these comparisons are descriptive and do not establish a direct performance difference against an identical published experimental configuration.

### Implementation and Reproducibility Audit

The inference code was inspected to verify its runtime behavior.

**Verified findings:**

- The adapted script initializes a standard OpenAI client.
- The model is supplied through the `--model` argument.
- The inference method is supplied through `--method`.
- The `step_by_step` function is invoked for step-by-step evaluation.
- The API call passes `model`, `messages`, and `max_tokens`.
- Temperature, top-p, and random seed are not explicitly configured.
- The function uses the cumulative conversation history through the current step.
- The method stops at the first affirmative error prediction.

**Agent-field conversion verification:**

The command-line argument `--is_handcrafted` is initially parsed as a string.

Before inference, the script converts it into a Boolean:

```python
args.is_handcrafted = (
    True if args.is_handcrafted == "True" else False
)
```

The underlying function then selects:

```python
index_agent = "role" if is_handcrafted else "name"
```

This correctly distinguishes the two dataset categories.

The saved Algorithm-Generated prediction file contained 124 recognizable agent names and zero `Unknown Agent` predictions, consistent with correct field selection.

**Prompt formatting issue:**

One prompt string contains the literal placeholder `Step {idx}` because it lacks an f-string prefix.

The immediately preceding prompt text correctly supplies the current step number.

The potential effect of this formatting issue has not been measured, and its presence in the original repository revision has not yet been verified.

**Remaining reproducibility limitations:**

- Exact model snapshot not recorded.
- No fixed random seed.
- Explicit sampling settings not provided.
- Full original-versus-adapted implementation comparison not completed.
- Exact published experimental configuration not independently verified.
- The influence of the prompt formatting issue has not been evaluated.

These limitations do not invalidate the recorded outputs but constrain claims of exact reproduction.

### Baseline Artifacts

```text
results/baseline/
├── step_by_step_gpt-4o_alg_generated.txt
├── step_by_step_gpt-4o_handcrafted.txt
├── prediction_exceptions.csv
├── annotation_alignment_audit.csv
├── annotation_mismatch_review.csv
├── annotation_full_trace_timeline.csv
├── annotated_agent_interactions.csv
├── baseline_reproduction_summary.csv
└── baseline_reproducibility_checklist.csv
```

The final two summary/checklist files were specified in Step 9; their successful creation has not yet been confirmed.

### Conclusion

The GPT-4o step-by-step baseline was executed and evaluated on all 184 reference trajectories.

The experiment achieved:

- **36.41% agent attribution accuracy.**
- **16.30% decisive-step attribution accuracy.**
- **95.65% prediction coverage.**

The baseline results demonstrate the performance of the executed configuration against the original Who_and_When annotations.

The experiment also identified important methodological considerations involving model abstentions, annotation alignment, access to ground-truth answers, and reproducibility.

The baseline inference and evaluation objectives are complete. Exact replication of the published experimental configuration remains unverified.

---

## 6. Detection Lag Analysis

### Objective

Extend the baseline failure-attribution work by identifying the earliest interaction at which evidence of the annotated decisive error becomes detectable.

The primary outcome will be detection lag.

### Proposed Detection Criteria

A candidate detection step must satisfy the following principles:

1. **Temporal validity:** The judgment uses only the trace prefix through the evaluated step.
2. **Error specificity:** The evidence relates to the annotated decisive mistake, not an unrelated minor error.
3. **Observability:** The available interaction contains sufficient evidence to identify the relevant mistake.
4. **Reproducibility:** The annotation records the evidence and rationale supporting the detection decision.
5. **Causal consistency:** The selected detection step should not precede the annotated mistake step unless an annotation inconsistency is being investigated.

The precise annotation protocol must be finalized and tested before large-scale analysis.

### Planned Annotation Variables

| Variable             | Description                                    |
| -------------------- | ---------------------------------------------- |
| `trace_id`           | Unique trajectory identifier                   |
| `category`           | Dataset category                               |
| `trace_length`       | Number of interactions                         |
| `mistake_agent`      | Original annotated responsible agent           |
| `mistake_step`       | Original annotated decisive step               |
| `detection_step`     | Earliest step satisfying detection criteria    |
| `detection_lag`      | Difference between detection and mistake steps |
| `detection_evidence` | Supporting interaction evidence                |
| `detection_reason`   | Explanation of the detection judgment          |
| `confidence`         | Confidence in the annotation                   |
| `review_status`      | Annotation review or adjudication status       |

Ambiguous and undetectable cases will be tracked separately rather than assigned arbitrary detection steps.

### Planned Analysis

The analysis will investigate:

- Distribution of detection lag.
- Median and mean detection lag.
- Proportion of errors detectable immediately.
- Relationship between trace length and detection lag.
- Differences between Algorithm-Generated and Hand-Crafted trajectories.
- Differences across error characteristics, where defensible categories can be established.
- Sensitivity to the six structural annotation exceptions.
