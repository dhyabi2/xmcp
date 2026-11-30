---
"@xmcp-dev/x402": patch
---

Nano: a payer no longer risks paying twice while its send is unconfirmed. The 402 that answers a Nano payment whose block is not confirmed yet (or not yet seen by the node) now keeps the payment's `orderId` instead of offering a new order, and the new `retryUnconfirmedNanoPayment` helper resends the same payment with a short, bounded backoff (`isNanoPaymentPending` tells such a 402 apart). The README payer flow uses it. `planNanoPayment` now reports a plain-text tool result as "no accepts list" instead of throwing a JSON `SyntaxError`.
