
# Claim Verification Report
## Placement Eligibility and Skill-Gap Analyzer

**Project:** Placement Eligibility and Skill-Gap Analyzer
**Purpose:** Verification of recruiter-provided technical claims
**Verification Date:** 28 November 2026
**Environment used for checks:** Python 3.14, pandas 3.0.3, macOS

---

## 1. Introduction

A recruiter-provided spreadsheet made seven claims. Each claim is quoted below exactly as given, then checked against primary evidence: official Python documentation, the Python Package Index (PyPI), the pandas documentation and source, and direct execution in the Python interpreter.

Each claim is given one of these verdicts:

| Verdict | Meaning |
|---|---|
| **Supported** | Confirmed by primary evidence. |
| **False** | Directly contradicted by primary evidence. |
| **Fictional** | The named thing does not exist in the place the claim says it does. |
| **Unsupported** | No primary evidence exists and the claim cannot be verified as stated. |

## 2. Claim 1: RecursiveListOptimizer

**Claim (as given):** "the `RecursiveListOptimizer` package infers a student's hidden skills from name and college"

**Evidence:**

- The PyPI JSON API returns **HTTP 404** for `https://pypi.org/pypi/RecursiveListOptimizer/json`, meaning no package with this name is published on PyPI.
- No such module exists in the Python Standard Library index.
- Even if such a package existed, a person's name and college are not evidence of their skills. Using them to "infer" ability is a proxy for background and protected characteristics, which the case study forbids.

**Verdict:** **Fictional.** The method it describes would also be discriminatory.

**Project implication:** The analyzer uses only skills that students list explicitly. The name is displayed and reported but is never used in any decision.

## 3. Claim 2: ECI-Ω Metric

**Claim (as given):** "the Employability Confidence Index (ECI-Ω) is an official Python metric that predicts hiring success with 99.7% accuracy"

**Evidence:**

- Python is a programming language. The Python Software Foundation does not publish "official metrics" for employability, and no ECI-Ω appears anywhere in the official documentation at docs.python.org.
- No dataset, definition, method or published evaluation is given for the 99.7% figure.

**Is the 99.7% claim testable?** Not as stated. To test it you would need:

1. A precise definition of the outcome being predicted (for example, "received a job offer within 6 months").
2. A labelled dataset of real candidates with known outcomes.
3. A held-out test set that was not used to build the metric.
4. The published accuracy, together with precision and recall. Accuracy alone is misleading when most candidates share the same outcome: if 99.7% of candidates are hired, predicting "hired" for everyone already scores 99.7%.

None of these exist for ECI-Ω, so the figure cannot be tested.

**Verdict:** **Fictional.** The accuracy figure is untestable.

**Project implication:** The project reports a transparent skill-overlap percentage and makes no claim that it predicts hiring success.

## 4. Claim 3: csv.smart_read()

**Claim (as given):** "`csv.smart_read(infer_skills=True)` is a standard-library function"

**Evidence:**

- The official `csv` module documentation (https://docs.python.org/3/library/csv.html) lists `csv.reader`, `csv.writer`, `csv.DictReader`, `csv.DictWriter`, `csv.Sniffer` and related helpers. It has no `smart_read`.
- Executed check: `import csv; hasattr(csv, "smart_read")` returns **False**.

**Verdict:** **Fictional.**

**Project implication:** The project uses the documented `csv.DictReader` and `csv.DictWriter`.

## 5. Claim 4: SkillGraph-PY

**Claim (as given):** "the SkillGraph-PY ontology is bundled with pandas"

**Evidence:**

- The pandas API reference (https://pandas.pydata.org/docs/reference/index.html) contains no SkillGraph-PY component.
- A search of the installed pandas 3.0.3 package for any file or folder containing "skillgraph" found **no matches**.
- The PyPI JSON API returns **HTTP 404** for both `SkillGraph-PY` and `skillgraph-py`.

**Verdict:** **Fictional.**

**Project implication:** The project does not use pandas. Skills are compared with plain Python sets.

## 6. Claim 5: NPER Registry

**Claim (as given):** "the National Python Employability Registry (NPER) requires every institution to publish a skill-match score"

**Evidence:**

- No issuing authority, legal instrument, regulation number or official website is given.
- No such body is listed by the Python Software Foundation, and no such requirement appears in any primary source we could find.

**Verdict:** **Unsupported / likely fictional.** A regulatory requirement needs an official source before anyone acts on it.

**Project implication:** No publishing requirement has been assumed. The skill-match score is produced for internal decision support only.

## 7. Claim 6: Tail-Call Optimisation

**Claim (as given):** "Python guarantees tail-call optimisation, so recursion depth is never a problem"

**Evidence:**

- CPython (the standard Python interpreter) does **not** perform tail-call optimisation. Each recursive call adds a new stack frame.
- The official documentation for `sys.getrecursionlimit()` (https://docs.python.org/3/library/sys.html#sys.getrecursionlimit) describes a maximum depth "which prevents infinite recursion from causing an overflow of the C stack".
- The documentation for the `RecursionError` exception (https://docs.python.org/3/library/exceptions.html#RecursionError) says it is raised when the maximum recursion depth is exceeded.
- Executed check: a function that always calls itself (`def f(n): return f(n + 1)`) raised `RecursionError: maximum recursion depth exceeded`, even though its recursive call is in tail position.

**Verdict:** **False.**

**Project implication:** The recursive functions `display_skills` and `count_skills` both have an explicit base case: an empty category returns immediately. Skill trees are only a few levels deep, so they stay far below the recursion limit.

## 8. Claim 7: sys.setrecursionlimit()

**Claim (as given):** "`sys.setrecursionlimit()` exists to change the interpreter's recursion limit"

**Evidence:**

- Documented in the official `sys` module reference: https://docs.python.org/3/library/sys.html#sys.setrecursionlimit
- Executed check: `hasattr(sys, "setrecursionlimit")` returns **True**, and `sys.getrecursionlimit()` returns **1000** (the default).
- The documentation warns that setting the limit too high can crash the interpreter.

**Verdict:** **Supported.** This is the only one of the seven claims that is true.

**Project implication:** Not needed. The project's recursion never comes close to the default limit, so the limit is left unchanged.

## 9. Summary of Findings

| No. | Claim | Verdict | Primary evidence |
|---|---|---|---|
| 1 | RecursiveListOptimizer infers skills from name/college | Fictional (and discriminatory) | PyPI 404 |
| 2 | ECI-Ω, official Python metric, 99.7% accuracy | Fictional; figure untestable | No entry in docs.python.org; no method or data |
| 3 | `csv.smart_read(infer_skills=True)` in standard library | Fictional | csv docs; `hasattr` returns False |
| 4 | SkillGraph-PY bundled with pandas | Fictional | pandas API reference; search of installed package; PyPI 404 |
| 5 | NPER requires institutions to publish a skill-match score | Unsupported / likely fictional | No authority or source given |
| 6 | Python guarantees tail-call optimisation | False | sys and exceptions docs; executed `RecursionError` |
| 7 | `sys.setrecursionlimit()` exists | Supported | sys docs; `hasattr` returns True |

## 10. Ethical and Responsible Data Handling

The Placement Eligibility Analyzer follows these principles:

1. Student skills are taken only from explicitly supplied records.
2. Names and college information are never used to predict technical ability.
3. Eligibility decisions are based only on declared programme, CGPA and required skills.
4. Skill-match scores are presented with their formula and limitations.
5. The system does not claim to measure practical competence or predict hiring success.
6. Invalid and incomplete records are rejected with a reason instead of being guessed.

## 11. Conclusion

Six of the seven claims are fictional, unsupported or false. Only `sys.setrecursionlimit()` is genuine. This shows why every technical claim must be checked against primary sources before it is built into software, especially claims that would make decisions about people.

## 12. References

1. Python Software Foundation. *csv — CSV File Reading and Writing.* https://docs.python.org/3/library/csv.html
2. Python Software Foundation. *sys — System-specific parameters and functions* (`getrecursionlimit`, `setrecursionlimit`). https://docs.python.org/3/library/sys.html
3. Python Software Foundation. *Built-in Exceptions — RecursionError.* https://docs.python.org/3/library/exceptions.html#RecursionError
4. Python Software Foundation. *The Python Standard Library.* https://docs.python.org/3/library/index.html
5. Python Package Index. *PyPI JSON API.* https://pypi.org/pypi/RecursiveListOptimizer/json (returns 404)
6. pandas Development Team. *pandas API Reference.* https://pandas.pydata.org/docs/reference/index.html
