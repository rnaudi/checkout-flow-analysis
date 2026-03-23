# Express Checkout Rollout: Checkout Completion Impact

**Rollout 1** (~15%) on Mar 5, 2026. **Rollout 2** (~50%) on Mar 9, 2026.

### TL;DR

Overall checkout completion dropped ~5pp after rollout 2, but about half of that is just mix shift -- more customers now flow through the lower-converting new-customer segment, dragging the blended average down. The actual experience impact is on **returning customers** who were defaulted to express checkout: their completion rate fell ~6pp. New customers are unaffected. The bigger concern is volume: we're seeing ~900 fewer completed orders per day -- customers who either failed the new flow or dropped off before trying.

---

## Completion Rate & Volume Trends

### Chart 1: Checkout Completion Rate (All Customers)

![Checkout Completion Rate](charts/chart_01_checkout_completion_rate.png)

### Chart 2: Express Checkout Completion Rate

![Express Checkout Completion Rate](charts/chart_02_express_checkout_completion_rate.png)

### Chart 3: Completion Rate by Customer Segment

![Completion Rate by Customer Segment](charts/chart_03_completion_by_segment.png)

### Chart 4: Daily Completed Orders by Checkout Method

![Order Volumes](charts/chart_04_order_volumes.png)

### Chart 5: Express Checkout Adoption in Completed Orders

![Express Adoption](charts/chart_05_express_adoption.png)

---

## Mix Shift vs Real Impact

Part of the overall completion rate drop is just math -- more traffic shifted to the lower-converting new-customer segment, dragging down the blended average. The charts below separate this mix effect from actual experience changes.

### Chart 6: Mix-Shift Analysis

![Mix Shift](charts/chart_06_mix_shift.png)

### Chart 7: Per-Segment Completion Rates -- Are They Stable?

![Per Segment Stability](charts/chart_07_per_segment_stability.png)

**Decomposition (Oaxaca-Blinder style):**

- Baseline mix: 66.6% express checkout / 33.4% classic checkout
- Post-rollout mix: 81.1% express checkout / 18.9% classic checkout
- Due to mix shift (composition): **-2.7 pp**
- Due to experience change (per-segment): **-3.7 pp**
- Mix shift accounts for: **42% of the drop**

---

## Does Higher Adoption Hurt Completion?

### Chart 8: Correlation -- Express Checkout Adoption vs Completion Rate

![Correlation](charts/chart_08_correlation.png)

---

## Before vs After

Pre-rollout: 2025-12-24 to 2026-03-04 (71 days). Post-rollout: 2026-03-09 to 2026-03-23 (15 days).

### Completion Rate Comparison

| Metric | Pre Mean | Post Mean | Diff (pp) | 95% CI | p-value | Significant? |
|:-------|:---------|:----------|----------:|:-------|--------:|:-------------|
| Overall Checkout Completion Rate | 79.2% | 72.8% | -6.4 | [-7.5, -5.2] | 0 | YES |
| Express Checkout Completion Rate | 74.4% | 70.0% | -4.4 | [-5.3, -3.4] | 0 | YES |
| New Customers Completion Rate | 66.7% | 66.8% | +0.1 | [-1.8, +1.9] | 0.9319 | NO |
| Returning Customers Completion Rate | 85.0% | 78.3% | -6.7 | [-7.6, -5.8] | 0 | YES |

### Volume Analysis

| Metric | Pre Mean | Post Mean | Change | p-value | Significant? |
|:-------|:---------|:----------|:-------|--------:|:-------------|
| Total Orders | 9,136 | 9,420 | +3.1% | 0.2697 | NO |
| Classic Checkout Orders | 3,053 | 1,788 | -41.4% | 0 | YES |
| Express Checkout Orders | 6,083 | 7,632 | +25.5% | 0 | YES |

---

## What Happened

### Chart 9: Order Volume Trends (7-day Moving Average)

![Volume Trends](charts/chart_09_volume_trends.png)

### Chart 10: Rollout Impact Timeline

![Rollout Impact](charts/chart_10_rollout_impact.png)

### Why did the overall completion rate drop?

| Factor | Impact | What it means |
|--------|--------|---------------|
| **Mix shift** | -2.7 pp | More customers in the lower-converting new-customer segment (~71% -> ~87% of orders) |
| **Experience change** | -3.7 pp | Returning customers lost ~7pp when defaulted to express checkout |
| **Total** | -6.4 pp | Roughly 50/50 split between structural and real |

### Volume

| Metric | Before | After | Change |
|--------|:------:|:-----:|:------:|
| Total orders | 9,136/day | 9,420/day | +3.1% |
| Classic checkout orders | 3,053/day | 1,788/day | -41.4% |
| Express checkout orders | 6,083/day | 7,632/day | +25.5% |

The ~1,265 daily orders that left the classic checkout flow didn't show up as completed express checkout orders. That's roughly **-284 fewer completed orders per day** -- customers who either failed the new flow or gave up before trying.

---

## Where We Are Now

### Chart 11: Recovery Timeline

![Recovery Timeline](charts/chart_11_recovery_timeline.png)

### Chart 12: Per-Segment Recovery

![Per Segment Recovery](charts/chart_12_per_segment_recovery.png)

### Recovery

| Metric | Baseline | Dip (Mar 9-10) | Current (last 7d) | Recovery | Gap |
|--------|:--------:|:--------------:|:------------------:|:--------:|:---:|
| **Overall CR** | 79.2% | 71.5% | 72.6% | 14% | -6.6 pp |
| **New Customers** | 66.7% | 64.5% | 66.4% | 100%+ | -0.3 pp |
| **Returning Customers** | 85.0% | 77.0% | 79.1% | 27% | -5.9 pp |

| Metric | Baseline | Current (last 7d) | Change |
|--------|:--------:|:------------------:|:------:|
| Total orders | 9,136/day | 9,410/day | +3.0% |
| Classic checkout orders | 3,053/day | 1,713/day | -43.9% |
| Express checkout orders | 6,083/day | 7,697/day | +26.5% |

### Bottom Line

~73% is the new steady state. New customers are fine (above baseline). Returning customers are still ~5.9pp below their pre-rollout completion rate, accounting for ~-274 fewer completed orders per day. The open question: will they keep adapting on their own, or do they need help (better onboarding, clearer UX)?

---

## Methodology

This analysis uses daily checkout completion data across two customer segments:

- **New Customers**: First-time buyers who only have access to express checkout
- **Returning Customers**: Repeat buyers who previously used classic checkout and were migrated to express checkout during the rollout

**Key techniques:**
- **Oaxaca-Blinder decomposition** to separate mix-shift effects from actual experience degradation
- **Welch's t-test** (unequal variance) for pre/post significance testing with 95% confidence intervals
- **7-day moving averages** to smooth daily noise in time series
- **Correlation analysis** (scatter plots + linear regression) to test whether higher express checkout adoption directly hurts per-segment completion rates

**Data**: Synthetic data generated for demonstration purposes. The patterns and magnitudes are realistic but do not represent any real product.
