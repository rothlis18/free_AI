To test whether open-weight local models reduce institutional risk or just move the failure point, consider a mid-sized organization running a single strong cloud model versus one running two smaller local models that cross-check each other. 

**Failure Modes and Their Interactions:**

1. **Wrong Facts**: A single cloud model might miss or misinterpret data due to biases or errors. Local models, if not properly cross-checked, could also propagate these errors. Cross-checking helps catch framing bias and ensures that the final model is more robust.

2. **Framing Bias**: A single model might be influenced by the framing of the data, leading to biased predictions. Local models, when cross-checked, can help mitigate this by providing a different perspective. However, cross-checking itself can introduce new biases if the cross-checking mechanism is flawed.

3. **Broken Workflow Plumbing**: A single model might have a fragile workflow that fails under stress. Local models, when cross-checked, can help ensure that the workflow is more resilient. However, cross-checking can also introduce new bottlenecks if the cross-checking process is not optimized.

**Quantifiable Indicators Over 90 Days:**

1. **Accuracy Improvement**: Measure the accuracy of predictions from the single cloud model versus the cross-checked local models. If the cross-checked local models consistently outperform the single cloud model by more than 5% over 90 days, this would falsify the claim that local cross-checking just moves the failure point.

2. **Latency Reduction**: Measure the latency of predictions from the single cloud model versus the cross-checked local models. If the cross-checked local models consistently reduce latency by more than 10% over 90 days, this would falsify the claim that local cross-checking just moves the failure point.

These indicators provide concrete, measurable evidence to evaluate the effectiveness of local cross-checking.