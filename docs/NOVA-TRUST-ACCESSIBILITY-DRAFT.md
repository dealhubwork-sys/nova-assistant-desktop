# Nova — Legal, Privacy & Accessibility Drafts

**Status: DRAFT — NOT APPROVED FOR PUBLICATION.** These drafts are a product and engineering starting point, not legal advice. Do not publish until the legal entity, contact details, services, processors, retention periods, pricing, payment flow and launch countries are confirmed and a qualified South African privacy/consumer-law professional has reviewed them.

## 1. Privacy notice — publication draft

Nova is operated by **[FULL LEGAL BUSINESS NAME]** ("Nova", "we", "us"). Privacy contact: **[PRIVACY EMAIL]**. Registered/physical address: **[ADDRESS]**.

### Information we may process
Depending on features a user chooses to use, Nova may process account identifiers and authentication information; prompts and responses; files, images or audio a user submits; settings and preferences; support messages; device, diagnostic and security logs; and payment or subscription status if paid services are introduced. The final published notice must list only data actually collected by the released product and distinguish required from optional data.

### Purposes and lawful grounds
We use information only to provide and secure the service, remember user-selected settings, respond to support requests, prevent abuse, meet legal obligations and—only where applicable—send marketing with a valid legal basis and an effective opt-out. The final notice must map each purpose to its lawful basis under the laws that apply.

### Service providers and international transfers
Nova may rely on hosting, authentication, AI model, analytics, payment, email and crash-reporting providers. **[LIST EACH PROVIDER, PURPOSE, DATA SHARED, LOCATION AND LINK TO ITS PRIVACY NOTICE.]** Do not enable an SDK or transfer personal information until its role, contract, security and cross-border transfer safeguards have been reviewed.

### Retention, security and rights
Keep information only as long as needed for the stated purpose, legal obligations and proportionate security records. Apply access controls, encryption and least privilege. Subject to applicable law, users may request access, correction, objection, withdrawal of consent and deletion. Contact **[PRIVACY EMAIL]**. Explain any lawful retention exceptions and identity-verification steps without collecting excessive identity data.

### Children
Nova's intended minimum age is **[SET PRODUCT AGE AFTER LEGAL REVIEW]**. Under South Africa's POPIA, a child is a person under 18 and processing children's personal information is restricted, subject to statutory authorisations including prior consent from a competent person. Do not treat a simple age checkbox as a substitute for legally valid parental/competent-person consent. Until a compliant process is designed and reviewed, do not knowingly onboard children or collect their personal information.

### Changes
Show the effective date and notify users of material changes where required.

## 2. Terms of service — publication draft

These terms apply to Nova services provided by **[FULL LEGAL BUSINESS NAME]** from **[ADDRESS/COUNTRY]**. Contact: **[SUPPORT EMAIL]**. Effective date: **[DATE]**.

- Use Nova lawfully and do not abuse, disrupt, reverse engineer where prohibited, or attempt unauthorised access.
- You retain rights in your input. You grant only the limited permissions needed to process it and provide features you request. State the actual AI-provider processing and retention arrangements in the privacy notice.
- AI outputs can be incomplete or wrong. Users must independently verify important information. Nova is not a substitute for professional medical, legal, financial, safety or emergency advice.
- Do not claim that Nova is always accurate, autonomous, secure against every threat, or able to perform actions that have not been implemented and tested.
- Explain account suspension, termination, support, intellectual property, user content, service changes, dispute handling and liability in plain language. Any exclusions must preserve non-excludable statutory consumer rights.
- Where a paid plan is offered, disclose the full price, currency, taxes, billing interval, renewal, cancellation and minimum term before purchase. No fee may be charged without clear disclosure and authorisation.
- South African mandatory consumer and privacy rights remain unaffected. Governing-law and dispute clauses require legal review for each launch market.

## 3. Refunds, cancellations and paid plans — publication draft

**Current commercial status: [CONFIRM WHETHER NOVA CURRENTLY CHARGES USERS].** Do not advertise paid subscriptions, charge fees or publish a definitive refund promise until the actual payment provider, product, billing model and legal entity are confirmed.

If paid services are introduced, display total price and recurring charges before payment; provide a clear cancellation route; explain the process and timing for refunds; and honour all non-waivable rights under applicable law, including relevant ECTA cooling-off and Consumer Protection Act rights in South Africa. Do not use a blanket "no refunds" term. Insert the actual support contact and payment-provider procedure: **[DETAILS TO CONFIRM]**.

## 4. Cookies and similar technologies — publication draft

Describe only technologies actually deployed. Strictly necessary storage may be required for login, security and user-selected settings. Analytics, advertising and other non-essential technologies must remain off until the user makes a valid choice where consent is required. The notice must identify each cookie/SDK, provider, purpose, duration and whether data leaves the country.

The consent interface must offer equally clear **Accept optional**, **Reject optional** and **Manage choices** actions; no pre-ticked optional categories; no forced consent; no blocking access merely to obtain analytics consent; and a persistent way to change or withdraw the choice. Record the policy version, categories and timestamp without retaining more than necessary.

## 5. Form consent and marketing

Use separate, unticked controls for optional marketing and optional analytics. Explain purpose at the point of collection. Do not bundle marketing consent with account creation or essential service terms. Record what notice/version was shown, the choice and timestamp. Every marketing email must identify the sender and include a working unsubscribe mechanism; process opt-outs promptly and retain only a minimal suppression record where needed to respect the opt-out.

## 6. Business identity and pricing disclosure

Before publication or sale, provide the verified legal name/status, registration details where applicable, physical and legal-service address, support email/telephone, country, and any required tax/payment disclosures. South Africa's ECTA section 43 requires specified supplier and transaction information for online sales. **Never invent registration numbers, addresses, memberships, accreditations or contact details.** Show all mandatory charges before checkout; do not use hidden fees, fake scarcity, fake reviews or unsupported performance/security claims.

## 7. Data deletion

Provide an authenticated in-product request and a privacy contact route. Confirm the request, verify account control proportionately, delete or anonymise eligible account data and associated user content across Nova-controlled systems and processors, and tell the user what must be retained by law and why. Document backup expiry and processor deletion timelines. Do not promise immediate deletion from immutable backups if that is not technically true. Ensure deletion cannot be triggered by another user.

## 8. Third-party SDK and stock asset register

Maintain a release-reviewed inventory containing: package/SDK or asset; version/source; owner; purpose; data collected; permissions; network destinations; retention; transfer location; licence/attribution terms; and review date. Remove unused SDKs. Do not ship stock imagery, fonts, icons, music or video without a recorded licence covering the intended commercial distribution and modification. Keep receipts/licence files and attribution notices where required.

## 9. Accessibility acceptance criteria

Target WCAG 2.2 AA for the web interface:
- Meaningful images have contextual alt text; decorative images use empty alt text.
- Text contrast is at least 4.5:1 for normal text and 3:1 for large text; controls and meaningful graphical objects meet applicable non-text contrast.
- All functions work with keyboard alone, with visible focus, logical focus order, no keyboard traps and accessible dialogs/menus.
- Use semantic headings, labels, names, error messages and status announcements; do not communicate state by colour alone.
- Respect reduced-motion preferences; provide pause/stop for non-essential moving content.
- Test zoom/reflow, screen readers, touch target sizes and form error recovery.

## 10. Release checklist

- [ ] Legal entity, country, privacy/support contacts and business disclosures verified.
- [ ] Privacy, terms and refund drafts reviewed by qualified counsel and published with effective dates.
- [ ] Actual SDKs, cookies, processors, international transfers and stock licences inventoried.
- [ ] Cookie choices work and persist; optional trackers are blocked until consent where required.
- [ ] Forms use separate, purpose-specific optional consent.
- [ ] Marketing opt-out works end-to-end, including provider suppression.
- [ ] Age policy and any competent-person consent workflow legally reviewed before serving children.
- [ ] Account deletion works across Firestore/storage/processors and has a tested retention schedule.
- [ ] Accessibility automated and manual tests pass, including keyboard and screen-reader checks.
- [ ] Pricing and refund terms match the actual checkout; no invented claims, reviews or business details.

## South African legal references for review
- Protection of Personal Information Act 4 of 2013 (POPIA), especially sections 34–35 on children's personal information: https://www.justice.gov.za/legislation/acts/2013-004.pdf
- Information Regulator POPIA guidance and FAQs: https://inforegulator.org.za/popia/
- Electronic Communications and Transactions Act 25 of 2002, including section 43 online-supplier disclosures: https://www.gov.za/documents/electronic-communications-and-transactions-act
- Consumer Protection Act 68 of 2008: https://www.gov.za/documents/consumer-protection-act

These sources are starting points. Applicability depends on the actual service, users, processing and countries. Obtain current legal review before launch.


## Desktop-specific implementation notes
- Desktop must expose the same privacy notice, terms, data deletion route and support contact as the web/mobile service, adapted to the installed-app UI.
- Document local processing separately from cloud AI-provider processing. Be explicit when prompts, files, audio, screenshots or telemetry leave the device.
- Provide controls to clear local conversation history, cached files and provider credentials where technically supported; distinguish local deletion from server-side account deletion and backups.
- Obtain operating-system permissions only when a feature is invoked and explain why (microphone, screen capture, accessibility/automation, file access).
- The desktop app's stock assets and bundled third-party components must be included in the licence and SDK register. Preserve upstream licence notices and attribution requirements.
- Cookie controls apply only if the desktop app actually uses web cookies or embedded web content that sets them; do not add a meaningless cookie banner to a purely local native screen. Provide privacy controls for telemetry and optional analytics instead.
