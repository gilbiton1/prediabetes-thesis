# Learning and explaining prediabetes risk under concept drift

**Gil Biton · M.Sc. in Industrial Engineering and Management (Data Science) · Ben-Gurion University of the Negev**  
Supervisor: Prof. Boaz Lerner

I studied two questions using longitudinal health records from 13,736 people diagnosed with prediabetes and 13,736 matched controls in southern Israel.

1. **When should a Bayesian network change its structure?** I adapted the objective used to evaluate possible changes when the data distribution shifts.
2. **What drives a prediction for a particular patient?** I measured how the network's estimated probability changes when one piece of evidence changes, then tracked those explanations over time.

## 1. A prediction-driven objective for structure learning

A change in the distribution of a lab measurement can trigger a search for a new network structure. But does a proposed edit actually help identify future cases? And is the improvement large enough to justify changing the graph?

I integrated Risk Minimization by Cross-Validation (RMCV, Kelner & Lerner, 2012) into the local search of Concept Drift Detection and Re-Learning (CDDRL). CDDRL identifies which nodes to revisit. My adaptation changes how the search ranks candidate graphs.

**Objective to minimize**  
`mean across folds (1 − recency-weighted F₂) + γ × normalized SHD(candidate, previous graph)`

| Design choice | Why it matters |
| --- | --- |
| Replace the original RMCV classification error with 1 − F₂ | Give missed future cases more weight during structure selection. |
| Weight observations within each fold by exponential recency | Give greater influence to records closest to the prediction horizon. |
| Penalize normalized structural Hamming distance (SHD) | Require stronger predictive evidence for larger departures from the previous graph. |
| Break predictive ties with the local BDeu score | Distinguish edge orientations that produce the same predicted labels. |

I chose the classification threshold separately for each horizon using validation predictions within the training set. That kept the decision about **which graph to learn** separate from **when to flag a case**.

## 2. Explainable AI through changes in predicted risk

**Which measurement makes the most difference to this patient's prediction, given everything else the network knows?**

I used each patient's observed or imputed values in the outcome's Markov blanket — its parents, children and the other parents of those children. For each eligible measurement, I ran exact inference twice using variable elimination.

```mermaid
flowchart LR
    A["Patient evidence in one time window"] --> B["Original measurement band"]
    A --> C["One band lower, other evidence fixed"]
    B --> D["Original probability"]
    C --> E["Recomputed probability"]
    D --> F["ΔR = original minus recomputed"]
    E --> F
```

A positive ΔR means the predicted probability fell. A negative value means it rose. Repeating the calculation across records and windows let me compare the same measurement across ages, subgroups and stages before diagnosis.

**Worked example · BMI in the final window.** Among women aged 40–49 whose BMI was in the upper band, substituting the middle band while holding the remaining evidence fixed produced a **23% relative reduction in aggregate predicted risk**. I divided the sum of the probability changes by the sum of the original probabilities. Individual responses varied.

This is a sensitivity analysis of the fitted model. Changing the evidence supplied to a Bayesian network does not establish what a treatment would do.

**Why the graph alone is insufficient.** Uric acid entered the outcome's Markov blanket about 6.6 years before the endpoint. Yet changing its band shifted the average predicted probability by at most one percentage point in any window. The graph shows where a dependency is possible. ΔR quantifies how strongly that dependency affects predictions in the observed records.

## 3. Tracking changes in the network over time

The immediate neighborhood of the outcome remained largely stable for years, even as the information carried by its parents roughly doubled. Tracking dependency strength alongside graph structure made that change visible.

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

<details>
<summary><strong>Predictive evaluation and baseline comparison</strong></summary>

![At 8.9 years, recall rose from 0.37 to 0.78, F1 from 0.499 to 0.666 and ROC AUC from 0.612 to 0.654.](figures/early-performance.svg)

| Evaluation window | System | Recall | F1 | ROC AUC |
| --- | --- | ---: | ---: | ---: |
| 8.9 years before endpoint | Earlier system (Erez, 2025) | 0.37 | 0.499 | 0.612 |
| 8.9 years before endpoint | Thesis system | 0.784 | 0.666 | 0.654 |
| At endpoint | Earlier system (Erez, 2025) | 0.82 | 0.829 | 0.830 |
| At endpoint | Thesis system | 0.929 | 0.796 | 0.825 |

**The trade-off.** The thesis system detected more future cases but produced more false positives. Precision averaged 0.59 across the pre-endpoint windows, compared with 0.73–0.75 in the earlier study. By the endpoint, the earlier system had a higher F1 score.

The comparison covers two complete systems evaluated on the same time windows. They differed in feature selection, structure scoring and threshold policy, so the results cannot isolate the contribution of RMCV alone.

</details>

## Scope and limitations

- The matched cohort contains equal numbers of cases and controls. Precision in a screening population could differ substantially.
- This retrospective analysis used imputed records. An operational screening system would need prospective validation using only information available at prediction time.
- The study evaluated predictive performance and associations. It did not measure whether acting on the predictions improved patient outcomes.

## Research materials

The public repository contains a project presentation and this summary. The diagrams summarize the evidence sensitivity analysis and thesis Figures 10 and 12. The chart uses the aggregate results reported in the thesis. Patient records and restricted research code remain on the secure research server.
