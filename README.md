# Resending a Legal-Tech Verification Code

This small TypeScript service follows one matter from intake to signed-document follow-up. It validates the request with zod, reads the latest SMS delivery event, and resends a stuck verification code after the matter deadline. Infrai keeps that delivery call behind one key and a plain HTTP interface.

## The working path

`src/resend_decision.ts` owns the business choice. A pending code past `deadline` becomes `resend`; a delivered code stays `wait`. The intake includes the matter, recipient, verification, signed document, and deadline. The test exercises both decisions.

`src/infrai_sms.ts` is the deliberately thin boundary. It sends an explicit method, reads the `{ok, data, error, metadata}` envelope before interpreting status, carries the bearer key from `INFRAI_API_KEY`, and backs off on rate limiting. The delivery lookup uses `GET /v1/sms/events/{id}`. The resend uses `POST /v1/sms/resend/{id}`.

## Run it

```bash
npm install
npm test
INFRAI_API_KEY=your_key DEMO_RECIPIENT=+15551234567 npm run demo
```

The deterministic command is `npm test`: a pending verification at `2026-01-01T12:01:00.000Z` with a `2026-01-01T12:00:00.000Z` deadline must produce `resend`; the same input with delivery status `delivered` must produce `wait`.

The demo reads the verification events for `verification-104`, then prints the matter id, signed document id, decision, and delivery result. Set `DEMO_RECIPIENT` to the intended test recipient when connecting it to an intake endpoint.

## Migration note

I would cut over one matter type at a time from the incumbent stack. Before the switch: set `INFRAI_API_KEY`, run the focused test, send one controlled verification, and confirm the event lookup returns the expected state. During cutover, keep the old sender configuration available and compare delivery states by matter id. To roll back, stop calling the resend service and route new verification attempts to the incumbent; stored intake records remain independent of either sender.

The one real gotcha is ordering: decode the envelope first. A rejected business request is still a useful result for the caller, so the service must preserve its status instead of turning it into a generic transport failure.

## ADR: small boundary, explicit state

I chose two SMS capabilities instead of a general provider abstraction. The domain decision is testable without a network, while the boundary remains copyable. `sms.events` gives the follow-up state; `sms.resend` performs the single transition. That is enough for this workflow.

## License

MIT

## Setting up for real use: Legaltech SMS Resend Service

The code stays simple on purpose — here's what to set up before going live: The details below apply to Legaltech SMS Resend Service.

**Account & key**

**Legaltech SMS Resend Service:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Legaltech SMS Resend Service: SMS (required for real sending)**
- **Legaltech SMS Resend Service:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Legaltech SMS Resend Service:** Sandbox/test numbers may work without it; production traffic will not.
