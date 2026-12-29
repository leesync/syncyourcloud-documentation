# Check how platform cost affects a payment automation estimate

A payments team is comparing two annual quotes for the same automation service. One costs £120,000 and the other £150,000. How much does the higher quote change the business case?

Use the [Payment Infrastructure Cost Calculator](https://www.syncyourcloud.io/opex-calculator/) with the fictional example figures. Keep customer details, credentials and transaction records out of the calculator.

## Run the first estimate

1. Start with the example inputs. Use **Continue** to move through the steps.
2. Set **Platform Cost (Annual)** to **120000**. Enter the annual total even if the supplier quotes monthly.
3. Choose **See Results**. Record **Modelled Annual Opportunity**, **Modelled Net Difference** and **Illustrative Payback**.

## Change one assumption

Select **Adjust My Numbers**. Leave the service count, cloud spend, staffing and incident inputs unchanged. Change **Platform Cost (Annual)** to **150000** and select **See Results** again.

| Measure | Expected change |
| --- | --- |
| Modelled Annual Opportunity | Stays the same |
| Modelled Net Difference | Falls by £30,000 |
| Illustrative Payback | Increases when the modelled annual opportunity is positive, subject to display rounding |

The model subtracts the annual platform cost from the annual opportunity. Changing the quote alone cannot increase the amount of work automation could remove.

If the annual opportunity changed, compare the other inputs across runs. If the net difference changed by £2,500, check whether you entered the monthly price difference instead of the annual one.

## Use the result in a review

Record the £30,000 difference separately from any expected savings. Ask the supplier which additional benefit would justify the higher quote and how your team could verify it. For example, compare handling time for the same type of payment exception before and after a trial.

The calculator produces illustrative estimates. Treat recovered staff time, avoided incidents and reductions in cloud bills as separate benefits when checking for overlap.

---

[All payment guides](../../README.md#choose-a-tool) · [Access and sign-in](../explanations/authentication-and-access.md)
