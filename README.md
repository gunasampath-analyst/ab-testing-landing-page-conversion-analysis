# A/B Test: Redesigned Landing Page Shows No Reliable Conversion Lift

> The redesigned landing page had a slightly lower observed conversion rate than the existing page. The experiment did not provide sufficient evidence to justify launching the redesign.

## Business Background

An e-commerce team is considering a redesigned landing page intended to increase purchase conversions. Before replacing the existing page, the team needs to determine whether the new experience performs better. A controlled A/B test compares visitors assigned to the existing page (Control) with visitors assigned to the redesigned page (Treatment), using completed conversions as the primary success metric.

## Objective

Determine whether the redesigned landing page produces a reliable and practically meaningful improvement in conversion rate—and whether the evidence supports launching it, rejecting it, or running another experiment.

## Data Preparation

The dataset contains visitor-level experiment records with user ID, timestamp, assigned group, landing page, and conversion outcome.

- Checked the dataset for missing values; none were found in the five columns.
- Removed **3,893 records** where the assigned group did not match the landing page shown.
- Checked for repeated users and removed **1 duplicate user record** from the remaining data.
- Retained **290,584 records** for analysis.
- Confirmed that the cleaned Control and Treatment records corresponded to the old and new landing pages, respectively.

## Key Insights

### 1. The redesigned page had a lower observed conversion rate

- **Control:** 12.04% conversion rate
- **Treatment:** 11.88% conversion rate
- **Observed difference:** Treatment was lower by **0.158 percentage points**

The redesign did not improve conversion in the observed sample. This is a directional result, not proof that the new page causes lower conversion.

### 2. The experiment did not establish a statistically significant difference

The two-proportion z-test returned a **p-value of 0.190**, above the 0.05 significance threshold. The observed difference could plausibly reflect sampling variation, so the results do not establish that either page performs better.

### 3. The confidence interval does not support the target improvement

The 95% confidence interval for the Treatment-minus-Control difference was **−0.394 to +0.078 percentage points**.

The interval includes no difference and does not reach the project's **+0.5 percentage-point practical improvement threshold**. The experiment therefore does not provide evidence that the redesign achieves the desired lift.

### 4. The cleaned experiment split was balanced

The cleaned dataset contained **145,274 Control** records and **145,310 Treatment** records. The sample-ratio check did not indicate a meaningful 50/50 allocation problem (**p = 0.947**).

This supports the balance of the observed sample, though it does not rule out every possible experiment-quality issue.

## Actionable Recommendations

| Priority | Recommendation | Expected Impact | Caveat |
|---|---|---|---|
| 1 | **Do not launch the redesign based on this test.** Keep the current page while the team reviews the result. | Avoids making a rollout decision from an unproven conversion improvement. | The test does not prove the redesign is harmful; it is inconclusive. |
| 2 | Review the redesigned page and experiment setup for potential friction, tracking issues, or differences in visitor experience. | May identify why the Treatment conversion rate was directionally lower. | The current dataset cannot identify the cause of the difference. |
| 3 | If the redesign remains strategically important, run a new, properly powered experiment with a predefined minimum detectable effect and success criteria. | Could provide clearer evidence for a launch decision. | A larger or repeated test may still find no meaningful improvement. |
| 4 | Evaluate the result against business outcomes beyond conversion rate, such as order value or downstream purchase quality, if those data become available. | Helps determine whether a conversion change translates into business value. | Those outcomes are not included in the supplied dataset. |

### Illustrative Revenue Scenario

The notebook includes assumptions of **1,000,000 monthly visitors** and **$50 per conversion**. Applying those assumptions to the observed conversion difference gives an illustrative point estimate of approximately **−$78,912 per month**, with a confidence-interval range of roughly **−$196,895 to +$39,071**.

These are **scenario calculations, not measured revenue impacts**. They assume the experiment’s conversion difference carries over to a full month and that each conversion is worth $50. Because the result is statistically inconclusive, this estimate should not be used as a forecast.

## Limitations

- **No causal explanation:** The dataset records group assignment and conversion outcome, but does not explain why visitors converted or did not convert.
- **Limited business context:** Revenue, order value, profit, acquisition cost, and customer lifetime value are not included in the supplied data.
- **Experiment duration and external factors:** The analysis does not establish whether the test covered relevant weekly or seasonal patterns, or whether other changes affected visitors during the experiment.
- **Practical impact depends on assumptions:** The revenue scenario uses assumed visitor volume and value per conversion; it is not a measured financial result.
- **Visualization scale:** The supplied bar chart starts its y-axis at 11%, which visually exaggerates the small difference between the rates. A zero-based axis or a clearly labeled difference plot would communicate the comparison more fairly.

## Management Takeaway

**The redesign has not demonstrated a reliable conversion improvement; retain the current page and investigate or retest before making a rollout decision.**
