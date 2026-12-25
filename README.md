# PulmoLens

**Radiology review and clinical AI evaluation research prototype**

[Open the interactive workspace](https://pulmolens-ai.streamlit.app/)

PulmoLens explores a two-stage approach to chest radiograph review and report concordance. Rather than generating a diagnosis or simply rewriting a report, it first produces independent, structured image observations, then compares those observations with a submitted report to surface potential differences for human review.

## Explore the prototype

- **Live radiograph review:** upload an authorized, non-sensitive JPG or PNG (up to 10 MB). Select image assessment or report concordance, then run the structured review.
- **Demo & evaluation:** no upload required. Select one of four authored text-only fixtures and run a live Gemini comparison. View the result, expected category, latency and session evaluation dashboard.
- **Export:** download structured review or evaluation results as JSON for further inspection.

## Architecture

1. **Input validation:** verify supported image format and dimensions, normalize orientation, remove image metadata and resize for model input. This does not remove identifiers burned into pixels; these must not be uploaded.
2. **Independent observation:** Gemini reviews the image without the report, producing structured image quality, region-wise observations, uncertainty and limitations.
3. **Concordance:** a separate text-only request compares the generated observations with report text. It does not re-read the image or establish ground truth.
4. **Structured review:** Pydantic schemas validate the model response; Streamlit presents a discrepancy matrix, specific areas of potential agreement and limitations. Completed observations are retained in session if comparison fails.

Python · Streamlit · Google Gemini Interactions API · Pydantic · Pillow

## Evaluation methodology

| Scenario | Expected classification |
| --- | --- |
| Explicit contradiction | Possible inconsistency |
| Unmentioned finding | Possible omission |
| Matching statement | No discrepancy |
| Limited evidence | Insufficient evidence |

The demo records the latest attempt for each scenario in the current session. Exact-category matching compares the predicted list of discrepancy categories (including count) against the authored expected list. Incomplete requests are reported separately and excluded from the completed-case match denominator. The actual model response and latency are exportable.

These are controlled text-concordance smoke tests, **not** radiologist-adjudicated clinical cases. They do not assess diagnostic sensitivity, specificity, causal correctness, or clinical safety. A category match does not necessarily mean that the model's rationale or observation is correct.

Further evaluation should use appropriately authorized de-identified studies, independently adjudicated reference findings, paired report variants, case-level error analysis, model versioning, repeatability tests, and careful measurement of false positives, omissions, incorrect laterality, and unsupported assertions.

## Research safeguards

- Research and educational exploration only; not validated for diagnosis, triage, or patient management.
- Model observations and submitted reports are not treated as ground truth. Human review is required.
- Unsupported or uncertain comparisons must be distinguished from explicit contradictions.
- Do not upload private health records or identifiable patient information. Live inputs are sent to Google Gemini; demo inputs are synthetic.
- A missing discrepancy is not proof of report accuracy. Timeout or invalid responses are not classified as negative findings.

## Run locally

Install Python dependencies with `pip install -r requirements.txt` and run `streamlit run app.py`.

Configure `GEMINI_API_KEY` and optionally `GEMINI_MODEL` as environment variables or Streamlit secrets. Use an available Gemini model; do not commit credentials. The hosted deployment's configured model is displayed in the sidebar.

## Status

Working exploratory portfolio prototype. Clinical performance, calibration, privacy compliance for clinical deployment, and regulatory readiness have not been established.
