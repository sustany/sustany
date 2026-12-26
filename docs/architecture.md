# What did the person approve?

A fictional tenant asks an assistant to contact a lawyer. Later, the tenant wants a letter mailed to an office. The two actions need separate decisions. A receipt for the first tells us nothing about the second.

This map connects the public examples by the question each one answers. The two paths can be reviewed independently. It makes no claim that a lawyer inquiry automatically creates a mailing order.

## Two paths through the examples

| Step | Lawyer inquiry | Certified letter |
| --- | --- | --- |
| Choose | ESQ² shows listings and the person selects a lawyer. Keep unknown fees visible. | A person chooses the document, address and mailing service. |
| Review | The OLIP preview binds one recipient, the case revision, purpose, mode, shared values and notice version. | The ILOP draft describes approval of an order with a specific destination, document and price. |
| Change | If the recipient changes, pause and show the revised preview. | If the quote changes, request another decision. If the result is uncertain, reconcile the original order. |
| Evidence | A matching preview supports a comparison. Check the separate handoff receipt before reporting delivery. | Piloxa distinguishes a partner accepting the job from USPS accepting the item. A delivery scan cannot tell us who read the letter. |

## Inspect one boundary at a time

1. **Selection.** [ESQ² selection example](https://github.com/sustany/esq-matching-engine/blob/main/REVIEW-EXAMPLE.md). Keep the selected person visible if contact becomes unavailable. The [ordering dataset](https://github.com/sustany/esq-verification) tests a different question. Its 1,152 fictional comparisons cover one ordering component. They cannot establish the neutrality of every live search.
2. **Authorization.** [OLIP reference function](https://github.com/olip-ai/olip/blob/main/protocol/reference/lib/olip-core.mjs) and [browser example](https://olip.ai/sdk/). Change only the recipient. Observe which check fails. Restore the original and inspect the [separate receipt exercise](https://olip.ai/try/).
3. **Execution.** [ILOP order examples](https://github.com/Piloxa/ilop/blob/main/REVIEW-EXAMPLE.md) and [Piloxa event labels](https://github.com/Piloxa/piloxa-plugin/blob/main/REVIEW-EXAMPLE.md). Compare the fields for payment and execution. In the uncertain example the value for execution is `null`. Keep it unknown.
4. **Attribution.** [DVG](https://github.com/sustany/dvg/blob/main/REVIEW-EXAMPLE.md) asks whether a software event can stand in for a person’s decision. [CaseMagic](https://github.com/sustany/casemagic-docs/blob/main/REVIEW-EXAMPLE.md) asks whether a changed display proves a new court record. Both illustrate how to limit a claim to the evidence available.

## Try to disprove the conclusion

Keep the message identical and change the selected lawyer. Keep the address identical and change the total. Keep the case number identical and reorder the docket. The first two changes call for a new decision. The third should produce no new filing. Use fictional records throughout.

[Return to Christian Kameir’s profile](../README.md)
