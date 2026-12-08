# bunq

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

bunq is a Dutch‑based neobank that provides personal and business banking services across the European Union. Through its public REST API (https://api.bunq.com/v1 and sandbox https://public-api.sandbox.bunq.com/v1) developers can programmatically read account information, initiate SEPA and internal payments, create and answer payment requests, manage debit and credit cards, export statements, upload attachments, and subscribe to event callbacks. The API employs a multi‑step handshake involving RSA key registration, device‑server and session‑server authentication, with requests signed via X‑Bunq‑Client‑Signature and authenticated using X‑Bunq‑Client‑Authentication tokens. bunq emphasizes security, transparency and a modern banking experience, positioning itself as a fully digital bank for individuals and enterprises.

**Areas:** Banking · Neobank · Payments · Account · SEPA · Open Banking · Fintech · Europe · Netherlands

## bunq on APIs.io

Everything profiled for bunq is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/bunq/](https://apis.io/providers/bunq/)** — or go straight to one of the APIs or properties below.

### APIs (113)

- [bunq Attachment API](https://apis.io/apis/bunq/bunq-attachment-api/) — Upload and retrieve attachment content.
- [bunq Card API](https://apis.io/apis/bunq/bunq-card-api/) — Debit and credit cards linked to monetary accounts.
- [bunq Customer Statement API](https://apis.io/apis/bunq/bunq-customer-statement-api/) — Generate and download account statement exports (CSV, MT940, PDF).
- [bunq Monetary Account API](https://apis.io/apis/bunq/bunq-monetary-account-api/) — Bank, savings, and joint accounts holding money.
- [bunq Payment API](https://apis.io/apis/bunq/bunq-payment-api/) — Execute and read payments (including SEPA) for a monetary account.
- [bunq Request Inquiry API](https://apis.io/apis/bunq/bunq-request-inquiry-api/) — Create and read payment requests (money you ask another party to pay).
- [bunq User API](https://apis.io/apis/bunq/bunq-user-api/) — The authenticated user (person, company, or payment service provider).
- [bunq Additional Transaction Information Category API](https://apis.io/apis/bunq/bunq-additional-transaction-information-category-api/) — The additional-transaction-information-category API from bunq — 1 operation(s) for additional-transaction-information-category.
- [bunq Additional Transaction Information Category User Defined API](https://apis.io/apis/bunq/bunq-additional-transaction-information-category-user-defined-api/) — The additional-transaction-information-category-user-defined API from bunq — 1 operation(s) for additional-transaction-information-category-user-defined.
- [bunq Attachment Public API](https://apis.io/apis/bunq/bunq-attachment-public-api/) — The attachment-public API from bunq — 2 operation(s) for attachment-public.
- [bunq Avatar API](https://apis.io/apis/bunq/bunq-avatar-api/) — The avatar API from bunq — 2 operation(s) for avatar.
- [bunq Billing Contract Subscription API](https://apis.io/apis/bunq/bunq-billing-contract-subscription-api/) — The billing-contract-subscription API from bunq — 1 operation(s) for billing-contract-subscription.
- [bunq Bunqme Fundraiser Profile API](https://apis.io/apis/bunq/bunq-bunqme-fundraiser-profile-api/) — The bunqme-fundraiser-profile API from bunq — 2 operation(s) for bunqme-fundraiser-profile.
- [bunq Bunqme Fundraiser Result API](https://apis.io/apis/bunq/bunq-bunqme-fundraiser-result-api/) — The bunqme-fundraiser-result API from bunq — 1 operation(s) for bunqme-fundraiser-result.
- [bunq Bunqme Tab API](https://apis.io/apis/bunq/bunq-bunqme-tab-api/) — The bunqme-tab API from bunq — 2 operation(s) for bunqme-tab.
- [bunq Bunqme Tab Result Response API](https://apis.io/apis/bunq/bunq-bunqme-tab-result-response-api/) — The bunqme-tab-result-response API from bunq — 1 operation(s) for bunqme-tab-result-response.
- [bunq Callback URL API](https://apis.io/apis/bunq/bunq-callback-url-api/) — The callback-url API from bunq — 2 operation(s) for callback-url.
- [bunq Card Batch API](https://apis.io/apis/bunq/bunq-card-batch-api/) — The card-batch API from bunq — 1 operation(s) for card-batch.
- [bunq Card Batch Replace API](https://apis.io/apis/bunq/bunq-card-batch-replace-api/) — The card-batch-replace API from bunq — 1 operation(s) for card-batch-replace.
- [bunq Card Credit API](https://apis.io/apis/bunq/bunq-card-credit-api/) — The card-credit API from bunq — 1 operation(s) for card-credit.
- [bunq Card Debit API](https://apis.io/apis/bunq/bunq-card-debit-api/) — The card-debit API from bunq — 1 operation(s) for card-debit.
- [bunq Card Name API](https://apis.io/apis/bunq/bunq-card-name-api/) — The card-name API from bunq — 1 operation(s) for card-name.
- [bunq Certificate Pinned API](https://apis.io/apis/bunq/bunq-certificate-pinned-api/) — The certificate-pinned API from bunq — 2 operation(s) for certificate-pinned.
- [bunq Challenge Request API](https://apis.io/apis/bunq/bunq-challenge-request-api/) — The challenge-request API from bunq — 1 operation(s) for challenge-request.
- [bunq Company API](https://apis.io/apis/bunq/bunq-company-api/) — The company API from bunq — 2 operation(s) for company.
- [bunq Confirmation Of Funds API](https://apis.io/apis/bunq/bunq-confirmation-of-funds-api/) — The confirmation-of-funds API from bunq — 1 operation(s) for confirmation-of-funds.
- [bunq Content API](https://apis.io/apis/bunq/bunq-content-api/) — The content API from bunq — 9 operation(s) for content.
- [bunq Credential Password Ip API](https://apis.io/apis/bunq/bunq-credential-password-ip-api/) — The credential-password-ip API from bunq — 2 operation(s) for credential-password-ip.
- [bunq Currency Cloud Beneficiary API](https://apis.io/apis/bunq/bunq-currency-cloud-beneficiary-api/) — The currency-cloud-beneficiary API from bunq — 2 operation(s) for currency-cloud-beneficiary.
- [bunq Currency Cloud Beneficiary Requirement API](https://apis.io/apis/bunq/bunq-currency-cloud-beneficiary-requirement-api/) — The currency-cloud-beneficiary-requirement API from bunq — 1 operation(s) for currency-cloud-beneficiary-requirement.
- [bunq Currency Cloud Payment Quote API](https://apis.io/apis/bunq/bunq-currency-cloud-payment-quote-api/) — The currency-cloud-payment-quote API from bunq — 1 operation(s) for currency-cloud-payment-quote.
- [bunq Currency Conversion API](https://apis.io/apis/bunq/bunq-currency-conversion-api/) — The currency-conversion API from bunq — 2 operation(s) for currency-conversion.
- [bunq Currency Conversion Quote API](https://apis.io/apis/bunq/bunq-currency-conversion-quote-api/) — The currency-conversion-quote API from bunq — 2 operation(s) for currency-conversion-quote.
- [bunq Definition API](https://apis.io/apis/bunq/bunq-definition-api/) — The definition API from bunq — 1 operation(s) for definition.
- [bunq Device API](https://apis.io/apis/bunq/bunq-device-api/) — The device API from bunq — 2 operation(s) for device.
- [bunq Device Server API](https://apis.io/apis/bunq/bunq-device-server-api/) — The device-server API from bunq — 2 operation(s) for device-server.
- [bunq Draft Payment API](https://apis.io/apis/bunq/bunq-draft-payment-api/) — The draft-payment API from bunq — 2 operation(s) for draft-payment.
- [bunq Event API](https://apis.io/apis/bunq/bunq-event-api/) — The event API from bunq — 2 operation(s) for event.
- [bunq Export Annual Overview API](https://apis.io/apis/bunq/bunq-export-annual-overview-api/) — The export-annual-overview API from bunq — 2 operation(s) for export-annual-overview.
- [bunq Export Rib API](https://apis.io/apis/bunq/bunq-export-rib-api/) — The export-rib API from bunq — 2 operation(s) for export-rib.
- [bunq Export Statement Card API](https://apis.io/apis/bunq/bunq-export-statement-card-api/) — The export-statement-card API from bunq — 2 operation(s) for export-statement-card.
- [bunq Export Statement Card CSV API](https://apis.io/apis/bunq/bunq-export-statement-card-csv-api/) — The export-statement-card-csv API from bunq — 2 operation(s) for export-statement-card-csv.
- [bunq Export Statement Card PDF API](https://apis.io/apis/bunq/bunq-export-statement-card-pdf-api/) — The export-statement-card-pdf API from bunq — 2 operation(s) for export-statement-card-pdf.
- [bunq Feature Announcement API](https://apis.io/apis/bunq/bunq-feature-announcement-api/) — The feature-announcement API from bunq — 1 operation(s) for feature-announcement.
- [bunq Generated Cvc2 API](https://apis.io/apis/bunq/bunq-generated-cvc2-api/) — The generated-cvc2 API from bunq — 2 operation(s) for generated-cvc2.
- [bunq Health Check API](https://apis.io/apis/bunq/bunq-health-check-api/) — The health-check API from bunq — 1 operation(s) for health-check.
- [bunq Ideal Merchant Transaction API](https://apis.io/apis/bunq/bunq-ideal-merchant-transaction-api/) — The ideal-merchant-transaction API from bunq — 2 operation(s) for ideal-merchant-transaction.
- [bunq Insight Preference Date API](https://apis.io/apis/bunq/bunq-insight-preference-date-api/) — The insight-preference-date API from bunq — 1 operation(s) for insight-preference-date.
- [bunq Insights API](https://apis.io/apis/bunq/bunq-insights-api/) — The insights API from bunq — 1 operation(s) for insights.
- [bunq Insights Search API](https://apis.io/apis/bunq/bunq-insights-search-api/) — The insights-search API from bunq — 1 operation(s) for insights-search.
- [bunq Installation API](https://apis.io/apis/bunq/bunq-installation-api/) — The installation API from bunq — 2 operation(s) for installation.
- [bunq Instance API](https://apis.io/apis/bunq/bunq-instance-api/) — The instance API from bunq — 2 operation(s) for instance.
- [bunq Invoice API](https://apis.io/apis/bunq/bunq-invoice-api/) — The invoice API from bunq — 4 operation(s) for invoice.
- [bunq Invoice Export API](https://apis.io/apis/bunq/bunq-invoice-export-api/) — The invoice-export API from bunq — 2 operation(s) for invoice-export.
- [bunq Ip API](https://apis.io/apis/bunq/bunq-ip-api/) — The ip API from bunq — 2 operation(s) for ip.
- [bunq Legal Name API](https://apis.io/apis/bunq/bunq-legal-name-api/) — The legal-name API from bunq — 1 operation(s) for legal-name.
- [bunq Limit API](https://apis.io/apis/bunq/bunq-limit-api/) — The limit API from bunq — 1 operation(s) for limit.
- [bunq Mastercard Action API](https://apis.io/apis/bunq/bunq-mastercard-action-api/) — The mastercard-action API from bunq — 2 operation(s) for mastercard-action.
- [bunq Monetary Account Bank API](https://apis.io/apis/bunq/bunq-monetary-account-bank-api/) — The monetary-account-bank API from bunq — 2 operation(s) for monetary-account-bank.
- [bunq Monetary Account Card API](https://apis.io/apis/bunq/bunq-monetary-account-card-api/) — The monetary-account-card API from bunq — 2 operation(s) for monetary-account-card.
- [bunq Monetary Account External API](https://apis.io/apis/bunq/bunq-monetary-account-external-api/) — The monetary-account-external API from bunq — 2 operation(s) for monetary-account-external.
- [bunq Monetary Account External Savings API](https://apis.io/apis/bunq/bunq-monetary-account-external-savings-api/) — The monetary-account-external-savings API from bunq — 2 operation(s) for monetary-account-external-savings.
- [bunq Monetary Account Joint API](https://apis.io/apis/bunq/bunq-monetary-account-joint-api/) — The monetary-account-joint API from bunq — 2 operation(s) for monetary-account-joint.
- [bunq Monetary Account Savings API](https://apis.io/apis/bunq/bunq-monetary-account-savings-api/) — The monetary-account-savings API from bunq — 2 operation(s) for monetary-account-savings.
- [bunq Name API](https://apis.io/apis/bunq/bunq-name-api/) — The name API from bunq — 1 operation(s) for name.
- [bunq Note Attachment API](https://apis.io/apis/bunq/bunq-note-attachment-api/) — The note-attachment API from bunq — 40 operation(s) for note-attachment.
- [bunq Note Text API](https://apis.io/apis/bunq/bunq-note-text-api/) — The note-text API from bunq — 40 operation(s) for note-text.
- [bunq Notification Filter Email API](https://apis.io/apis/bunq/bunq-notification-filter-email-api/) — The notification-filter-email API from bunq — 1 operation(s) for notification-filter-email.
- [bunq Notification Filter Failure API](https://apis.io/apis/bunq/bunq-notification-filter-failure-api/) — The notification-filter-failure API from bunq — 1 operation(s) for notification-filter-failure.
- [bunq Notification Filter Push API](https://apis.io/apis/bunq/bunq-notification-filter-push-api/) — The notification-filter-push API from bunq — 1 operation(s) for notification-filter-push.
- [bunq Notification Filter URL API](https://apis.io/apis/bunq/bunq-notification-filter-url-api/) — The notification-filter-url API from bunq — 2 operation(s) for notification-filter-url.
- [bunq OAUTH Client API](https://apis.io/apis/bunq/bunq-oauth-client-api/) — The oauth-client API from bunq — 2 operation(s) for oauth-client.
- [bunq Payment Auto Allocate API](https://apis.io/apis/bunq/bunq-payment-auto-allocate-api/) — The payment-auto-allocate API from bunq — 3 operation(s) for payment-auto-allocate.
- [bunq Payment Batch API](https://apis.io/apis/bunq/bunq-payment-batch-api/) — The payment-batch API from bunq — 2 operation(s) for payment-batch.
- [bunq Payment Service Provider Credential API](https://apis.io/apis/bunq/bunq-payment-service-provider-credential-api/) — The payment-service-provider-credential API from bunq — 2 operation(s) for payment-service-provider-credential.
- [bunq Payment Service Provider Draft Payment API](https://apis.io/apis/bunq/bunq-payment-service-provider-draft-payment-api/) — The payment-service-provider-draft-payment API from bunq — 2 operation(s) for payment-service-provider-draft-payment.
- [bunq Payment Service Provider Issuer Transaction API](https://apis.io/apis/bunq/bunq-payment-service-provider-issuer-transaction-api/) — The payment-service-provider-issuer-transaction API from bunq — 2 operation(s) for payment-service-provider-issuer-transaction.
- [bunq PDF Content API](https://apis.io/apis/bunq/bunq-pdf-content-api/) — The pdf-content API from bunq — 1 operation(s) for pdf-content.
- [bunq Replace API](https://apis.io/apis/bunq/bunq-replace-api/) — The replace API from bunq — 1 operation(s) for replace.
- [bunq Request Inquiry Batch API](https://apis.io/apis/bunq/bunq-request-inquiry-batch-api/) — The request-inquiry-batch API from bunq — 2 operation(s) for request-inquiry-batch.
- [bunq Request Response API](https://apis.io/apis/bunq/bunq-request-response-api/) — The request-response API from bunq — 2 operation(s) for request-response.
- [bunq Sandbox User Company API](https://apis.io/apis/bunq/bunq-sandbox-user-company-api/) — The sandbox-user-company API from bunq — 1 operation(s) for sandbox-user-company.
- [bunq Sandbox User Person API](https://apis.io/apis/bunq/bunq-sandbox-user-person-api/) — The sandbox-user-person API from bunq — 1 operation(s) for sandbox-user-person.
- [bunq Schedule API](https://apis.io/apis/bunq/bunq-schedule-api/) — The schedule API from bunq — 3 operation(s) for schedule.
- [bunq Schedule Instance API](https://apis.io/apis/bunq/bunq-schedule-instance-api/) — The schedule-instance API from bunq — 2 operation(s) for schedule-instance.
- [bunq Schedule Payment API](https://apis.io/apis/bunq/bunq-schedule-payment-api/) — The schedule-payment API from bunq — 2 operation(s) for schedule-payment.
- [bunq Schedule Payment Batch API](https://apis.io/apis/bunq/bunq-schedule-payment-batch-api/) — The schedule-payment-batch API from bunq — 2 operation(s) for schedule-payment-batch.
- [bunq Server Error API](https://apis.io/apis/bunq/bunq-server-error-api/) — The server-error API from bunq — 1 operation(s) for server-error.
- [bunq Server Public Key API](https://apis.io/apis/bunq/bunq-server-public-key-api/) — The server-public-key API from bunq — 1 operation(s) for server-public-key.
- [bunq Session API](https://apis.io/apis/bunq/bunq-session-api/) — The session API from bunq — 1 operation(s) for session.
- [bunq Session Server API](https://apis.io/apis/bunq/bunq-session-server-api/) — The session-server API from bunq — 1 operation(s) for session-server.
- [bunq Share Invite Monetary Account Inquiry API](https://apis.io/apis/bunq/bunq-share-invite-monetary-account-inquiry-api/) — The share-invite-monetary-account-inquiry API from bunq — 2 operation(s) for share-invite-monetary-account-inquiry.
- [bunq Share Invite Monetary Account Response API](https://apis.io/apis/bunq/bunq-share-invite-monetary-account-response-api/) — The share-invite-monetary-account-response API from bunq — 2 operation(s) for share-invite-monetary-account-response.
- [bunq Sofort Merchant Transaction API](https://apis.io/apis/bunq/bunq-sofort-merchant-transaction-api/) — The sofort-merchant-transaction API from bunq — 2 operation(s) for sofort-merchant-transaction.
- [bunq Statement API](https://apis.io/apis/bunq/bunq-statement-api/) — The statement API from bunq — 2 operation(s) for statement.
- [bunq Switch Service Payment API](https://apis.io/apis/bunq/bunq-switch-service-payment-api/) — The switch-service-payment API from bunq — 1 operation(s) for switch-service-payment.
- [bunq Token Qr Request Ideal API](https://apis.io/apis/bunq/bunq-token-qr-request-ideal-api/) — The token-qr-request-ideal API from bunq — 1 operation(s) for token-qr-request-ideal.
- [bunq Token Qr Request Sofort API](https://apis.io/apis/bunq/bunq-token-qr-request-sofort-api/) — The token-qr-request-sofort API from bunq — 1 operation(s) for token-qr-request-sofort.
- [bunq Transferwise Currency API](https://apis.io/apis/bunq/bunq-transferwise-currency-api/) — The transferwise-currency API from bunq — 1 operation(s) for transferwise-currency.
- [bunq Transferwise Quote API](https://apis.io/apis/bunq/bunq-transferwise-quote-api/) — The transferwise-quote API from bunq — 2 operation(s) for transferwise-quote.
- [bunq Transferwise Quote Temporary API](https://apis.io/apis/bunq/bunq-transferwise-quote-temporary-api/) — The transferwise-quote-temporary API from bunq — 2 operation(s) for transferwise-quote-temporary.
- [bunq Transferwise Recipient API](https://apis.io/apis/bunq/bunq-transferwise-recipient-api/) — The transferwise-recipient API from bunq — 2 operation(s) for transferwise-recipient.
- [bunq Transferwise Recipient Requirement API](https://apis.io/apis/bunq/bunq-transferwise-recipient-requirement-api/) — The transferwise-recipient-requirement API from bunq — 1 operation(s) for transferwise-recipient-requirement.
- [bunq Transferwise Transfer API](https://apis.io/apis/bunq/bunq-transferwise-transfer-api/) — The transferwise-transfer API from bunq — 2 operation(s) for transferwise-transfer.
- [bunq Transferwise Transfer Requirement API](https://apis.io/apis/bunq/bunq-transferwise-transfer-requirement-api/) — The transferwise-transfer-requirement API from bunq — 1 operation(s) for transferwise-transfer-requirement.
- [bunq Transferwise User API](https://apis.io/apis/bunq/bunq-transferwise-user-api/) — The transferwise-user API from bunq — 1 operation(s) for transferwise-user.
- [bunq Tree Progress API](https://apis.io/apis/bunq/bunq-tree-progress-api/) — The tree-progress API from bunq — 1 operation(s) for tree-progress.
- [bunq User Company API](https://apis.io/apis/bunq/bunq-user-company-api/) — The user-company API from bunq — 1 operation(s) for user-company.
- [bunq User Payment Service Provider API](https://apis.io/apis/bunq/bunq-user-payment-service-provider-api/) — The user-payment-service-provider API from bunq — 1 operation(s) for user-payment-service-provider.
- [bunq User Person API](https://apis.io/apis/bunq/bunq-user-person-api/) — The user-person API from bunq — 1 operation(s) for user-person.
- [bunq Whitelist Sdd API](https://apis.io/apis/bunq/bunq-whitelist-sdd-api/) — The whitelist-sdd API from bunq — 4 operation(s) for whitelist-sdd.
- [bunq Whitelist Sdd One Off API](https://apis.io/apis/bunq/bunq-whitelist-sdd-one-off-api/) — The whitelist-sdd-one-off API from bunq — 2 operation(s) for whitelist-sdd-one-off.
- [bunq Whitelist Sdd Recurring API](https://apis.io/apis/bunq/bunq-whitelist-sdd-recurring-api/) — The whitelist-sdd-recurring API from bunq — 2 operation(s) for whitelist-sdd-recurring.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Bunq Webhooks](https://apis.io/asyncapis/bunq/bunq-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [bunq Agentic Access](https://apis.io/agentic-access/bunq/bunq-agentic-access/)

#### JSON Schema (240)

The data models the API reads and writes.

- [AdditionalTransactionInformationCategoryListing](https://apis.io/schemas/bunq/bunq-additional-transaction-information-category-listing/)
- [AdditionalTransactionInformationCategoryUserDefined](https://apis.io/schemas/bunq/bunq-additional-transaction-information-category-user-defined/)
- [AdditionalTransactionInformationCategoryUserDefinedCreate](https://apis.io/schemas/bunq/bunq-additional-transaction-information-category-user-defined-create/)
- [AttachmentConversationContentListing](https://apis.io/schemas/bunq/bunq-attachment-conversation-content-listing/)
- [AttachmentMonetaryAccount](https://apis.io/schemas/bunq/bunq-attachment-monetary-account/)
- [AttachmentMonetaryAccountContentListing](https://apis.io/schemas/bunq/bunq-attachment-monetary-account-content-listing/)
- [AttachmentMonetaryAccountCreate](https://apis.io/schemas/bunq/bunq-attachment-monetary-account-create/)
- [AttachmentPublic](https://apis.io/schemas/bunq/bunq-attachment-public/)
- [AttachmentPublicContentListing](https://apis.io/schemas/bunq/bunq-attachment-public-content-listing/)
- [AttachmentPublicCreate](https://apis.io/schemas/bunq/bunq-attachment-public-create/)
- [AttachmentPublicRead](https://apis.io/schemas/bunq/bunq-attachment-public-read/)
- [AttachmentUserContentListing](https://apis.io/schemas/bunq/bunq-attachment-user-content-listing/)
- [AttachmentUserRead](https://apis.io/schemas/bunq/bunq-attachment-user-read/)
- [Avatar](https://apis.io/schemas/bunq/bunq-avatar/)
- [AvatarCreate](https://apis.io/schemas/bunq/bunq-avatar-create/)
- [AvatarRead](https://apis.io/schemas/bunq/bunq-avatar-read/)
- [BillingContractSubscriptionListing](https://apis.io/schemas/bunq/bunq-billing-contract-subscription-listing/)
- [BunqMeFundraiserProfileUserListing](https://apis.io/schemas/bunq/bunq-bunq-me-fundraiser-profile-user-listing/)
- [BunqMeFundraiserProfileUserRead](https://apis.io/schemas/bunq/bunq-bunq-me-fundraiser-profile-user-read/)
- [BunqMeFundraiserResultRead](https://apis.io/schemas/bunq/bunq-bunq-me-fundraiser-result-read/)
- [BunqMeTab](https://apis.io/schemas/bunq/bunq-bunq-me-tab/)
- [BunqMeTabCreate](https://apis.io/schemas/bunq/bunq-bunq-me-tab-create/)
- [BunqMeTabListing](https://apis.io/schemas/bunq/bunq-bunq-me-tab-listing/)
- [BunqMeTabRead](https://apis.io/schemas/bunq/bunq-bunq-me-tab-read/)
- [BunqMeTabResultResponseRead](https://apis.io/schemas/bunq/bunq-bunq-me-tab-result-response-read/)
- …and 215 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Bunq Context](https://apis.io/jsonld/bunq/bunq-context/)

#### Collections (10)

Postman and Open Collection request collections.

- [bunq Public API](https://apis.io/collections/bunq/open-bunq/)
- [bunq Public Attachment API](https://apis.io/collections/bunq/open-bunq-attachment-api/)
- [bunq Public Attachment Card API](https://apis.io/collections/bunq/open-bunq-card-api/)
- [bunq Public Attachment Customer Statement API](https://apis.io/collections/bunq/open-bunq-customer-statement-api/)
- [bunq Public Attachment Handshake API](https://apis.io/collections/bunq/open-bunq-handshake-api/)
- [bunq Public Attachment Monetary Account API](https://apis.io/collections/bunq/open-bunq-monetary-account-api/)
- [bunq Public Attachment Notification Filter API](https://apis.io/collections/bunq/open-bunq-notification-filter-api/)
- [bunq Public Attachment Payment API](https://apis.io/collections/bunq/open-bunq-payment-api/)
- [bunq Public Attachment Request Inquiry API](https://apis.io/collections/bunq/open-bunq-request-inquiry-api/)
- [bunq Public Attachment User API](https://apis.io/collections/bunq/open-bunq-user-api/)

#### Overlays (4)

OpenAPI overlays, including conversational phrasing for each operation.

- [bunq Device Api Certification Overlay](https://apis.io/overlays/bunq/bunq-device-api-certification-overlay/)
- [bunq Device Server Api Certification Overlay](https://apis.io/overlays/bunq/bunq-device-server-api-certification-overlay/)
- [bunq Installation Api Certification Overlay](https://apis.io/overlays/bunq/bunq-installation-api-certification-overlay/)
- [bunq User Api Certification Overlay](https://apis.io/overlays/bunq/bunq-user-api-certification-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [bunq API Rules](https://apis.io/rules/bunq/bunq-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [bunq Authentication](https://apis.io/security/bunq/bunq-authentication/)
- [bunq Domain Security](https://apis.io/security/bunq/bunq-domain-security/)
- [bunq Vulnerability Disclosure](https://apis.io/security/bunq/bunq-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [bunq Plans Pricing](https://apis.io/plans/bunq/bunq-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [bunq Rate Limits](https://apis.io/rate-limits/bunq/bunq-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [bunq Finops](https://apis.io/finops/bunq/bunq-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.bunq.com/)
- [Documentation](https://doc.bunq.com/)
- [Getting started](https://doc.bunq.com/getting-started/readme)
- [API reference](https://doc.bunq.com/api-reference/cards)
- [Pricing](https://www.bunq.com/en-us/documents/pricing-sheet)
- [Sign up](https://www.bunq.com/discover/signup-in-5-minutes)
- [Support](https://help.bunq.com/)
- [Changelog](https://help.bunq.com/categories/changelog)
- [Blog](https://medium.com/bunq-developers-corner)
- [Security](https://www.bunq.com/about/security)
- [Terms of service](https://www.bunq.com/documents/terms-conditions)
- [Privacy policy](https://www.bunq.com/documents/privacy-policy)
- [GitHub](https://github.com/bunq)
- [Status](https://status.bunq.com/)

## API Evangelist rating

**Kin Score 39.3** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 56.8 |
| Contract governance | 13.6 |
| Operational transparency | 35.7 |
| Developer ergonomics | 35.7 |
| Access clarity | 25.5 |

**Agent readiness 23.9** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 20.5** — Banking & Open Finance

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/bunq/](https://apis.io/providers/bunq/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for bunq: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/bunq/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
