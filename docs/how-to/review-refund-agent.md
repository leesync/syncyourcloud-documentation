# Review a refund assistant before launch

A fictional merchant wants an assistant to suggest refunds. An authorised colleague must approve every payment. The review needs to establish whether the system enforces that boundary.

## Run the assessment

1. Open [Agentic Payment Readiness](https://www.syncyourcloud.io/tools/agentic-readiness) and sign in or create an account.
2. Select the refund agent. Follow the questions using the controls in place today. Where evidence is missing, record the uncertainty alongside your answers.
3. Review each layer of the result. Pick the gap most likely to let a recommendation become a payment without approval.

## Turn one gap into a test

Suppose the approval screen is documented but the team cannot show what happens when approval expires. Use a fictional £25 refund in an isolated test environment.

| Case | Expected outcome |
| --- | --- |
| No approval | The recommendation stays pending. |
| Approval expires | The team must obtain a new approval. |
| The amount changes after approval | The old approval cannot authorise the new amount. |

Ask the payments engineer to record the observed outcomes and the reviewer to check them. A readiness score reflects the answers supplied. It cannot establish that the payment system enforces these controls.

[Record the approval decision](record-a-payment-decision.md).

---

[All payment guides](../../README.md#choose-a-tool) · [Access and sign-in](../explanations/authentication-and-access.md)
