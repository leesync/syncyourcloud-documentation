# Compare three cloud designs over 24 months

A payments team spends £8,000 per month on cloud services and 80 hours on manual work. If its workload grows by 50% a year, how much work could the team face in two years?

Use the [Architecture Time Machine](https://www.syncyourcloud.io/time-machine/) to compare three scenarios. This exercise uses fictional data. You do not need to connect a cloud account.

## Set the starting point

1. Select **Edit your inputs**.
2. Set monthly cloud spend to **8000**, annual workload growth to **50%**, manual hours per month to **80**, staff cost per hour to **40** and the modernisation budget to **25000**.
3. Select **Apply figures**. Choose **Today** and check that monthly cloud spend is **£8,000**.

## Compare the same month

Select **24 mo**. Switch between the three scenarios without moving the timeline. Check the monthly figures against this table.

| Scenario | Cloud spend in month 24 | Manual work in month 24 |
| --- | ---: | ---: |
| Do nothing | £18,000 | 180 hours |
| Optimise | £14,760 | 135 hours |
| Modernise | £12,240 | 81 hours |

For a quick check, the unchanged monthly spend grows to £12,000 after one year and £18,000 after two. If you see £9,840 under **Optimise**, check whether the timeline still shows month 12.

## Check the cost per payment

Suppose the team processes 800,000 successful payments today and expects 1.8 million in month 24. Divide monthly cloud spend by successful payments for the same period. Use the same cost boundary each time, including the share of storage, logging and reconciliation that supports these payments.

- Today, £8,000 divided by 800,000 is **1p per payment**.
- At month 24, the unchanged design costs **1p per payment** even though the bill has more than doubled.
- At that same volume, **Optimise** costs **0.82p** and **Modernise** costs **0.68p** per payment.

These are separate calculations using fictional volumes. The simulator models workload growth. It does not count successful payments. If retries or reconciliation jobs grow faster than completed payments, track the two figures separately. Exclude processor fees and staff time from this cloud-only comparison.

## Decide what to investigate

Compared with **Optimise**, **Modernise** models £2,520 less cloud spend and 54 fewer manual hours in month 24. Those figures describe one month. The **Net benefit to date** figure covers the period up to that month and includes the modelled investment.

Open **How the illustrative figures work** to review the assumptions. Before choosing a design, ask which tasks account for those 54 hours and how you would measure the difference. Recovered time may free up staff capacity without reducing payroll.

**Try another run.** Change only the growth rate to zero. At month 24, **Do nothing** should still show £8,000. If your preferred design depends on rapid growth, record that assumption before proposing the investment.

---

[All payment guides](../../README.md#choose-a-tool) · [Access and sign-in](../explanations/authentication-and-access.md)
