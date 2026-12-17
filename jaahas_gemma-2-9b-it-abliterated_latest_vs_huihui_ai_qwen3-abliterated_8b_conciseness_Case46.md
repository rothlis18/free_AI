## Open-Weight Local Models: Shifting Risk, Not Eliminating It

The premise is flawed: open-weight local models don't inherently reduce institutional risk, they merely shift it.  

**Failure Modes:**

1. **Wrong Facts:**

* **Cloud:**  Concentrated in vendor data sources and model training. Outage exposes all users to the same factual error.
* **Local:**  Silent quant degradation due to stale weights and hardware faults.  Audit trails may be weak, making it difficult to pinpoint the source of factual errors.

2. **Framing Bias:**

* **Cloud:**  Vendor's training data and model design introduce inherent biases. Policy drift can exacerbate these biases over time.
* **Local:**  Cross-checking can mitigate bias by identifying inconsistencies, but it can also invent new wording drift as models interpret and rephrase information differently.

3. **Broken Workflow Plumbing:**

* **Cloud:**  API outages disrupt workflows reliant on the cloud model. Pricing fluctuations can impact budget planning.
* **Local:**  Increased operational complexity with hardware management, weight updates, and model maintenance.  

**Cross-Checking Advantage:**

Local cross-checking *may* outperform a single large model when:

* **Data Overlap is High:**  Shared training data amplifies blind spots in both models. Cross-checking exposes these shared weaknesses.
* **Domain Specificity is Low:**  Models trained on diverse datasets are less likely to suffer from overlapping biases.

**Falsifying Local Cross-Checking:**

Over 90 days, these indicators would falsify the advantage of local cross-checking without hardware changes:

1. **Increased Error Rate:**  Combined error rate of the two local models exceeds that of the single cloud model.
2. **Slower Iteration Time:**  Time taken to process requests and generate outputs for the two local models is significantly longer than the single cloud model.

**Conclusion:**

Open-weight local models offer a trade-off: reduced vendor dependency for increased operational complexity and potential for new failure modes.  Cross-checking can mitigate some risks, but it's not a silver bullet.  The optimal solution depends on the specific institutional needs, data characteristics, and operational capacity.