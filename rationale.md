# MediCare Follow-Up Agent: Design Rationale and Interview Preparation

This document explains what the notebook `MediCare_FollowUp_Agent.ipynb` does, why each decision was made, which alternatives were considered, where the weak points are, and how to answer the questions an interviewer is likely to ask.

---

## 1. The solution in one paragraph

The notebook loads 100 patient records and explores them (Task 1). It then gives an LLM four Python tools: look up a patient, compare their lab and vitals with published reference ranges, list patients who missed their last appointment, and record a follow-up action (Task 2). A short hand-written loop lets the LLM decide which tools to call, in what order, and when it has enough information (Task 3). The agent then assesses one patient end to end (Task 4) and runs autonomously over the 15 patients who missed their last appointment, producing a ranked follow-up plan and a CSV for the care team (Task 5). The tools only report facts and store actions. Every clinical judgement (risk level, priority, what to do) is made by the LLM, as the brief requires. Patient names never reach the LLM: the model works with IDs, and names are joined back locally.

---

## 2. Status and what has not been verified

- **Not yet run against a real LLM.** No API key was available while building it, and running a local model was ruled out on the build laptop. Everything was tested with a scripted stand-in for the LLM (section 14). The first real run is where the model's judgement shows.
- **The submission needs that real run.** The brief requires all cells to be run with outputs visible. Whoever has the key must run all cells and save the notebook.
- **The content of each task is an interpretation.** The brief lists the five tasks as headings only, and its section 4 (probably evaluation criteria) is missing. Section 6 says how each heading was interpreted.
- **Provider support comes from vendor documentation, not testing** (section 5.2).

---

## 3. How each requirement in the brief is met

| Requirement from the brief | How the notebook meets it |
|---|---|
| Single, self-contained Jupyter notebook | One `.ipynb`. The only external inputs are `patient_data.csv` (same folder) and `.env` (API key). |
| Use an LLM to make decisions; do not hardcode actions | Tools return facts only. The LLM picks tools and decides risk level, priority, due dates and actions. No `if lab > x: action = y` logic exists anywhere. |
| LLM examples: Grok, OpenAI, Anthropic | Uses the OpenAI-compatible Chat Completions API with tool calling. Groq and Anthropic document compatible endpoints, and xAI documents its base URL. All of these are untested (section 5.2). |
| Agent "autonomously orchestrates tool calls" | The LLM controls the loop: which tool, which arguments, how many calls, and when to stop. Python only executes what it asks for. |
| Task 1 to Task 5 | One section per task, in order. |
| API key may be masked | The key is read from `.env` and printed as `****abcd` (last 4 characters only). It never appears in code or outputs. `.gitignore` excludes `.env`. |
| Runs end to end without errors when rerun from top | All state is created in order from the top. Tool failures are returned to the model instead of raising. The client retries rate-limit and server errors 5 times. Tested end to end with a stand-in LLM. |
| Max 250 lines of code, excluding markdown and comments | 228 lines, excluding blank and comment-only lines. Docstrings are counted as code. |
| All cells run, outputs visible | Must be done by whoever has the API key: Run All, then save. |

---

## 4. Architecture

```
          user task (e.g. "Assess patient P0008")
                         |
                         v
   +----------------- run_agent loop -----------------+
   |  messages + tool schemas --> LLM                 |
   |        |                                         |
   |        +-- asks for tools? --> call_tool() ----+ |
   |        |                       (Python, df)    | |
   |        |   <-- tool results as JSON, no names -+ |
   |        |                                         |
   |        +-- no tool calls? --> final JSON answer  |
   +--------------------------------------------------+
                         |
                         v
   assessment / ranked plan (names joined locally) + ACTION_LOG + trace
```

There are three layers, each with one job:

1. **Data layer**: a pandas DataFrame `df`, with two derived columns: `days_overdue` and `n_conditions`.
2. **Tool layer**: four deterministic functions that read `df` and write to `ACTION_LOG`. They are easy to unit test and can't hallucinate.
3. **Reasoning layer**: the LLM, which receives a system prompt, a task and tool schemas, and returns tool requests or a final answer.

### Why split it this way

- **Facts are computed and judgements are delegated.** An LLM is unreliable at arithmetic and lookups but good at weighing several signals together, such as "high BNP, dizziness, missed appointment, 189 days overdue". So the lookups and comparisons are Python and the weighing is the LLM.
- **The brief demands it.** "Do not hardcode logic for actions that should be decided by the LLM." Reference ranges are facts, like the normal range printed on a lab report. They aren't decisions, so they belong in a tool.
- **Auditability.** Every number the LLM used is in the trace and came from a tool, so a reviewer can check any claim in the final answer against the data.

---

## 5. Key design decisions and the alternatives considered

### 5.1 A hand-written loop instead of LangChain, LangGraph, CrewAI or AutoGen
- **Why:** the loop is about 20 lines and every step is visible. It fits the 250-line limit, adds no heavy dependencies, and is easy to explain line by line in an interview. Frameworks hide the message flow, which is the very thing the interview is assessing.
- **Trade-off:** no built-in persistence, checkpointing, human approval steps or tracing UI.
- **What I'd use in production:** LangGraph (or similar) for checkpointing, human-in-the-loop approval of actions and resumable runs, plus a tracing tool such as LangSmith, Langfuse or OpenTelemetry.

### 5.2 The OpenAI-compatible API instead of one vendor's SDK
- **Why:** the brief names several providers, and one client covers the providers that implement this API. Switching provider is a `.env` change, not a code change.
- **What the vendor documentation says (checked; none of it tested):**
  - **OpenAI:** native API.
  - **Groq:** OpenAI-compatible at `https://api.groq.com/openai/v1` ([Groq docs](https://console.groq.com/docs/openai)). A temperature of 0 is converted to 1e-8.
  - **Anthropic:** OpenAI SDK compatibility at `https://api.anthropic.com/v1/` ([Anthropic docs](https://platform.claude.com/docs/en/api/openai-sdk)). Anthropic describes this layer as meant mainly for testing and comparing models, not production. It also ignores the `strict` setting for tool schemas.
  - **xAI Grok:** the base URL `https://api.x.ai/v1` is documented. Its current function-calling guide uses xAI's Responses API ([xAI docs](https://docs.grok.com/docs/guides/function-calling)). Third-party guides show Chat Completions working on that URL, but I didn't confirm Chat Completions tool calling in xAI's own docs. Test it before relying on it.
- **Trade-off:** provider-specific features aren't used, such as prompt caching or strict structured outputs.

### 5.3 Native tool calling instead of ReAct text parsing
- **Why:** modern models return structured `tool_calls` with JSON arguments. That avoids fragile regex parsing of "Action: ... Action Input: ..." text, and it supports parallel tool calls in one turn, which the Task 5 run benefits from.

### 5.4 Final answer as JSON requested in the prompt, parsed leniently
- **Why:** the care team needs structured output (rank, risk level, contact window) to build a table and CSV. Providers differ in how they support `response_format` together with tools. For example, Anthropic's compatibility layer accepts only `json_schema` with `strict: true`. So the format is requested in the prompt instead. `parse_json` extracts the `{...}` block, which handles models that wrap JSON in markdown fences or add a sentence before it.
- **Fallback:** if parsing fails, the raw reply is kept under `raw_reply`, so nothing is lost and later cells still run.
- **What I'd use in production:** provider structured outputs or a Pydantic schema with validation and one automatic retry on invalid output.

### 5.5 Tool errors go back to the model instead of raising
- **Why:** an unknown patient ID or a bad argument is information the model can act on. It can correct the ID, skip the patient, or report the problem. Raising would kill the whole run for one bad call. `call_tool` catches every exception and returns `{"error": "..."}`.
- **Tested:** the test run called a non-existent tool and a non-existent patient (P9999). Both returned errors and the run continued.

### 5.6 `max_steps` and failing loudly
- **Why:** an LLM can loop, for example by re-fetching the same patient. A step cap bounds cost and time. The default is 15 steps; Task 5 uses 40 because it covers 15 patients.
- **Why raise instead of returning partial results:** a silent partial plan could leave patients unflagged. In a clinical setting a visible failure is safer than a quiet gap. An alternative would be to return partial results with an explicit `incomplete` flag.

### 5.7 Temperature 0 by default, configurable
- **Why 0:** it reduces run-to-run variation, which matters when the same patient should get the same risk level.
- **Caveat:** it doesn't guarantee determinism, and some reasoning models reject the parameter. Setting `LLM_TEMPERATURE=` (empty) in `.env` leaves it out of the request, so no code edit is needed. Both paths were tested.

### 5.8 Retries
- The OpenAI client is created with `max_retries=5`. The SDK default is 2. The SDK retries connection errors, rate limits (429) and server errors with backoff. Task 5 makes about 50 tool calls, so free-tier keys can hit rate limits.

### 5.9 Task 5 as one autonomous run instead of a Python loop over patients
- **Why:** the agent discovers the cohort itself with `find_missed_appointments`. It sees all patients in one context, so it can rank them against each other, and ranking is the output the care team needs. A Python `for patient in missed:` loop would hardcode the orchestration that the brief wants the agent to do.
- **Risk:** in a long context the model may skip a patient. **Mitigation:** the coverage check compares the agent's output with the ground truth from `df` and prints any missing or unexpected IDs.
- **At scale (1,000+ patients):** one context doesn't scale. Use map-reduce: assess each patient in its own agent run (parallel, cheaper, failures isolated), then do one ranking pass over the compact assessments.

### 5.10 `ACTION_LOG` written through a tool, as well as the final JSON
- **Why:** recording an action is a side effect. In a real system it would create a task in a care-management system, so it belongs behind a tool with validation (valid patient ID, valid priority, non-negative due days). The tool also computes the due date, so the LLM never does date arithmetic.
- **Benefit:** the final JSON and the action log can be cross-checked.

### 5.11 Two scales: `priority` on actions and `risk_level` on patients
- **Why:** a patient's risk (High/Medium/Low) is different from the urgency of one task. A High-risk patient can have a "low" priority task like a diet leaflet. The `priority` enum (`urgent/high/medium/low`) is enforced in the tool schema and in the tool itself.

### 5.12 Snapshot date derived from the data instead of `datetime.now()`
- **Why:** `last_visit_date + days_since_last_visit` equals 2024-12-31 for all 100 rows. Using today's real date would make every patient look a year or more overdue, and results would change depending on when the notebook runs. Deriving it keeps the notebook reproducible and consistent with the data's own `days_since_last_visit`.

### 5.13 Patient names withheld from the LLM (data minimisation)
- **How:** `PRIVATE_FIELDS = ["patient_name"]`.
  - `get_patient_record` drops the name.
  - `find_missed_appointments` doesn't include it.
  - `create_follow_up_action` keeps the name in the local `ACTION_LOG` but leaves it out of what it returns to the model.
  - Task 5 joins names back from `df` locally, and drops any name the model might invent.
- **Why:** the model doesn't need a name to judge clinical risk, so it shouldn't receive one. Age, gender and diagnosis are still sent because they are clinically relevant.
- **Tested:** the stand-in LLM checked every request it received for any of the 100 patient names. None appeared.
- **Not done:** gender, age, diagnosis and notes still go to the provider. In real deployments, that data is still sensitive health data (section 10).

### 5.14 API key in `.env`
- **Why:** it keeps the key out of the notebook and its outputs, which is the brief's "mask the API key" requirement. It also keeps the key out of git history and shared files; `.gitignore` excludes `.env`. The assert gives a clear message if the key is missing, instead of a confusing authentication error.

---

## 6. Task-by-task rationale (and how each heading was interpreted)

### Task 1: Data loading and exploratory analysis
Interpreted as: data quality checks, plus the patterns that matter for follow-up care.

| Step | Why |
|---|---|
| Parse dates at load time | Enables date arithmetic for overdue calculations. |
| Missing-value and duplicate-ID check | Basic integrity check before an agent relies on the data. Result: 0 missing, 0 duplicates. |
| Derive the snapshot date and check it's identical for all rows | Establishes "today" for the whole notebook and proves the data is internally consistent. |
| `days_overdue`, clipped at 0 | A patient whose visit is in the future is not "negatively overdue". |
| `n_conditions` | Shows how many patients have comorbidities. |
| Split compound diagnoses, normalise "CKD" | "Type 2 Diabetes, CKD" counts towards both conditions. Without normalising, "CKD" and "Chronic Kidney Disease" would be two different conditions. |
| Missed-appointment % per condition | Shows where adherence problems are concentrated. |
| Lab summary per test and unit | Each test has a different unit and scale, so one "lab_value" distribution would be meaningless. |
| Data-quality checks | Finds problems the agent must not trust blindly (section 9). |
| Four charts | Condition burden, missed rate, overdue distribution, and BP coloured by missed status. |

### Task 2: Tools
Interpreted as: fact-only tools the LLM can call. See section 7.

### Task 3: Agentic loop
Interpreted as: a tool-calling loop where the LLM controls the flow. See sections 5 and 8.

### Task 4: Single patient analysis
Interpreted as: a full assessment of one patient, from ID only to recorded actions.
- **Why P0008:** heart failure with BNP 1100.1 pg/mL, BP 155/106, SpO2 92%, and the note "Patient reports dizziness and fatigue". Several concerning signals make the agent's reasoning visible. `PATIENT_ID` can be changed to any patient.
- **What is shown:** the tool-call trace, the final JSON (risk level, risk factors, actions, rationale) and the actions the agent stored.
- **What to look for in the output:** the model should fetch data before judging. It should cite real values and record actions with sensible urgency, such as prompt clinician escalation for possible heart-failure decompensation.

### Task 5: Missed appointment follow-up
Interpreted as: an autonomous, ranked plan for every patient who missed their last appointment.
- One autonomous run over the cohort (see 5.9), with a ranked table, a summary, a coverage check and `follow_up_plan.csv`.
- **The 15 patients:** P0018, P0031, P0036, P0041, P0043, P0058, P0062, P0063, P0066, P0069, P0070, P0076, P0081, P0098, P0099.
- **Patients a sensible model should rank near the top**, for discussion:
  - **Heart failure with BNP above 900:** P0018 (952.3), P0058 (913.0), P0098 (1033.8, also "missed doses").
  - **P0076:** PHQ-9 21.6 (severe depression), which needs a timely clinician and safety check.
  - **P0066:** diabetes with CKD, HbA1c 10.1, BP 158/103, 277 days overdue.
  - **P0099:** diabetes with hypertension, HbA1c 9.8, SpO2 91, 280 days overdue.
  - **P0063:** a data-quality problem (106/110 BP) plus dizziness. The right action includes re-measuring, not trusting the record.
- **Likely lower:** P0036 (HbA1c 6.2, at goal, though BP 181/92 is high) and P0070 (osteoarthritis, pain 3.6, although "dizziness and fatigue" is noted).

These are expectations for discussion, not hardcoded rules. The LLM's ranking may differ, and explaining any difference makes a good interview conversation.

---

## 7. Tool design

| Tool | Returns | Design notes |
|---|---|---|
| `get_patient_record(patient_id)` | The full row as JSON, without the name, with dates as `YYYY-MM-DD` | IDs are normalised (`strip().upper()`), so "p0008 " works. An unknown ID returns `{"error": ...}`. |
| `check_clinical_flags(patient_id)` | For the lab and each vital: value, reference range, status, `outside_range_by`, guideline context. Also missed/overdue facts and data-quality issues. | Facts and context, never a risk label. Only out-of-range vitals are returned, to keep the context small. |
| `find_missed_appointments()` | ID, age, diagnosis, days since visit and days overdue for each patient who missed their last appointment | **Not** sorted by urgency, because ranking is the LLM's job. |
| `create_follow_up_action(patient_id, action, priority, due_within_days)` | The stored entry (without the name), with a computed `due_date` | Validates the ID, the priority enum and non-negative days. The tool does the date arithmetic. |

### Why `outside_range_by` exists
Almost every patient has something out of range: 87 of 100 have at least one abnormal vital, and every BNP value is above the outpatient cut-off. A plain "high/low" flag would barely separate patients. `outside_range_by` tells the model how far off each value is, so it can tell BNP 77 from BNP 1,100 without doing arithmetic. It is still a fact, not a decision.

### Why tool results are JSON with explicit fields
- LLMs read structured, labelled data more reliably than prose or DataFrame text dumps.
- Pandas and numpy types are converted to plain Python types (`int(...)`, `float(...)`, `to_json`), so serialisation never fails. `json.dumps(default=str)` in the loop is a final safety net.

### Reference values used, with sources

| Test | Bound in tool | Context given to the LLM | Source |
|---|---|---|---|
| HbA1c | high above 6.9 % | goal < 7% for most non-pregnant adults with diabetes | [ADA](https://professional.diabetes.org/sites/dpro/files/2024-12/t1d-glycemic-management.pdf); ADA also allows less stringent goals such as < 8% for some patients ([ADA glycemic targets](https://professional.diabetes.org/sites/default/files/media/glycemic_targets_v6.pdf)) |
| BNP | high above 35 pg/mL | rule-out < 35 outpatient, < 100 acute; higher values mean worse prognosis in known HF | [ESC](https://esc365.escardio.org/journal/60801); prognosis: [NICE via NCBI](https://www.ncbi.nlm.nih.gov/books/NBK536086/) |
| FEV1% | low below 80 % | GOLD grades: ≥ 80 mild, 50-79 moderate, 30-49 severe, < 30 very severe | [GOLD grading table, NCBI StatPearls](https://www.ncbi.nlm.nih.gov/books/NBK559281/table/article-26083.table0/) |
| eGFR | low below 60 | KDIGO G3a 45-59, G3b 30-44, G4 15-29, G5 < 15 | [KDIGO categories, NCBI](https://ncbi.nlm.nih.gov/books/NBK279103/table/diab-nephropth-hyprt.T.glomerular_filtra) |
| BP Systolic (lab) | high above 129 mmHg | ACC/AHA 2017 target < 130/80; ≥ 140/90 is stage 2 | [ACC 2017](https://www.acc.org/about-acc/press-releases/2017/11/13/15/35/high-blood-pressure-redefined-for-first-time-in-14-years-130-is-the-new-high); [guideline summary](https://www.cardi-oh.org/files/resources/cardi-oh-2017-acc-aha-hypertension-guideline-highlights-and-common-questions.pdf) |
| Hemoglobin | low below 12 (women) or 13 (men) g/dL, set from the patient's recorded gender | WHO anaemia thresholds | [WHO](https://www.who.int/data/nutrition/nlis/info/anaemia) (women < 120 g/L); men < 13 g/dL: [Lancet Haematology](https://www.thelancet.com/journals/lanhae/article/PIIS2352-3026(21)00351-3/fulltext) |
| TSH | 0.4 to 4.0 mIU/L | on levothyroxine, keep TSH in this range | [American Thyroid Association](https://www.thyroid.org/patient-thyroid-information/ct-for-patients/january-2020/vol-13-issue-1-p-5-6/) |
| PHQ-9 | high above 4 | 5-9 mild, 10-14 moderate, 15-19 moderately severe, 20-27 severe | [Kroenke et al. 2001](https://pmc.ncbi.nlm.nih.gov/articles/PMC1495268/); [cut-points](https://pmc.ncbi.nlm.nih.gov/articles/PMC7801833/) |
| Pain score | high above 3 | cut-points vary by study; commonly 4-6 moderate, 7-10 severe | [Zelman et al.](https://pubmed.ncbi.nlm.nih.gov/16414555/); [Boonstra et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC5043012/) |
| Peak flow | **not assessed** | normal depends on sex, age and height; asthma zones are % of personal best (≥ 80 green, 50-79 yellow, < 50 red), and personal best isn't recorded | [Predicted values depend on height, age, sex](https://pubmed.ncbi.nlm.nih.gov/7925053/); [zones, Cedars-Sinai](https://www.cedars-sinai.org/health-topics/asthma-using-a-peak-flow-meter) |

| Vital | Range in tool | Source |
|---|---|---|
| Systolic BP | 90 to 139 | Flags at the ACC/AHA stage 2 threshold (≥ 140); [summary](https://aliadoshealth.org/wp-content/uploads/2019/09/Hypertension-Algorithm.pdf) |
| Diastolic BP | 60 to 89 | Same (≥ 90) |
| Heart rate | 60 to 100 bpm | Conventional adult resting range. Not checked against a specific guideline. |
| SpO2 | 94 to 100 % | [BTS](https://www.brit-thoracic.org.uk/clinical-resources/guidelines/emergency-oxygen/): target 94-98% for most adults, 88-92% for patients at risk of hypercapnic respiratory failure, such as many with COPD. The tool passes this note to the LLM. |

Content from these sources was rephrased for compliance with licensing restrictions.

**Why the lab BP bound (≤ 129) differs from the vitals BP bound (≤ 139):** the lab entry exists only for hypertension patients, so the treatment *target* applies. The vitals check runs on everyone, so it flags at the stage 2 threshold. Both are given to the LLM with context.

**Why peak flow is "not assessable":** a fixed adult range would be made up. Predicted peak flow depends on sex, age and height, and asthma plans use the patient's personal best, which isn't in the data. Saying "not assessable" is more honest than inventing a range. The value and context are still passed on, so the LLM can reason about it.

**What changed after the audit:**
- Haemoglobin now uses the sex-specific threshold. Five of six patients are now flagged low; previously three men below 13 g/dL were wrongly "normal".
- A PHQ-9 of 5-9 (mild depression) is now flagged; it was previously "normal".
- The BNP bound is now the outpatient rule-out value (35), with the acute value (100) in the context.
- The SpO2 lower bound is now the BTS target (94).
- Peak flow no longer has an unsourced 400-700 range.

**Remaining caveats:**
- The ranges aren't personalised. HbA1c goals are looser for some patients. Gender in this data appears randomly assigned, so the haemoglobin threshold may be applied to the "wrong" sex for a synthetic patient.
- In production, ranges come from the clinic's lab system and clinical governance, not from code.

### Data-quality checks inside the tool
- **Systolic below diastolic:** flagged as a likely entry error (P0063, 106/110).
- **BP lab value vs vitals differ by more than 5 mmHg:** flagged; 15 of 18 "BP Systolic" rows disagree with the vitals.
- **Why in the tool:** the agent should know when the data can't be trusted, so it can recommend re-measuring instead of escalating on a possibly wrong number.

---

## 8. Prompt design and the message flow

### System prompt, rule by rule
| Rule | Why |
|---|---|
| Role and clinic context, plus today's date | Grounds the model, and gives it the snapshot date so "overdue" is consistent. |
| "Use the tools ... never invent or assume patient data" | Main guard against hallucination. |
| "If a tool returns an error or the data looks inconsistent, say so" | Surfaces problems instead of hiding them. |
| "Patient names are withheld for privacy. Refer to patients by ID only." | Stops the model inventing names. |
| "You decide risk level, urgency and actions ... weigh labs, vitals, missed appointments, time since last visit, overdue, age, comorbidities, notes together" | Puts the decision with the LLM (brief requirement) and lists the signals so none is ignored. |
| "Record every action with create_follow_up_action ... specific tasks for the care-coordination team" | Makes actions concrete and stored, and keeps them within the care team's remit. |
| "You support clinicians ... anything needing a clinical decision is an escalation, never a prescription change" | Safety boundary: the agent must not prescribe. |
| "Reply with only the JSON object requested" | Makes the output machine-readable. |

### The message sequence (what the API actually sees)
1. `system`: the rules. `user`: the task, including the JSON format to return.
2. `assistant`: `tool_calls` (for example `get_patient_record` and `check_clinical_flags` in parallel).
3. `tool` (one message per call, linked by `tool_call_id`): the JSON result.
4. Steps 2 and 3 repeat until the assistant replies without tool calls. That reply is the final answer.

The assistant message is rebuilt as a plain dict rather than passing the SDK object back. This avoids sending fields that some providers may reject.

### Why the output format lives in the task prompt, not the system prompt
Task 4 and Task 5 need different output shapes. One system prompt plus a per-task format keeps one agent reusable for different jobs.

---

## 9. What the data shows (and why it matters for the agent)

- **Clean structure:** 100 unique patients, 18 columns, no missing values.
- **Snapshot date:** 2024-12-31 for every row.
- **Missed appointments:** 15 patients (15%). This is the Task 5 cohort.
- **97 of 100 are past their next scheduled visit** (median 160 days overdue). "Overdue" alone can't separate patients, which is a strong argument for an LLM that weighs several signals together.
- **Conditions (compound split):** hypertension 25, heart failure 23, type 2 diabetes 17, anaemia 14, COPD 13, CKD 9, hypothyroidism 9, depression 7, osteoarthritis 7, asthma 6.
- **Missed rate by condition:** type 2 diabetes 24% (4/17), CKD 22% (2/9), COPD 0% (0/13). With only 15 events these differences are **not statistically meaningful**. A Fisher's exact test would be the right test, and it's underpowered here.
- **30 patients have two conditions but only one lab test.** For "Type 2 Diabetes, CKD" there is HbA1c but no eGFR, so the second condition is unmonitored. An agent can reasonably recommend the missing test.
- **Vitals are high across the board:** 60 patients have systolic ≥ 140, 47 have diastolic ≥ 90, 30 have SpO2 ≤ 92, 13 have heart rate > 100. 87 of 100 have at least one vital outside the tool's ranges.
- **Lab values are mostly abnormal for their disease:** all eGFR values are 33.5 to 52.1 (G3a/G3b), all FEV1% values are below 80, and the BNP median is 932.6.
- **Data-quality issues:** P0063 systolic < diastolic. 15 of 18 BP lab values disagree with the vitals.
- **Signs the data is synthetic:**
  - Names and genders look randomly paired (for example "Priya Patel, Male").
  - The notes are 10 template sentences.
  - Vitals don't correlate with diagnosis.
  - 13 of 14 PHQ-9 and pain scores have decimals, although both are integer scales.

**Why this matters:** it explains why the agent is told to flag inconsistencies, why tools report how far values are out of range, and why risk can't come from one field.

---

## 10. Safety, privacy and ethics

- **Human in the loop:** the agent proposes and records actions. In real use, a clinician or care coordinator approves them before any patient contact. The prompt forbids medication changes.
- **Patient data sent to a third-party LLM:**
  - **Done:** names are withheld from every tool result, and this is tested.
  - **Still sent:** age, gender, diagnosis, medication, labs, vitals and notes. That is still health data, so a real deployment would also need:
    - A provider agreement covering health data, such as a BAA under HIPAA in the US.
    - Zero data retention.
    - Region or data-residency controls; India's DPDP Act 2023 is relevant if patients are in India. A self-hosted model is the alternative.
    - Access controls and audit logs.
- **Prompt injection:** the `notes` field is free text. In real data, a note could contain text that looks like an instruction. Mitigations:
  - Treat tool output as data in the prompt.
  - Never give the agent destructive tools.
  - Validate tool arguments, as `create_follow_up_action` does.
  - Restrict the tool set to least privilege.
- **Hallucination:** reduced by tool grounding, temperature 0 and "never invent data". It can be detected by checking that values in the rationale match the tool results.
- **Bias and fairness:** risk rankings should be checked for systematic differences by age or gender. Gender here looks randomly assigned, so that analysis is meaningless on this data but essential on real data.
- **Over-reliance:** the output is decision support, not a diagnosis. Thresholds are general adult values and labelled with their sources.

---

## 11. Known limitations (raise these yourself before you're asked)

1. **No real-LLM run yet** (section 2).
2. **No ground truth:** there are no clinician labels, so the quality of the LLM's risk levels can't be measured on this data.
3. **Ranking may vary between runs and between models.** Temperature 0 helps but doesn't guarantee identical results.
4. **The single-context Task 5 run doesn't scale** beyond tens of patients (see 5.9). The coverage check catches skipped patients but doesn't prevent them.
5. **Reference values are general, not personalised** (section 7).
6. **`ACTION_LOG` is in memory.** It's lost on kernel restart and can contain duplicates if the model records the same action twice. Re-running Task 4 adds more entries; Task 5 displays only its own entries (`ACTION_LOG[before:]`).
7. **`parse_json` takes the first `{` to the last `}`.** It works for one JSON object and could mis-parse a reply containing two separate objects. Structured outputs would fix this.
8. **Cost and latency aren't measured** in the notebook (section 13 gives estimates).
9. **Only one lab test per patient,** and short templated notes limit how much reasoning is possible.
10. **Code density:** staying under 250 lines meant some lines are up to 118 characters long. That is longer than PEP 8's limit, and a reviewer may notice.

---

## 12. How to evaluate the agent

- **Clinical agreement:**
  - Have clinicians label a sample (risk level and urgency), then measure agreement: Cohen's kappa, or weighted kappa for ordered levels.
  - Prioritise **recall on High-risk patients**: missing a high-risk patient costs more than over-flagging one.
- **Ranking quality:** Spearman correlation or NDCG between the agent's ranking and a clinician ranking.
- **Consistency:** run the same cohort several times and measure how often each patient's risk level changes.
- **Groundedness:** automatically check that every number quoted in the rationale appears in that patient's tool results.
- **Tool-use correctness:**
  - Did it fetch data before judging?
  - Did it cover every patient? (The coverage check already does this.)
  - Did it make redundant calls?
- **Safety tests:**
  - Adversarial notes (prompt injection).
  - Impossible values (P0063).
  - An unknown patient ID.
  - A missing lab.
  - Confirm the agent never "prescribes".
- **Regression suite:** fixed test patients with expected risk bands, run on every prompt or model change. Pytest with recorded responses works for this.

---

## 13. Scaling, production and cost

### From prototype to production
| Prototype | Production |
|---|---|
| CSV in memory | EHR/FHIR API or a warehouse table, with access control |
| `ACTION_LOG` list | Tasks written to the clinic's care-management system, with approval status |
| One run in a notebook | A scheduled daily job (Airflow, or a cloud scheduler) that triggers on new labs or missed appointments |
| One context for the whole cohort | Per-patient runs in parallel (async or batch), then a ranking pass |
| Print statements | Structured traces (OpenTelemetry, LangSmith, Langfuse), cost and latency metrics, alerting |
| Prompt-requested JSON | Structured outputs plus Pydantic validation |
| Reference values in code | Ranges from the lab system or a clinical rules service, versioned |
| Manual review of output | Clinician approval UI, with feedback captured for evaluation |

### Rough cost and latency
These are estimates, not measured.
- **Task 4:** about 3 to 4 LLM calls, a few thousand tokens each. Seconds, and fractions of a cent on a small model.
- **Task 5:** about 4 to 8 LLM calls. The context grows to roughly 15 to 30 thousand tokens because it's resent each turn, so perhaps 60 to 150 thousand input tokens in total. That's cents on a small model, more on a frontier model.
- **For 1,000 patients:** per-patient runs avoid the growing context. Prompt caching of the system prompt and tool schemas reduces cost further, through the native SDK where the compatibility layer doesn't support it.

---

## 14. How the notebook was tested

- **Stand-in LLM:** the notebook was executed end to end with `nbclient`, using a scripted fake LLM in place of the API client.
- **Exercised:**
  - Data loading, EDA cells and charts.
  - All four tools, including parallel tool calls.
  - An unknown tool name and an unknown patient ID.
  - Final JSON wrapped in a markdown fence, to test `parse_json`.
  - The Task 5 coverage check and name join, and the CSV export.
- **Privacy check:** on every request, the fake LLM checked the full message history for all 100 patient names. None appeared.
- **Temperature:** run once with temperature 0 and once with the parameter omitted (`LLM_TEMPERATURE=`). Both passed, and the fake LLM confirmed what it received.
- **Tools on every patient:** `get_patient_record` and `check_clinical_flags` ran on all 100 patients with no failures and no names in the output. The missed-appointment list matched the data exactly. Bad IDs, bad priorities and negative due days were rejected.
- **Fresh install:** `requirements.txt` was installed into a new Python 3.12 environment and the notebook ran end to end.
- **Bugs found by testing and fixed:**
  - `get_patient_record` treated `days_since_last_visit` as a date.
  - The haemoglobin and PHQ-9 status errors found in the audit (section 7).
- **Not tested:** a real LLM from any provider. On the first real run, check that it:
  - calls tools before judging,
  - cites real values,
  - covers all 15 patients,
  - produces a clinically sensible ranking.

---

## 15. Likely interview questions, with suggested answers

### Concept and design
**Q: What makes this "agentic" rather than a pipeline?**
The LLM controls the flow: it decides which tools to call, with which arguments, how many times, and when it has enough information to stop. A pipeline would hardcode "fetch, check, score, act". Here Python only executes what the model asks for.

**Q: Where exactly is the line between "hardcoded" and "LLM-decided"?**
Facts are hardcoded: lookups, reference ranges, how far a value is out of range, date arithmetic, data validation. Judgements belong to the LLM: risk level, priority, what action, how soon, ranking. A reference range is like the normal range on a lab report. It doesn't say what to do.

**Q: Why not just compute a risk score in Python? Wouldn't that be more reliable?**
For a production clinical system a validated deterministic score is more auditable. NEWS2 is one example, but it needs respiratory rate, temperature and consciousness, which this data lacks. The brief explicitly asks for LLM decisions. The best real design is hybrid: validated scores as tool outputs, with the LLM combining them with context (notes, adherence, comorbidities) and writing actions a coordinator can act on.

**Q: Why no LangChain / LangGraph?**
Transparency, the 250-line limit, and fewer dependencies. The loop is 20 lines and shows exactly how tool calling works. I'd use LangGraph in production for checkpointing and human approval.

**Q: Why the OpenAI SDK if you could use Grok or Anthropic?**
Groq and Anthropic document OpenAI-compatible endpoints, so one client can reach several providers. xAI's current guide uses its Responses API, so I'd test Grok first, or switch to xAI's own SDK if Chat Completions tool calling misbehaves. Anthropic recommends its native SDK for production.

**Q: Why four tools? Why not one "get everything" tool?**
Separation of concerns: each tool has one purpose and is easy to test. It lets the agent fetch only what it needs, and it keeps the trace readable. One giant tool would hide the agent's reasoning; too many tiny tools would waste turns.

**Q: Why does `check_clinical_flags` return guideline context strings and `outside_range_by`?**
The context gives the LLM clinical grounding, such as the outpatient BNP cut-off or the PHQ-9 bands, without making the decision for it. `outside_range_by` lets it see magnitude without arithmetic. Almost everyone is "abnormal" in this data, so magnitude is what separates patients.

**Q: Why is `find_missed_appointments` not sorted by urgency?**
Sorting would be a hardcoded prioritisation decision. Ranking is the agent's job.

### Agent loop mechanics
**Q: Walk me through `run_agent`.**
- Build messages (system plus task).
- Loop up to `max_steps`:
  - Call the LLM with the tool schemas.
  - If there are no tool calls, parse and return the final answer.
  - Otherwise append the assistant message with its tool calls, run each tool, and append each result as a `tool` message with the matching `tool_call_id`.
- If the cap is hit, raise.

**Q: What is `tool_call_id` for?**
It links each tool result to the request that produced it. That's required when the model makes several calls in one turn.

**Q: What happens if the model calls a tool that doesn't exist, or passes bad arguments?**
`call_tool` returns `{"error": ...}` as the tool result, and the model can correct itself. This was tested.

**Q: What if the model never stops?**
`max_steps` caps it and raises a clear error, so cost is bounded and a partial plan isn't silently accepted.

**Q: What about rate limits?**
The client retries rate-limit and server errors 5 times with backoff. For large cohorts I'd add explicit concurrency limits and per-patient runs.

**Q: What if the model ignores the tools and answers from imagination?**
The prompt forbids it, and the trace exposes it, because zero tool calls would show. In evaluation, a groundedness check catches it. Forcing a tool call on the first turn is another option, for providers that support `tool_choice="required"`.

**Q: How do you handle the final output not being valid JSON?**
`parse_json` extracts the `{...}` block, which tolerates code fences and extra text. If that fails, the raw reply is kept and later cells still run. In production I'd use structured outputs with schema validation and one retry.

**Q: Why rebuild the assistant message as a dict instead of passing it back directly?**
The SDK object can carry extra fields that some compatible providers may reject. A minimal dict is portable.

**Q: Why temperature 0, and what if the model rejects it?**
More consistent assessments for the same patient. It isn't a guarantee of determinism. If a model rejects the parameter, `LLM_TEMPERATURE=` in `.env` leaves it out.

### Task specifics
**Q: Why one agent run for all 15 patients in Task 5?**
The agent finds the cohort itself and ranks patients against each other in one context. The coverage check guards against skipped patients. At larger scale I'd switch to per-patient runs plus a ranking pass.

**Q: How do you know the agent covered everyone?**
The coverage cell compares the IDs in the agent's output with the ground truth from `df` and prints missing and unexpected IDs.

**Q: Why P0008 for Task 4?**
Several clear risk signals (BNP 1100, BP 155/106, SpO2 92%, dizziness) make the reasoning visible. Any ID works.

**Q: What would you expect the agent to do with P0063?**
Flag the impossible BP reading (106/110) as a probable entry error. It should recommend re-measuring BP, and escalate based on the symptoms (dizziness, fatigue) and SpO2 92%, rather than trusting the numbers.

**Q: Why derive "today" from the data?**
Reproducibility, and consistency with `days_since_last_visit`. With the real current date everyone would look a year or more overdue.

**Q: The brief only gives task headings. How did you decide what each task should contain?**
I interpreted each heading by what a care team would need. The interpretation is written at the top of the notebook and in section 6, so a reviewer can see it and challenge it.

### Clinical reference values
**Q: Why a BNP bound of 35 and not the familiar 100?**
This is an outpatient clinic. ESC rule-out values are 35 pg/mL for ambulatory patients and 100 for acute presentations. Both are passed to the model as context. Every BNP patient here is above 35, so `outside_range_by` is what lets the model tell 77 from 1,100.

**Q: Why is haemoglobin sex-specific?**
WHO anaemia thresholds are 12 g/dL for non-pregnant women and 13 for men. The first version used 12 for everyone and wrongly called three men "normal". The audit caught it.

**Q: Why is peak flow not assessed?**
Predicted peak flow depends on sex, age and height, and asthma plans use the patient's personal best. Neither predicted value nor personal best is in the data, so any fixed range would be invented.

**Q: Why an SpO2 lower bound of 94 when COPD patients target 88-92?**
94-98% is the BTS target for most adults. The COPD exception is passed to the model as context, so it can judge a COPD patient at 91% differently.

### Data and statistics
**Q: What did you find in the EDA that affected the design?**
- 97% of patients are overdue, so overdue status doesn't separate risk. That points to multi-signal reasoning.
- One lab test per patient leaves second conditions unmonitored.
- BP inconsistencies led to the data-quality flags.
- Nearly everyone is out of range, which is why the tools report magnitude.
- The data looks synthetic.

**Q: Is the missed-appointment rate different between conditions?**
The observed rates range from 0% (COPD) to 24% (diabetes), but there are only 15 events. A Fisher's exact test would be underpowered, so I wouldn't claim a difference.

**Q: Could you build an ML model for no-show prediction?**
In principle, logistic regression or gradient boosting on missed appointments, with features like age, conditions, days since visit and notes. With 15 positives in 100 rows it would overfit and can't be validated meaningfully. On the clinic's full history (1,000+ patients, many visits), a no-show model would be a valuable extra tool for the agent, for example `predict_no_show_risk(patient_id)`, evaluated with AUC and calibration.

**Q: How would you cluster or segment these patients?**
Patients could be clustered on standardised vitals and lab-deviation features (k-means or hierarchical, with silhouette scores to choose k) to find care segments. On this data, the random-looking vitals would make clusters weak, which is itself a finding.

### Safety and production
**Q: Is it safe to send patient data to an LLM API?**
Names are already withheld, and that is tested. Clinical fields are still sent, so for real data I'd add a provider agreement for health data, zero retention, in-region processing or a self-hosted model, and access logging.

**Q: What about prompt injection through clinical notes?**
- Treat tool output as data.
- Give the agent no destructive tools.
- Validate every tool argument.
- Restrict tool permissions.
- Test with adversarial notes.

**Q: How would you stop the agent giving harmful medical advice?**
- The prompt limits actions to care-coordination tasks and escalations, never prescriptions.
- Actions go through a validated tool.
- A clinician approves before patient contact.
- Safety cases are part of the evaluation suite.

**Q: How would you evaluate it?**
See section 12: clinician-labelled sample, kappa, High-risk recall, ranking correlation, consistency across runs, groundedness checks, safety tests and a regression suite.

**Q: How would you deploy and scale it?**
See section 13: scheduled job, per-patient parallel runs, EHR integration, structured outputs, tracing, approval UI.

**Q: What would you do with more time?**
1. Structured outputs with Pydantic validation.
2. Per-patient runs plus a ranking pass.
3. An evaluation set with clinician labels.
4. Cost and latency logging per run.
5. Reference values from a lab system instead of code.
6. A no-show prediction tool trained on real history.

**Q: What are the weaknesses of your solution?**
See section 11. Mention them before the interviewer does.

### Code-level questions
**Q: Why `json.loads(row.to_json(...))` instead of `row.to_dict()`?**
`to_dict()` can keep numpy and Timestamp types that `json.dumps` can't serialise. A pandas `to_json` round trip produces plain Python types and ISO dates.

**Q: Why `str(patient_id).strip().upper()`?**
LLMs sometimes pass "p0008" or add whitespace. Normalising avoids pointless "not found" errors.

**Q: Why build schemas with a `tool_spec` helper?**
Four schemas written out by hand would be about 60 lines of repeated JSON. The helper keeps them consistent and within the line limit, and marks all parameters required.

**Q: Why is `TOOLS` built from `TOOL_SPECS`?**
So the schema list and the function registry can't drift apart: every advertised tool is guaranteed to have a function. The audit also checked that each schema's parameters match its function's signature.

**Q: Why `None` for some reference bounds?**
Many measures have only one meaningful side. HbA1c, BNP and PHQ-9 have no clinically useful lower limit here, and eGFR and FEV1% have no useful upper limit. `None` avoids inventing one.

---

## 16. How this maps to the job description (Publicis Sapient, Senior Associate L1 Data Science)

| JD expectation | Where it shows in this work |
|---|---|
| Python, reusable and configurable code | Provider-agnostic config via `.env`; reusable `run_agent(task)`; tool registry built from schemas |
| Applied statistics | Snapshot derivation, distributions, honest note on the small-sample missed-rate comparison (Fisher's exact) |
| Data visualisation | Four EDA charts with clear titles |
| Turning data into actionable insight | Ranked, exportable follow-up plan with due dates for the care team |
| Solution and code quality, design reviews | Clear layering, error handling, coverage check, audited reference values, documented trade-offs and limitations |
| NLP / ML / AI | LLM agent with tool calling and prompt design; ML extensions discussed (no-show model, clustering) |
| Cloud deployment | Production path in section 13 |
| Client communication and storytelling | Markdown narrative in the notebook and this document |
