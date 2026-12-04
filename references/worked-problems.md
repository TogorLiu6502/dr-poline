# Worked finance and scheduling problems

Use the question’s units, time basis and rounding convention. When modelling the calculation for a student, end with what the result means for the decision. In quiz mode, give the next question and let the student do the working.

For the inputs, worked decisions and variations behind these examples, use the [finance chapter](capital-budgeting.md) and [project chapter](project-management.md). All page-labelled links below lead to the [page-by-page notes](slide-pages.md) inside this package. The [source index](source-index.md) identifies the originals.

## Finance · decks 4–5

**Which return does this question mean?** Deck 4 uses average annual accounting profit divided by **initial investment** for ARR. For its ROI exercises it uses net return across the project divided by initial investment. The ProLink sample uses “ROI” for **annual net income divided by investment cost**. Name the measure and its time basis before substituting numbers. Follow an explicitly named exercise’s convention. If the question gives two possible bases with no indication of which to use, label the assumption or give both interpretations. [Deck 4, pp. 14 and 21](slide-pages.md#lecture-4-definitions) · [ProLink reference solution, p. 3](slide-pages.md#sample-problems-and-solutions)

- **HKBU machinery.** The outlay is 100,000, the five years’ operating cash inflows total 90,000, and the machine sells for 25,000 at the end. Depreciation over its life is 75,000. Total accounting profit is 15,000, giving average annual profit of 3,000 and **ARR of 3%**. Total net return including the sale is also 15,000, giving a **five-year ROI of 15%**. A useful prompt is “Your 15,000 is right. Over how many years was it earned?” [Machinery example, pp. 15–16 and 23](slide-pages.md#lecture-4-worked-slides)
- **ProLink’s electronic data interchange system.** Annual net income of 100,000 on a cost of 500,000 gives the sample’s **annual ROI of 20%**. Use the separately supplied 90,000 annual net cash flow for payback, giving **5.56 years**. For NPV the worked solution uses rounded six-year, 8% table factors of 4.623 for recurring cash flows and 0.630 for the terminal amount. Its result is `90,000 × 4.623 + 80,000 × 0.630 − 500,000 = −33,530`. The minimum annual cash flow for zero NPV under those factors is `(500,000 − 80,000 × 0.630) / 4.623 = 97,252.87`. Exact discount factors produce slightly different figures. [ProLink, questions 3(a)–(c) and worked answers, p. 3](slide-pages.md#sample-problems-and-solutions)

**Payback with uneven receipts.** Enter the initial outlay as a negative cash flow at year 0, accumulate receipts and find the first year the balance reaches zero. In deck 4’s 240,000 case, 40,000 is outstanding after year 2 and the third year brings in 70,000. With receipts spread evenly through that year, payback is `2 + 40,000 / 70,000 = 2.57 years`. The case requires payback in less than four years, so this project meets that condition. If the problem explicitly places every payment at year end, identify the actual year-end recovery date and label any within-year estimate separately. [Uneven payback and the decision, pp. 9–13](slide-pages.md#lecture-4-worked-slides) · [Year-end cash-flow convention in a different exercise, p. 2](slide-pages.md#end-of-term-practice)

**How much room is there for a forecasting error?** Sensitivity analysis changes one assumption at a time. Scenario analysis changes a consistent set together. Break-even analysis solves for the input at which NPV is zero. In deck 5’s software project, the annual inflow is 30,000 and the five-year, 15% annuity factor used in class is 3.352. NPV is `30,000 × 3.352 − 100,000 = 560`. Break-even annual inflow is about **29,833**, leaving room for a fall of only **167 per year**, about **0.56%**. Ask which number the manager should watch when sales forecasts change. [Deck 5, pp. 4–8](slide-pages.md#lecture-5) · [Risk analysis supplement, pp. 2–6](slide-pages.md#risk-analysis-supplement)

## Scheduling · deck 8

**Go from the activity table to a management decision.** Check which tasks must finish before each activity can start. In the classroom PDM boxes the upper row reads ES, activity, EF and the lower row LS, duration, LF. From day 0, the forward pass takes the maximum predecessor EF at a merge. Backward from the project finish, take the minimum successor LS at a fork. Total float is `LS − ES = LF − EF`. With finish-to-start links and the earliest completion as the project deadline, follow each continuous zero-float path from start to finish. If the question asks to draw both formats, provide both diagrams. In this course the PDM drawing places the activity on a node. The diagram labelled CPM places it on an arrow between numbered events, with a single start and finish and a unique increasing event pair for each activity. Use a zero-duration dummy arrow where needed to represent the dependencies. [Deck 8, pp. 12–24](slide-pages.md#lecture-8-pdf)

### Full timing table

**Worked check for the exercise on p. 33.** A lasts 5 days. B (3 days) and C (4 days) both follow A. D (2 days) waits for both and E (5 days) follows D. One pass in each direction gives these values. [Deck 8, p. 33](slide-pages.md#lecture-8-pdf)

| Activity | ES | EF | LS | LF | Total float |
|---|---:|---:|---:|---:|---:|
| A | 0 | 5 | 0 | 5 | 0 |
| B | 5 | 8 | 6 | 9 | 1 |
| C | 5 | 9 | 5 | 9 | 0 |
| D | 9 | 11 | 9 | 11 | 0 |
| E | 11 | 16 | 11 | 16 | 0 |

A → C → D → E takes **16 days**. B can slip **one day** because C already keeps D waiting until day 9. To draw the same problem on arrows, one feasible numbering is A (1→2), B (2→3), C (2→4), a dummy (3→4), D (4→5) and E (5→6). A follow-up that tests understanding is “If B takes five days instead of three, when can D start?” D can then start on day 10. A → B → D → E becomes the critical path and the project finishes on day 17.

For a second case, use the **BestBuddy** sample. Its unit is **weeks**. The worked path 1 → 3 → 4 → 5 → 7 → 8 → 9 takes **20 weeks**. Part (c) asks about managing critical activities. Have the student explain which delay threatens completion immediately and how much float a different activity can use. [BestBuddy, p. 1](slide-pages.md#sample-problems-and-solutions)
