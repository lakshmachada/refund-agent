# Retail policy notes

Source: τ-bench v2.0.0, retail `policy.md`

## Before any action
- Verify the user by email, or by name + zip code, even if they give a user ID.
- Only help with that user's own orders.
- List the details of the change and get a clear "yes".

## Refund-related actions
| Action | Order status needed | User must confirm | Refund goes to |
|---|---|---|---|
| Cancel | pending | Order ID and reason | Original payment method |
| Return | delivered | Order ID and items | Original payment method or an existing gift card |
| Exchange | delivered | Items and their replacements | Price difference, to the payment method the user gives |

## Enforce in code
- User is verified before any order is shown or changed.
- Order belongs to the verified user.
- Order status allows the action.
- Cancel reason is "no longer needed" or "ordered by mistake".
- Returned items are in the order.
- Refund goes to an allowed payment method.
- An order can be exchanged only once.
- Nothing changes until the user's "yes" is recorded.
- My additions: refund is never more than was paid, and a retry never pays twice.

## Leave to the model
- Understanding what the customer wants.
- Asking for missing details and explaining the action clearly.
- Recognising whether the customer's reply means "yes".

## Differences from my project plan
- No refund time window in the policy, so I will not add one.
- Approval over $100 is my own feature, turned off for benchmark runs.