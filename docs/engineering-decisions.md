# Engineering decisions

Separate network access from payment processing. Confirm payment using a trusted server-side status before granting access. Treat voucher issuance as an idempotent operation and avoid logging payment secrets. The last two are design requirements, not verified implementation claims.

[Back to case](../README.md)
