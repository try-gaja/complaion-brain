---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/identity.md]]

- [ ] Was Complaion founded in 2023, as the LinkedIn page says, rather than 2024 as the press says?
- [ ] Is the team 45 people, as the CEO wrote on 2026-09-28, more than the About page's 40?
- [ ] Are more than 1,000 companies certified with you, above the 900 of the funding news?
- [ ] Besides Italy and Spain, which two countries does the partnership page's "4 Paesi" count?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Does Marco Cortinovis own operations and the auditors, and Alessandro Vaccarino the platform?
- [ ] Is Filippo Pastore, "Associate Founder" on LinkedIn, part of the leadership team?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Is Full the plan most customers with no compliance office choose, as the pricing page marks it?
- [ ] Is Growth, up to three standards from €9,800, a fourth plan beside Essential, Full and Premium?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is a single ISO 9001 for a company of 15 people quoted under €9,800?
- [ ] Is the renewal after three years included in the first quote, with no uplift?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Is the ceiling 250 employees, as the Italian home says, rather than 500 as the English one?
- [ ] Do IT and software firms make up most customers, as five of eleven case studies suggest?

### [[01-foundations/02-audience/02-segments/02-a-rule-that-binds-the-company.md]]

- [ ] Do you have NIS2 or DORA customers to show as a case study?
- [ ] Do you have Spanish ENS customers to show as a case study?

### [[02-wiki/01-product-marketing/01-context/02-personas/owner-manager/profile.md]]

- [ ] The owner-manager is our reading of who signs: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/it-lead/profile.md]]

- [ ] The IT lead is our reading of who carries ISO 27001: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/quality-and-safety-lead/profile.md]]

- [ ] The quality and safety lead is our reading of who keeps several standards: is it right, and what would you change?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Can the "5× più veloce" and "100% successo" be shown with a count of audits and a baseline?
- [ ] Is "fino al 40% in meno" on a second standard measured on your own quotes?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are Sicuro.it, Qalea and Vanta the competitors you meet, with no other to research by name?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
