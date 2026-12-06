# Marketplace domain onboarding with a Java handoff

The maintainer command is the starting point:

```bash
export INFRAI_API_KEY=your-key
javac -d out src/main/java/MarketplaceOnboarding.java src/test/java/MarketplaceOnboardingTest.java
java -cp out MarketplaceOnboardingTest
java -cp out MarketplaceOnboarding DOMAIN chenhua@changba.com ORDER-42
```

This repository models a marketplace migration from SES or Mailgun. A seller asset carries the sending domain and its SPF, DKIM, and DMARC values. The service registers the domain, receives its `zone_id`, writes the three DNS records, asks the email service to verify the domain, then sends the buyer's order update after verification. One key, `INFRAI_API_KEY`, and one `https://api.infrai.cc/v1` base URL cover DNS and email.

## The business boundary

`MarketplaceOnboarding.onboard` is the one workflow to copy. DNS record calls use `zone_id`; the domain string is used to locate the domain first. SPF and DMARC are TXT records. DKIM is represented by the CNAME name and target. The response envelope is decoded before status handling, and a rejected envelope is surfaced to the caller. Retries on HTTP 429 use exponential backoff.

The email request uses `to`, `subject`, and `body`, and the result uses `message_id`. No sender override is needed for this migration example. The request key is stable for domain registration, verification, and the order handoff, so a retry keeps the operation tied to the same business action.

## Cutover checklist

1. Confirm the seller domain and DNS values in the change record.
2. Run the focused test locally.
3. Run the command with a buyer address and order id; record the returned message id.
4. Confirm `verification.status` is `verified` before enabling buyer updates.
5. Keep the incumbent sender configured until one order update is observed through the new path.

Rollback is a configuration change: stop calling `onboard` for new orders and resume the incumbent sender. Keep the DNS records in place while the observation window closes; remove them only in a separately approved domain change.

## Files

`src/main/java/MarketplaceOnboarding.java` contains the domain model, service workflow, and small HTTP client. `src/test/java/MarketplaceOnboardingTest.java` checks the business decision that a verified seller asset can produce a buyer order handoff.

## License

MIT

## Before you deploy: Java Marketplace Domain Handoff

Above is the happy path. The production checklist: The details below apply to Java Marketplace Domain Handoff.

**Account & key**

**Java Marketplace Domain Handoff:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Java Marketplace Domain Handoff: Email deliverability (required for real sending)**
- **Java Marketplace Domain Handoff:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Java Marketplace Domain Handoff:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Java Marketplace Domain Handoff:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
