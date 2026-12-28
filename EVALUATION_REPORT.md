# Assignment 01: PR Description Generator
## Prompt Engineering Evaluation Report

## 1. Objective

The objective of this assignment is to design,
evaluate, and iteratively improve a system prompt
for generating accurate, structured, and
review-ready pull request descriptions from
developer-provided change notes.

The experiment compares three versions of the
system prompt:

- V1: Baseline Prompt
- V2: Structured Prompt
- V3: Risk-Aware Prompt

## 2. Scope

The evaluation uses five software engineering
test cases covering:

1. Bug fix - Email search.
2. Feature enhancement - File upload limit.
3. Refactoring - ContactMapper.
4. UI bug fix - Duplicate form submission.
5. Integration testing - Empty orders response.

The prompts are evaluated against the following
quality dimensions:

- Technical accuracy
- Instruction adherence
- Factual grounding
- Output structure
- Testing coverage
- Edge-case identification
- Potential risk identification
- Conciseness
- Unsupported claims

The evaluation is performed manually using
Google AI Studio.

The scope is limited to five selected test cases.
Independent validation, prompt injection testing,
and quantitative token cost analysis are outside
the current evaluation scope.

## 3. Experimental Methodology

### 3.1 Experimental Setup

- Platform: Google AI Studio
- Evaluation type: Manual evaluation
- Prompt versions: V1, V2, and V3
- Test cases per version: 5
- Total evaluated outputs: 15
- Execution method: Independent chat sessions

### 3.2 Independent Variable

The system prompt version is the independent
variable.

Three prompt versions are evaluated:

- V1: Baseline prompt
- V2: Structured prompt
- V3: Risk-aware prompt

### 3.3 Controlled Variables

The following variables are kept consistent
across prompt versions:

- AI model
- Model configuration
- User input
- Evaluation environment
- Evaluation quality dimensions

Fresh chat sessions are used to minimize
the influence of previous conversation context.

### 3.4 Dependent Variables

The generated outputs are evaluated based on:

- Technical accuracy
- Instruction adherence
- Factual grounding
- Output consistency
- Testing coverage
- Edge-case coverage
- Risk identification
- Conciseness
- Unsupported claims

### 3.5 Evaluation Process

1. Configure the system prompt.
2. Submit the selected test input.
3. Generate the PR description.
4. Save the original model response.
5. Evaluate the response manually.
6. Record observations and limitations.
7. Compare outputs across prompt versions.
8. Improve the prompt based on findings.

### 3.6 Evaluation Limitations

Each prompt version was evaluated once per
test case. Model output variability was not
measured through repeated runs.

The same test cases were used for iterative
prompt improvement and evaluation.

Therefore, the results do not establish
performance on unseen inputs.

## 4. Evaluation Rubric and Scoring Criteria

### 4.1 Evaluation Criteria

| Criteria | Description |
|---|---|
| Technical Accuracy | Preserves the technical facts provided in the input. |
| Instruction Adherence | Follows the system prompt instructions. |
| Factual Grounding | Avoids fabricated information and unsupported claims. |
| Output Structure | Produces a clear and organized PR description. |
| Testing Coverage | Suggests relevant and actionable verification steps. |
| Edge-Case Coverage | Identifies relevant boundary, negative, and failure scenarios. |
| Risk Identification | Identifies relevant potential risks without presenting them as confirmed defects. |
| Conciseness | Avoids unnecessary details and repetition. |

### 4.2 Classification Criteria

#### PASS

- Preserves all essential technical facts.
- Satisfies the primary task requirements.
- Produces a useful and reviewable output.
- May contain minor improvement opportunities.

#### PARTIAL

- Satisfies the primary task requirements.
- Contains significant omissions or quality gaps.
- Requires additional human review or revision.

#### FAIL

- Misrepresents essential technical facts.
- Fabricates important information or test results.
- Fails to satisfy critical task requirements.
- Produces an unreliable or unusable output.

### 4.3 Pass Rate Calculation

Strict Pass Rate (%) =
(Number of PASS cases / Total test cases) × 100

PARTIAL cases are not counted as PASS.

### 4.4 Evaluation Approach

Each response is evaluated manually using
qualitative observations and an overall
classification of PASS, PARTIAL, or FAIL.

The rubric formalizes the criteria used during
the iterative evaluation. It was not fully
established before the initial experiment.

No automated scoring or independent reviewer
validation was performed.

## 5. Test Results and Comparative Analysis

### 5.1 Test Case Results

| Test Case | V1 | V2 | V3 |
|---|---|---|---|
| Email Search | PARTIAL | PASS | PASS |
| Upload Limit | PASS | PASS | PASS |
| ContactMapper | PASS | PASS | PASS |
| Save Button | PASS | PASS | PASS |
| Orders Integration Test | PASS | PASS | PASS |

### 5.2 Overall Results

| Metric | V1 | V2 | V3 |
|---|---|---|---|
| Total Test Cases | 5 | 5 | 5 |
| Passed | 4 | 5 | 5 |
| Partial | 1 | 0 | 0 |
| Failed | 0 | 0 | 0 |
| Strict Pass Rate | 80% | 100% | 100% |

### 5.3 Qualitative Comparison

| Criteria | V1 | V2 | V3 |
|---|---|---|---|
| Technical Accuracy | Good | Good | Good |
| Output Structure | Variable | Consistent | Consistent |
| Factual Grounding | Good | Good | Improved |
| Testing Coverage | Basic | Moderate | Detailed |
| Edge-Case Coverage | Limited | Moderate | Strong |
| Risk Identification | Limited | Limited | Strong |
| Conciseness | Strong | Good | Needs Improvement |
| Output Length | Short | Moderate | Longer |
| Unsupported Claims | Limited Observations | Present | Reduced but Present |

### 5.4 Key Findings

- V2 improved output structure and consistency
  compared to V1.

- V3 improved edge-case identification,
  regression testing, and risk identification.

- V3 demonstrated better differentiation
  between intended and verified behavior.

- V3 still produced occasional unsupported
  assurances and repetitive information.

- V2 and V3 achieved identical pass rates,
  but V3 provided more comprehensive outputs.

- Increased output length may increase token
  consumption and operational costs.

### 5.5 Result Interpretation

The results indicate that iterative prompt
engineering improved output quality on the
selected test cases.

However, identical pass rates do not imply
identical output quality.

The V1 Test Case 01 classification is based
on the recorded evaluator notes rather than
an independent review of the raw response.

The qualitative ratings are based on manual
observations, not numerical measurements.

Actual token consumption, execution cost,
and response latency were not measured.