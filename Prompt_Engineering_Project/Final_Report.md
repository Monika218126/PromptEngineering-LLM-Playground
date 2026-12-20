# Prompt Engineering Experiment & Evaluation

## A Comparative Study of Zero-shot, Few-shot, Step-by-Step and Structured JSON Prompting

**Project type:** No-code AI experiment  
**Platform:** Google AI Studio  
**Model:** Add the exact Gemini model/version used  
**Domain:** Artificial Intelligence and Machine Learning

---

## 1. Introduction
Prompt engineering is the process of designing and refining instructions given to an AI model to guide its responses. Large Language Models can perform many tasks, and the wording, examples, constraints and requested output format can affect their responses.

This project examines three areas:
1. Zero-shot and few-shot prompting for sentiment classification.
2. Direct and step-by-step prompting for a mathematical word problem.
3. Structured JSON prompting for transaction information extraction.

## 2. Objectives
- Understand zero-shot and few-shot prompting.
- Compare responses with and without examples.
- Examine whether requesting key steps makes a calculation easier to verify.
- Extract information from unstructured text into JSON.
- Evaluate output consistency, correctness and formatting.
- Understand the limitations of prompt-based evaluation.

## 3. Tools and Technologies
| Tool / technology | Purpose |
|---|---|
| Google AI Studio | Run prompts |
| Gemini | Large Language Model |
| JSON | Structured data format |
| Text files | Store prompts and outputs |
| Markdown | Project documentation |

## 4. Experiment 1 — Zero-shot vs Few-shot Prompting

### 4.1 Aim
Compare sentiment classification with no examples (zero-shot) and with labelled examples (few-shot).

### 4.2 Dataset
Five customer reviews are included in `Experiment_1/Zero_Shot_Prompt.txt` and `Experiment_1/Few_Shot_Prompt.txt`.

### 4.3 Results
| Review | Zero-shot | Few-shot |
|---|---|---|
| Fast delivery and product works perfectly | Positive | Positive |
| Package broken; support ignored customer | Negative | Negative |
| Arrived yesterday; not tried yet | Neutral | Neutral |
| Good quality, but price too high | Neutral | Neutral |
| Loves design and would buy again | Positive | Positive |

Agreement = 5/5 × 100 = **100%**.

### 4.4 Analysis
The supplied outputs are identical for all five reviews. Zero-shot prompting performed well on this small set. Few-shot examples communicate the expected classification pattern, but did not change the observed labels. This agreement score is not an independently measured accuracy score because a separate ground-truth annotation set was not provided.

### 4.5 Conclusion
Both methods produced consistent classifications on the selected examples. Larger and more diverse data would be needed for a stronger comparison.

## 5. Experiment 2 — Step-by-Step Reasoning Prompting

### 5.1 Aim
Compare a direct-answer prompt with a prompt requesting key calculation steps.

### 5.2 Problem
A student buys three notebooks at ₹40 each and two pens at ₹15 each. The shop gives a 10% discount. The student pays ₹150. Find the change.

### 5.3 Correct reference calculation
- Notebooks: 3 × ₹40 = ₹120
- Pens: 2 × ₹15 = ₹30
- Total: ₹150
- Discount: 10% × ₹150 = ₹15
- Discounted bill: ₹135
- Change: ₹150 − ₹135 = **₹15**

### 5.4 Evaluation
Run both prompts in Google AI Studio and paste the exact outputs into the `Experiment_2` actual-output files. Then compare correctness, visibility of calculations and ease of verification. The reference answer is not a substitute for a recorded model response.

### 5.5 Conclusion
Complete this conclusion after checking both actual responses. A prompt requesting key steps can make a solution easier to inspect, but does not guarantee that the calculations are correct.

## 6. Experiment 3 — Structured Output Using JSON

### 6.1 Aim
Extract transaction information from unstructured text and return a consistent JSON object.

### 6.2 Required fields
| Field | Required type |
|---|---|
| name | String or null |
| date | YYYY-MM-DD string or null |
| amount | Number or null |
| currency | String or null |

### 6.3 Test cases
Five test inputs are provided in `Experiment_3/`. They cover complete information, alternate date formatting, and missing date, name or amount.

### 6.4 Evaluation method
Run each test separately. Save the exact raw Gemini response, then check:
1. Whether the output is valid JSON.
2. Whether all four keys are present.
3. Whether the extracted values match the input.
4. Whether missing information is represented as null.

Success rate = (tests passing both syntax and value checks ÷ 5) × 100.

### 6.5 Conclusion
Complete this section after all five actual responses have been evaluated. Structured prompting can help produce machine-readable data, but outputs should be validated before use in an application.

## 7. Overall Comparison
| Technique | Main purpose | Evaluation |
|---|---|---|
| Zero-shot | Perform task without examples | 5 labels recorded |
| Few-shot | Provide examples of expected behaviour | Same 5 labels recorded |
| Direct prompt | Request a concise answer | Actual run pending |
| Step-by-step prompt | Request key calculation steps | Actual run pending |
| JSON prompting | Extract structured fields | Five actual runs pending |

## 8. Key Learnings
- Zero-shot prompting can perform a task without examples.
- Few-shot prompting demonstrates the desired pattern through examples.
- Asking for key steps can make calculations easier to verify.
- JSON instructions can define predictable keys and data types.
- Missing-value rules help discourage invented information.
- AI responses should be checked rather than assumed to be correct.

## 9. Limitations
- Experiment 1 uses only five reviews.
- Agreement between prompts does not prove real-world accuracy.
- Results can vary across models and model settings.
- Experiments 2 and 3 require actual runs and evaluation before final results can be reported.
- Prompting alone does not guarantee valid JSON or factual correctness.

## 10. Future Enhancements
- Use a larger labelled review dataset.
- Test ambiguous and mixed-sentiment reviews.
- Compare more than one LLM.
- Automate JSON parsing and schema validation.
- Integrate the prompts into a Python application.

## 11. Final Conclusion
This project studies how prompt design influences LLM responses through sentiment classification, mathematical problem solving and structured information extraction. The first experiment records matching zero-shot and few-shot classifications on five examples. The remaining experiments provide a repeatable evaluation procedure; their final findings should be added after collecting and checking the actual Gemini outputs.

## 12. AI-use declaration
An AI assistant was used to help organise the project structure, draft prompts and prepare documentation. The student should run the experiments, verify the outputs, understand the methods and follow the institution's AI-use policy.
