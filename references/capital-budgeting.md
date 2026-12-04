# Capital budgeting and risk

## What enters the calculation

**Deck 4, pp. 4–14 and 21–24. Deck 5, pp. 9–13.** Capital budgeting compares a large initial commitment with benefits spread over future periods. Start a timeline with **year 0**. Record buying, installation and disposal costs as outflows. Treat cash from selling old equipment at installation or selling the new asset at the end of its life as an inflow at the date of sale.

Use the difference between switching and continuing. If next year’s cash inflow would be $12,000 with automation and $8,000 without it, the incremental benefit of switching is **$4,000**. This compares two future alternatives. Today’s $10,000 is historical context. An initial $50,000 purchase offset by a $20,000 sale requires $30,000 initially. If removal costs $5,000 instead, the initial outflow is $55,000.

| Question | Measure and calculation | Business interpretation |
|---|---|---|
| When is the outlay recovered? | Payback uses cumulative net **cash flow**. With equal inflows throughout each year, divide initial outlay by annual inflow. With unequal inflows, accumulate them in order. | Tests liquidity and speed of recovery. It ignores cash flows after payback and the time value of money. |
| What is the average accounting profit per year? | For the lecture’s ARR, divide average annual **accounting profit** by the **initial investment**, then multiply by 100. Where operating cash benefits are given, subtract depreciation to obtain profit. | Compare the annual percentage with an accounting return target. |
| What total net return does the investment produce? | Deck 4 ROI is total net return over the project divided by initial investment. Count salvage once. The ProLink sample explicitly uses annual net income divided by cost. | Label the time basis. A whole-project percentage and an annual percentage answer different questions. |
| How much value does the project add today? | NPV is the discounted value of future net cash flows and any final salvage, less the initial net outlay. | A positive NPV exceeds the required return. Zero is the financial break-even point. The lecture also considers non-financial benefits at that boundary. |

## Machinery and ProLink

**Deck 4 solutions, pp. 9–23. Sample problems, p. 3.** Compare the numerators side by side before choosing a formula.

| Question | Given figures and working | Answer |
|---|---|---|
| HKBU machine, ARR | Cost $100,000. Operating inflows of $20,000, $20,000, $10,000, $10,000 and $30,000. Salvage $25,000. Lifetime depreciation = $75,000. Total accounting profit = $90,000 − $75,000 = $15,000. Annual average = $3,000. | **3% per year** on initial investment |
| Same machine, deck 4 ROI | Total cash recovered including sale = $90,000 + $25,000. Deduct $100,000 cost to get $15,000. Divide by $100,000. | **15% over five years** |
| ProLink electronic data interchange, sample ROI | Initial cost $500,000, annual net income $100,000, annual net cash flow $90,000, six years, salvage $80,000. The sample defines its return as $100,000 / $500,000. | **20% annually** |
| ProLink, payback | $500,000 / $90,000 using the sample’s fractional-year convention. | **5.56 years** |

For the separate $240,000 machine, annual operating inflows are $80,000, $120,000, $70,000, $40,000 and $20,000. After two years the cumulative balance is −$40,000. With uniform receipts during year 3, payback is **2 + 40,000 / 70,000 = 2.57 years**, below the four-year limit. A later question adds $50,000 salvage. Lifetime profit then becomes $140,000, average annual profit $28,000, ARR **11.67%** and whole-project ROI **58.33%**. Apply salvage only in questions that supply it.

## Discounting, annuities and minimum cash flow

**Deck 4, pp. 28–46. ProLink, sample p. 3.** One dollar today can earn a return before a future payment arrives. If the periodic rate is r and the payment arrives after n periods, its present value is `FV / (1 + r)^n`. The corresponding future value is `PV × (1 + r)^n`. For equal end-of-period payments the ordinary-annuity factor is `[1 − (1 + r)^−n] / r`, or n when r is zero. Match the period of r to the timing of payments.

For inflows of $70,000, $120,000, $140,000, $140,000 and $40,000 at 8%, the lecture’s three-decimal factors are 0.926, 0.857, 0.794, 0.735 and 0.681. The five present values are $64,820, $102,840, $111,160, $102,900 and $27,240. Deduct the $400,000 outlay from $408,960 to obtain **+$8,960**. This is the slide-table result. A full-precision calculator gives a slightly different total. Four equal year-end payments of $10,000 at 5% have a combined present value of about $35,460.

In ProLink, the sample supplies a six-year annuity factor of 4.623 and a year-6 discount factor of 0.630 in its solution. Discount recurring cash and the terminal sale separately. The present value is `90,000 × 4.623 + 80,000 × 0.630 = 466,470`. NPV is **−$33,530**. To find the **minimum annual cash flow**, call it C. Set `4.623 × C + 50,400 − 500,000 = 0`, giving **$97,252.87 per year**. The forecast of $90,000 falls short. Comparing that annual shortfall with the one-time NPV shortfall requires attention to units.

A loan uses the same annuity in reverse. In the course mortgage handout, the amount borrowed is $300,000, the nominal annual rate is 5%, and there are 360 monthly payments. With monthly rate `r = 0.05 / 12`, monthly payment is `300,000 × r / [1 − (1 + r)^−360] = $1,610.46`. Multiplying the rounded monthly figure by 360 gives $579,765.60 paid and $279,765.60 interest. At zero interest the payment is principal divided by the number of payments.

## The three projects in the updated review

**Review and Practices updated 26-end, p. 2.** This is a worked derivation from the supplied question. The three projects are mutually exclusive, with different lives, a 10% discount rate, zero salvage and all receipts at year end. The amounts in the input column are in **thousands of dollars**. Use the deck 4 definitions and straight-line depreciation to zero over each life.

| Project | Initial outlay and successive annual inflows ($000) | Payback at stated year end | ARR per year | Whole-project ROI | NPV in dollars |
|---|---|---:|---:|---:|---:|
| A | 250 out. Then 50, 60, 70, 80, 90, 100 | 4 years | 13.33% | 80.00% | +64,604.75 |
| B | 300 out. Then 40, 50, 60, 70, 80, 90, 100 | 5 years | 9.05% | 63.33% | +22,367.95 |
| C | 200 out. Then 60, 70, 80, 90, 100 | 3 years | 20.00% | 100.00% | +96,065.22 |

For C, lifetime receipts total $400,000. Lifetime profit is $200,000 and average annual profit is $40,000. Discounting the five successive receipts gives a present value of $296,065.22. At the end of year 2, $70,000 is outstanding. If explicitly using the lecture’s **even-within-year** convention instead, the interpolated paybacks are 3.88, 5.00 and 2.88 years for A, B and C. The exercise’s stated year-end receipts give the payment dates in the table. Assuming each is a one-time investment, choose **C**. It adds the most present value. A repeatable replacement decision across unequal lives would need an explicit assumption about reinvestment.

## Sensitivity, scenarios and break-even

**Deck 5, pp. 4–8. Risk analysis supplement, pp. 2–6.** In the lecture’s software case, initial cost is $100,000, annual inflow is $30,000 for five years and the required return is 15%. The slide’s annuity factor is 3.352. NPV is **+$560**. Setting NPV to zero gives annual inflow of **$29,833**, rounded. A drop of about **$167 per year**, or **0.56%** of forecast sales cash flow, would use up the margin.

The supplement uses a **different** base project. It costs $200,000 and returns $70,000 annually for five years at 10%, giving NPV of approximately **+$65,355**. The following results use the handout’s rounded figures.

| Test | What changes | What to tell a manager |
|---|---|---|
| Sensitivity | Hold the other assumptions fixed. Cutting inflow 20% gives NPV $12,284. Raising the discount rate to 14% gives $40,316. Shortening life to four years gives $21,891. | Of these tested changes, the inflow reduction has the biggest impact. Check the sales forecast first. |
| Scenario | Pessimistic uses $50,000, four years, 14%, giving −$54,314. Base gives +$65,355. Optimistic uses $90,000, six years, 8%, giving +$216,059. | With illustrative probabilities 0.25, 0.50 and 0.25, expected NPV is about +$73,114. The pessimistic outcome loses value. |
| Break-even | Solve for the annual receipt that makes NPV zero. With a five-year, 10% factor of roughly 3.7908, the threshold is about $52,759. | The $70,000 forecast can fall about 24.6% before the decision changes. State the threshold in dollars and the margin in percent. |

A final recommendation may consider employee welfare, quality, environmental impact or strategic fit alongside the financial result. Keep the monetary decision and the non-financial reason identifiable.
