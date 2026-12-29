# Record a payment architecture decision

Open [Architecture Decision Records](https://www.syncyourcloud.io/tools/arch-decision-records) and sign in if prompted. Use the following fictional decision as a starting point. Keep it in proposed status until the responsible reviewer approves it.

## Example decision record

**Title** — Require human approval for refunds suggested by an assistant.

**Context** — Support staff spend time assembling order details. They want assistance with preparation while retaining authority over the transfer of funds.

**Decision** — The assistant may draft a refund. An authorised reviewer must approve the specific order, amount and currency before the payment service can act.

| Option | Trade-off |
| --- | --- |
| Keep preparation manual | Simpler to operate, but staff still have to collect the order details. |
| Let the assistant prepare a draft | Reduces repetitive preparation if the draft is accurate. Requires an approval queue and review time. |
| Allow automatic refunds | Could reduce waiting time, but exceeds the authority agreed for this pilot. |

**Evidence required** — Record the results of the [refund approval exercise](review-refund-agent.md). Confirm who reviewed the evidence and when.

**Review trigger** — Revisit the decision if the team proposes an automatic refund limit or changes the approval process.

## Check the record

Enter the decision date, context, rationale and alternatives. Ask a second person to explain who may move money, which options were rejected and what would reopen the decision. If they need the original meeting notes, revise the record.

---

[All payment guides](../../README.md#choose-a-tool) · [Access and sign-in](../explanations/authentication-and-access.md)
