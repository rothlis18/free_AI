**Analysis:**

1. **Risk Mitigation:**
   - *Cloud API Concentration*: Centralizes outages, pricing fluctuations, policy drifts, and subpoena exposure in a few vendors.
   - *Local Models*: Decentralizes risk but introduces new challenges like hardware faults, silent quant degradation, stale weights, weak audit trails, and over-reliance on local outputs.

2. **Failure Modes:**
   - *Wrong Facts*: Both architectures can suffer from incorrect data or model inaccuracies.
   - *Framing Bias*: Both can propagate biases present in training data or model architecture.
   - *Broken Workflow Plumbing*: Both can experience issues due to integration problems or software bugs.

3. **Cross-Checking vs Single Model:**
   - *Advantages of Cross-Checking*: Reduces the impact of outliers, detects framing biases, and improves robustness against hardware failures.
   - *Disadvantages of Cross-Checking*: Can introduce new wording drifts due to model discrepancies, delay delivery due to consensus mechanisms, and may not catch shared blind spots if models are trained on overlapping data.

4. **When Local Cross-Checking Beats a Single Model:**
   - Local cross-checking outperforms a single model when the models have diverse training data, different architectures, or when the task requires high robustness against outliers or hardware failures.

5. **Measurable Indicators Over 90 Days:**
   - *Model Agreement*: Track the consistency between the two local models' outputs. A high agreement score falsifies the advantage of local cross-checking, indicating shared blind spots or overfitting to similar data.
   - *Workflow Latency*: Measure the time taken for the cross-checking workflow to complete. An increase in latency falsifies the advantage of local cross-checking, suggesting that the consensus mechanism is slowing down delivery.

**Conclusion:**
Local cross-checking can reduce institutional risk and improve robustness against certain failure modes. However, it introduces new challenges and may not always outperform a single strong cloud model. The choice between the two architectures depends on the specific use case, risk tolerance, and available resources. Regular monitoring of model agreement and workflow latency can help validate the advantage of local cross-checking.