# Security policy

## Report a vulnerability privately

Do not open a public issue. Open the **Security** tab of this repository and choose [**Report a vulnerability**](https://github.com/ankit-tiwari-dev/medaimart/security/advisories/new). Only the maintainer sees the report.

Include what an attacker can do, the steps or request that shows it, and the commit you tested.

## What counts

- Reading or changing another user's orders, wallet, KYC documents or disputes.
- Getting a rider or admin permission the account should not have.
- Marking an order as paid without a valid Razorpay signature, or changing a wallet balance.
- Getting around sign-in, email codes or rate limits.
- A secret or personal detail exposed by the API, the logs or the client.

Test only with accounts you own, and run the app locally where you can. Do not test against other people's data on the live site.

## Supported versions

Fixes go into `main`. There are no older supported releases.
