# Rehearse a payment status outage

A fictional shop can accept orders, but its processor has stopped returning payment confirmations. The team needs to distinguish an unknown outcome from a declined payment.

## Prepare the playbook

Open the [Payment Failure Playbook](https://www.syncyourcloud.io/tools/failure-playbook). Sign in if prompted. Use the processor outage scenario and adapt the following exercise to your team.

| Runbook entry | Example |
| --- | --- |
| Detection | Orders continue to arrive while confirmation events stop. |
| Triage | Compare the latest confirmed order with the processor’s status information. Mark unresolved outcomes as unknown. |
| Owner | Payments on-call leads the investigation. The incident lead handles escalation. |
| Customer update | “We’re checking your payment. Please wait for confirmation before trying again.” |
| Recovery | Reconcile unresolved orders against the processor record and assign an owner to each remaining exception. |

## Test the handover

Give a colleague three fictional orders. One is paid, one was declined and one has no confirmed outcome. Ask them to use the playbook without help.

The exercise passes if they can classify all three, name the escalation owner and explain how the unresolved order will be checked. Record any ambiguity and repeat the exercise after editing the runbook.

Keep the exercise separate from live payments. A completed playbook still needs a rehearsal.

---

[All payment guides](../../README.md#choose-a-tool) · [Access and sign-in](../explanations/authentication-and-access.md)
