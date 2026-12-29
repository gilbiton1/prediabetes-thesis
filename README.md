# Early prediction of prediabetes with Bayesian networks

**Gil Biton · M.Sc. in Industrial Engineering and Management (Data Science) · Ben-Gurion University of the Negev**  
Supervisor: Prof. Boaz Lerner

How early do routine health records distinguish people who will receive a prediabetes diagnosis from their peers? And as diagnosis approaches, do the relevant markers change, or do the same markers become more informative?

I studied **27,472 people** in southern Israel using longitudinal electronic health records. The cohort included 13,736 people diagnosed with prediabetes and an equal number of matched controls.

**Main finding.** In the earliest evaluation window, ending 8.9 years before the study endpoint, the model identified **78.4% of future cases** (F1 0.666, ROC AUC 0.654). The network also revealed a pattern that a single performance score would miss. The variables directly connected to prediabetes remained largely stable for years, while the information carried by its parent variables roughly doubled.

## What I contributed

A Bayesian network can describe relationships across an entire dataset while missing patterns that help predict one particular outcome. I investigated how to make prediction of future prediabetes guide the way the network updates itself.

I integrated **Risk Minimization by Cross-Validation** (RMCV, Kelner & Lerner, 2012) into the local structure search of **Concept Drift Detection and Re-Learning** (CDDRL). When CDDRL detected a shift in the data, the search evaluated candidate network changes using three criteria:

- **Predictive performance.** Cross-validated F2 gave more weight to finding future cases than to precision.
- **Recency.** More recent observations carried greater weight.
- **Structural continuity.** A penalty discouraged unnecessary changes to the previous network.

## From health records to predictions

I ranked lab tests, medications and diagnoses using SHAP separately across three periods before diagnosis. I combined the rankings with clinical filtering to select 13 variables.

```mermaid
flowchart TD
    A["Longitudinal health records"] --> B["Select features across time periods"]
    B --> C["Monitor the network for drift"]
    C --> D{"Drift detected?"}
    D -->|Yes| E["Score local changes with adapted RMCV"]
    D -->|No| F["Retain the current structure"]
    E --> G["Fit the decision threshold for this window"]
    F --> G
    G --> H["Evaluate predictions and inspect dependencies"]
```

## How performance changed over time

![At 8.9 years, recall rose from 0.37 to 0.78, F1 from 0.499 to 0.666 and ROC AUC from 0.612 to 0.654.](figures/early-performance.svg)

| Evaluation window | System | Recall | F1 | ROC AUC |
| --- | --- | ---: | ---: | ---: |
| 8.9 years before endpoint | Earlier system (Erez, 2025) | 0.37 | 0.499 | 0.612 |
| 8.9 years before endpoint | Thesis system | 0.784 | 0.666 | 0.654 |
| At endpoint | Earlier system (Erez, 2025) | 0.82 | 0.829 | 0.830 |
| At endpoint | Thesis system | 0.929 | 0.796 | 0.825 |

**The trade-off.** The thesis system detected more future cases but produced more false positives. Precision averaged 0.59 across the pre-endpoint windows, compared with 0.73–0.75 in the earlier study. By the endpoint, the earlier system had a higher F1 score.

The comparison covers two complete systems evaluated on the same time windows. They differed in feature selection, structure scoring and threshold policy, so the results cannot isolate the contribution of RMCV alone.

## Which markers stayed connected to the outcome?

The diagram shows only the direct parents of the prediabetes node in three selected networks. The arrows represent statistical dependencies in the fitted models. They do not establish causality.

```mermaid
flowchart LR
    subgraph early["13–8.9 years before endpoint"]
        A["BMI"] --> P["Prediabetes"]
        B["TG/HDL ratio"] --> P
        C["VLDL"] --> P
    end
    subgraph middle["8.9–6.6 years before endpoint"]
        D["BMI"] --> Q["Prediabetes"]
        E["TG/HDL ratio"] --> Q
        F["Triglycerides"] --> Q
    end
    subgraph late["Final 1.4 years"]
        G["BMI"] --> R["Prediabetes"]
        H["Triglycerides"] --> R
    end
    classDef outcome fill:#04796d,color:#fff,stroke:#075e56
    class P,Q,R outcome
```

Body mass index (BMI) remained a parent in all three snapshots. Triglycerides replaced VLDL in the middle snapshot, and the triglyceride-to-HDL ratio left the parent set in the final window. I also examined how predicted risk varied with individual measurements and combinations of markers.

## Scope and limitations

- The matched cohort contains equal numbers of cases and controls. Precision in a screening population could differ substantially.
- This retrospective analysis used imputed records. An operational screening system would need prospective validation using only information available at prediction time.
- The study evaluated predictive performance and associations. It did not measure whether acting on the predictions improved patient outcomes.

## Research materials

The public repository contains a project presentation and this summary. The diagrams are simplified adaptations of thesis Figures 10 and 12. The chart uses the aggregate results reported in the thesis. Patient records and restricted research code remain on the secure research server.
