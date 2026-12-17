**Analysis of Open-Weight Local Models and Institutional Risk**

**1. Failure Modes and Interdependencies**  
- **Wrong Facts**: Errors in factual accuracy (e.g., incorrect data, hallucinations). Fixing this via cross-checking (e.g., model A confirms model B’s output) may introduce **framing bias** if the cross-checking process relies on shared training data, leading to consistent errors.  
- **Framing Bias**: Systematic skew in problem interpretation (e.g., biased prompts, training data). Mitigating this via extra critique loops (e.g., model B rephrases model A’s output) may create **new wording drift** or stall delivery, as models may conflate semantic similarity with correctness.  
- **Broken Workflow Plumbing**: Integration failures (e.g., API latency, data pipeline errors). Fixing this via local models may mask hardware faults (e.g., silent quant degradation) or weak audit trails, as local models lack centralized monitoring.  

**2. Local Cross-Checking vs. Single Cloud Model**  
- **Advantage**: Local cross-checking reduces **vendor concentration risk** (e.g., cloud API outages, pricing shocks) and enables **parallel error detection** (e.g., model A flags model B’s framing bias). However, this requires **diverse training data** to avoid shared blind spots.  
- **Disadvantage**: Overlapping training data (e.g., both models trained on same corpus) creates **laundry risk**—errors propagate across models, and cross-checking fails to detect them. For example, a cloud model trained on 100TB data may outperform two local models trained on 50TB each, but only if their training data is sufficiently distinct.  

**3. When Local Cross-Checking Beats a Single Model**  
- **Condition**: When models are trained on **complementary datasets** (e.g., one on financial data, one on technical data) and use **different architectures** (e.g., transformer vs. graph neural networks). This diversity enables **cross-modal error detection** (e.g., model A’s factual error is caught by model B’s framing bias check).  
- **When It Fails**: When models share **overlapping training data** (e.g., both trained on same news corpus) and **similar architectures** (e.g., both GPT-3 variants). Shared blind spots (e.g., bias toward 2010s data) persist, and cross-checking merely masks the issue.  

**4. Measurable Indicators to Falsify Local Cross-Checking Advantage**  
- **Indicator 1**: **Factual Error Rate Over 90 Days**  
  - Compare the rate of factual errors (e.g., incorrect dates, statistics) in outputs from the single cloud model vs. the two local models. If the local models’ error rate is **≥ 15% higher** than the cloud model’s, cross-checking fails to reduce risk.  
- **Indicator 2**: **Output Consistency Across Models**  
  - Measure the **Kendall’s Tau correlation** between the two local models’ outputs. If the correlation is **≥ 0.85** (indicating high similarity), it suggests shared blind spots; if **< 0.7**, cross-checking effectively diversifies risk.  

**Conclusion**  
Local cross-checking reduces **vendor-specific risk** but amplifies **shared blind spots** if training data and architectures are not sufficiently diverse. The two indicators above would falsify its advantage without hardware changes: a **15% higher factual error rate** or **output consistency > 0.85**. The optimal strategy depends on **dataset diversity** and **architectural heterogeneity**—not scale or sovereignty.