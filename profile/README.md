# Paysteer

**Source-available, self-hosted payment orchestration for Africa.**

Accepting payments across Africa means juggling dozens of providers, each with its
own API, webhook format, quirks and outages. Paysteer sits between your app and
those providers.

- **One integration.** A single API and webhook contract, whatever the provider behind it.
- **Rule-based routing.** Route each payment by country, currency, method, amount range and priority.
- **Automatic failover.** A provider is down? The payment retries through the next one, transparently.
- **Hosted payment page.** Send a payment link instead of building your own checkout.
- **Own your stack.** Self-hosted, no middleman on your money flows, no per-transaction platform fee.

[Website](https://paysteer.gausoft.workers.dev) · [Documentation](https://paysteer.gausoft.workers.dev/docs/)

### Providers

Djamo · FedaPay · Hub2 · Jèko · KkiaPay · Lomi · PawaPay · PayDunya · PayGate · Paystack · Qosic · Wave

Collection is the mandatory core; payout, balance and refund are opt-in per connector.
More connectors are planned, and contributions are welcome.

### Repositories

| | |
|---|---|
| [**paysteer**](https://github.com/paysteer/paysteer) | The monorepo: API core, dashboard, docs and connectors |

Server, packages and connectors under FSL-1.1-ALv2, SDKs under MIT. Early stage, pre-1.0.
