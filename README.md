# Lawyer Assistant — مساعدي IB (مساعد المحامي)

Lawyer Assistant connects Claude to a Saudi lawyer's own IB Law practice system, so the lawyer can ask about cases, hearings, objection deadlines, clients and invoices, and prepare cited drafts, inside a conversation. Each office's data is isolated and every call runs with the signed-in user's own permissions.

يربط «مساعدي IB» حساب المحامي بنظام مكتبه في منصة المحامي من IB، بصلاحياته هو وعلى بيانات مكتبه وحده.

It is built for lawyers and law offices in Saudi Arabia: litigation, case and hearing follow-up, objection and appeal deadlines, contract and memorandum review, Saudi legal research, clients, and billing.

صُمّم للمحامين ومكاتب المحاماة في السعودية: متابعة القضايا والجلسات، مواعيد الاعتراض والاستئناف، مراجعة العقود والمذكرات، البحث في الأنظمة والأحكام، الموكلون، والأتعاب والفواتير.

## Who it is for

Lawyers, legal consultants and law offices in Saudi Arabia who run their practice on IB Law, in Arabic or English.

للمحامين والمستشارين القانونيين ومكاتب المحاماة في المملكة العربية السعودية، بالعربية أو الإنجليزية.

## What it helps with

| Task | المهمة | Examples |
| --- | --- | --- |
| Cases | متابعة القضايا | Find a case by name, court number or client; case summary; stage; gaps |
| Hearings | الجلسات | Today's and this week's hearings; hearing preparation; session reports |
| Deadlines | مواعيد الاعتراض والاستئناف | Closest deadlines with days remaining; overdue work |
| Research | البحث القانوني والسوابق | Indexed Saudi laws, regulations, amendments, judgments and principles, with citations |
| Contracts and memoranda | العقود والمذكرات | Review risks and gaps; propose wording; draft for approval |
| Clients | الموكّلون | Find or add a client; draft a client update |
| Fees | الأتعاب والفواتير | Draft invoices; overdue invoices; collection follow-up; expense previews |
| Team | المهام والتذكيرات | Tasks; reminder and message previews, sent only after approval |

Case files, the legal library and messaging are available where the office has them enabled.

## Install

Once listed, search for **Lawyer Assistant** in Claude's plugin directory and install it.

## Requirements

- An active or trial IB Law office ([lawyer.ib.com.sa](https://lawyer.ib.com.sa)).
- The email registered with that office.

Some tools (legal library, case files, case workspace, messaging) depend on what is enabled for the office.

## Connect

1. Install the plugin. In Claude Code, run `/mcp`, choose `lawyer-assistant`, then authenticate.
2. Sign in with your office email and the verification step shown. Never paste a code into the conversation.
3. Choose the office if you belong to several, review the requested access, and approve.

The server is `https://lawyer.ib.com.sa/mcp` (Streamable HTTP, OAuth 2.1 with PKCE). No keys are stored in this plugin.

## Skills

| Skill | Use it for |
| --- | --- |
| `lawyer-assistant:practice-assistant` | Daily questions: hearings, deadlines, clients, invoices |
| `lawyer-assistant:case-review` | Evidence-based case review with gaps and conditional paths |
| `lawyer-assistant:legal-research` | Research and judgments from the connected legal library |
| `lawyer-assistant:document-review` | Contract, pleading and memorandum review |
| `lawyer-assistant:hearing-preparation` | Hearing preparation and session reports |
| `lawyer-assistant:case-followup` | Overdue work, deadlines, and reminder previews |

## Example prompts

- `وش عندي جلسات هذا الأسبوع؟` — What hearings do I have this week?
- `أي موعد اعتراض قرب يستحق؟` — Which objection deadlines are close?
- `مين ما سدّد فاتورته؟` — Which invoices are unpaid?
- `ادرس القضية واعرض أهم النواقص والخطوة التالية دون حفظ أو إرسال` — Review this case and show gaps and the next step, without saving or sending.
- `جهزني للجلسة القادمة` — Prepare me for the next hearing.

## Questions

**Is this legal advice? / هل هي استشارة قانونية؟** No. It organises work and prepares drafts for a lawyer to review. لا، هي مسودات يراجعها المحامي.

**Does it search the open web?** Its legal research uses only the connected library, states what it read, and says when support is missing.

**Can other offices see my data? / هل يرى مكتب آخر بياناتي؟** No. Each connection is tied to one office and one user's permissions.

**Can it file with a court?** No. It does not file or sign anything.

**Who can use it?** Offices with an active or trial IB Law subscription.

IB Lawyer is an independent private provider and is not affiliated with any court or government body.

## Safety

- The skills instruct Claude to summarise changes and ask for explicit confirmation before creating, updating or sending anything. Office permissions are enforced by the server.
- Invoices are created as drafts; sending is a separate request.
- The plugin records invoice payments and expenses. It does not move money.
- Output is a draft for a licensed lawyer to review. It is not legal advice, and reminders do not guarantee that a deadline is met.

## Privacy and support

Requests pass through the IB gateway to the user's office system. See the [privacy policy](https://lawyer.ib.com.sa/privacy) for data handling and retention, and the [terms](https://lawyer.ib.com.sa/terms).

To disconnect, remove the `lawyer-assistant` connection in Claude's settings. Support: [support@ib.com.sa](mailto:support@ib.com.sa) or the [FAQ](https://lawyer.ib.com.sa/#faq).

## Troubleshooting

- **No verification email, or no office listed:** check the email registered with the subscription, then contact support.
- **"Read-only connection":** reconnect and approve write access; the role in your office must allow it.
- **"Subscription not active":** renew the IB Law subscription.
- **A tool is refused as not enabled:** the feature is not turned on for that office.
