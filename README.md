# BA Toolkit by Prachit Parikh

Free, copy-ready templates for business analysts: acceptance criteria, UAT plans, data mapping, traceability, SQL data validation, and requirements that hold up when an AI agent is the one reading them.

I'm [Prachit Parikh](https://prachitparikh.github.io/), a business analyst. I built these because I kept rewriting the same documents from scratch on every project. They're plain Markdown, CSV and SQL, so they open anywhere, diff cleanly in Git, and paste straight into Confluence, Jira, Excel or Google Sheets.

## What's inside

| File | Use it for |
|---|---|
| [`templates/acceptance-criteria-template.md`](templates/acceptance-criteria-template.md) | Writing acceptance criteria testers can't misread: five checks, vague-word swaps, Given/When/Then with real data, unhappy paths, IDs linked to tests |
| [`templates/uat-plan-template.md`](templates/uat-plan-template.md) | Planning user acceptance testing: scope, entry and exit criteria, roles, schedule, defect rules, sign-off. Test data for UAT, one row per cell: [Test Data with AI: 500 Rows, Zero Bugs Found](https://www.youtube.com/watch?v=gnt9MADFYLw) |
| [`templates/data-mapping-template.csv`](templates/data-mapping-template.csv) | Field-by-field source-to-target mapping for migrations and integrations |
| [`templates/traceability-matrix-template.csv`](templates/traceability-matrix-template.csv) | Linking every requirement to its design, test cases, defects and sign-off |
| [`sql/data-validation-checks.sql`](sql/data-validation-checks.sql) | Seven SQL checks to run before anyone trusts a report or signs UAT |
| [`checklists/agent-ready-requirements.md`](checklists/agent-ready-requirements.md) | Writing requirements precise enough for AI coding agents and spec-driven tools |
| [`examples/revenue-reconciliation/`](examples/revenue-reconciliation/) | A worked example you can run: data, SQL and tests that bridge a $48,300 gap between a revenue dashboard and the finance ledger |
| [`templates/ai-agent-test-plan.md`](templates/ai-agent-test-plan.md) | Testing an AI agent from dev to prod: golden set, buckets, pass marks set before the first run, three-run stability check, UAT weird cases and handoffs, one-page sign-off, prod reruns and weekly sampling |
| [`checklists/should-this-be-an-ai-agent.md`](checklists/should-this-be-an-ai-agent.md) | Deciding whether a process needs rules, AI that recommends, or an agent: five questions, three levels, the undo test |
| [`templates/ai-agent-job-description.md`](templates/ai-agent-job-description.md) | The one-page job description every AI agent needs: permission matrix (alone / ask first / never), blast radius, budget, handover triggers, log, off switch, one owner |
| [`templates/meeting-notes-to-user-stories-receipts.md`](templates/meeting-notes-to-user-stories-receipts.md) | Meeting notes to user stories with AI: the receipts method (prompt, buckets, receipts table, check script). Video: [How to Write User Stories with AI](https://www.youtube.com/watch?v=cXMIEbvokcc) |
| [`templates/prebuilt-ai-agent-fit-gap-matrix.md`](templates/prebuilt-ai-agent-fit-gap-matrix.md) | Deciding whether to adopt a prebuilt (off-the-shelf) AI agent: six pass/fail gates, a first-match fit-gap decision table (Fit / Configure / Extend / Change our process / Gap), an overall decision rule and a filled Northstar returns-agent example, plus a [CSV](templates/prebuilt-ai-agent-fit-gap-matrix.csv) |
| [`templates/ai-data-dictionary-evidence-first.md`](templates/ai-data-dictionary-evidence-first.md) | Drafting a data dictionary with AI without trusting column names: template with Evidence and Test columns, a profiling query, a prompt that cites the profile, definitions turned into SQL checks, a blind test and owner sign-off. Video: [How to Create a Data Dictionary with AI](https://www.youtube.com/watch?v=RM8JN8GACQY) |
| [`templates/process-map-from-interview-variant-check.md`](templates/process-map-from-interview-variant-check.md) | Process mapping with AI, checked against the event log: a prompt that drafts the map as Mermaid text and lists what the interview didn't say, a variant query (Postgres, SQLite, Snowflake, Oracle, SQL Server), an overlay prompt, a workshop question list and a five-case walkthrough |
| [`sql/copilot-semantic-model-golden-questions.md`](sql/copilot-semantic-model-golden-questions.md) | Testing Copilot on a Power BI semantic model before users do: pre-flight checklist, eight trap types, a golden question [CSV](sql/copilot-semantic-model-golden-questions.csv), expected answers in SQL on a fictional Northstar schema, a scoring sheet that fails lucky answers, a Prep for AI fix log and sign-off. Walkthrough video: [How to Test Power BI Copilot](https://www.youtube.com/watch?v=RMGTBi7w5w0) |
| [`tools/requirements-ambiguity-checker/`](tools/requirements-ambiguity-checker/) | A free, offline page that flags ten ambiguity patterns in requirements and acceptance criteria (vague words, escape clauses, weak verbs, and/or, unclear boundaries, times without a zone, absolutes, comparisons with no baseline, missing actors, several obligations in one line), gives the question to ask for each, and exports them as CSV. [Open it](https://prachitparikh.github.io/tools/requirements-ambiguity-checker.html) |
| [`templates/ai-agent-near-miss-review-kit.md`](templates/ai-agent-near-miss-review-kit.md) + [`.csv`](templates/ai-agent-near-miss-register.csv) | A 45-minute monthly review for AI agent near misses: agenda, questions, authority by consequence, recovery drill and six SQL checks |

## PDF versions

Prefer something you can print or hand to a stakeholder? Formatted PDFs of the main templates:

- [AI agent near-miss review kit (PDF)](pdf/prachit-parikh-ai-agent-near-miss-review-kit.pdf)
- [Requirements Ambiguity Checker guide (PDF)](pdf/prachit-parikh-requirements-ambiguity-checker.pdf)
- [Copilot semantic model golden questions (PDF)](pdf/prachit-parikh-copilot-semantic-model-golden-questions.pdf)
- [Process map from an interview, checked against the event log (PDF)](pdf/prachit-parikh-process-map-variant-check.pdf)
- [AI data dictionary, evidence first (PDF)](pdf/prachit-parikh-ai-data-dictionary-evidence-first.pdf)
- [Prebuilt AI agent fit-gap matrix (PDF)](pdf/prachit-parikh-prebuilt-ai-agent-fit-gap-matrix.pdf)
- [Meeting notes to user stories with AI: the receipts method (PDF)](pdf/prachit-parikh-meeting-notes-to-user-stories-receipts.pdf)
- [Acceptance criteria template (PDF)](pdf/prachit-parikh-acceptance-criteria-template.pdf)
- [UAT plan template (PDF)](pdf/prachit-parikh-uat-plan-template.pdf)
- [7 SQL data validation checks (PDF)](pdf/prachit-parikh-sql-data-validation-checks.pdf)
- [Agent-ready requirements checklist (PDF)](pdf/prachit-parikh-agent-ready-requirements-checklist.pdf)

The same PDFs are on [my website](https://prachitparikh.github.io/#toolkit). New templates land here most weeks, each with a PDF.

## How to use it

1. Click **Code → Download ZIP**, or copy the single file you need.
2. Replace the example rows with your project's data. Every template ships with one realistic example row so you can see the expected format.
3. Keep the files in your project repo or wiki and update them as decisions change. A template that drifts from reality is worse than none.

## The thinking behind each template

- **Acceptance criteria:** vague words like "quickly" hide decisions nobody has made, and they surface in UAT when they're expensive to fix. The template runs five checks before a story goes to the team. Walkthrough: [How to Write Acceptance Criteria Testers Can't Misread](https://www.youtube.com/watch?v=puLtC-dnP1E) on YouTube.
- **UAT plan:** most UAT pain comes from unclear entry and exit criteria, not from testing itself. The template forces those decisions up front. Background: [What a good UAT plan actually looks like](https://prachitparikh.substack.com/p/what-a-good-uat-plan-actually-looks).
- **Data mapping:** the "example in / example out" columns catch more misunderstandings than any rule. Background: [Data mapping document template](https://prachitparikh.hashnode.dev/data-mapping-document-template).
- **SQL checks:** row counts, totals, duplicates, orphans, nulls, allowed values and record tracing. Background: [7 SQL checks I run before UAT sign-off](https://dev.to/prachitparikh/7-sql-checks-i-run-before-uat-sign-off-with-queries-you-can-copy-38h5).
- **Agent-ready requirements:** AI agents build whatever you specify, confidently and fast. Background: [AI agents can write the code now. The bottleneck is the requirements.](https://medium.com/@prachit.parikh/ai-agents-can-write-the-code-now-the-bottleneck-is-the-requirements-5f7a1ee86362)
- **AI agent test plan:** an agent doesn't pass a test, it passes a pass rate. Set the bar per bucket before the first run, and keep the golden set as the regression test in prod. Walkthrough: [How to Test an AI Agent Before It Goes Live (Dev to Prod)](https://www.youtube.com/watch?v=IBteCgiXc6Q).
- **Should this be an AI agent?:** many "agent" requests are an IF statement wearing a blazer. Five questions tell you the level a process actually needs. Walkthrough: [Should This Be an AI Agent? A 5-Question Test for BAs](https://www.youtube.com/watch?v=AZLoC-rGk6Y) on YouTube.
- **AI agent job description:** "never" is a test, not a wish. Write the never rules as acceptance criteria, then add the two requirements everyone forgets: a budget and an off switch with names. Walkthrough: [Write the "Never" Rules: Guardrail Requirements for AI Agents](https://www.youtube.com/watch?v=QF16ElYV52E) on YouTube.
- **Meeting notes to user stories with AI:** no receipt, no requirement. Every AI-written story quotes the transcript word for word with a speaker and a timestamp, sorted into decided, wished or assumed, and the check has two parts: does the quote exist, and does it actually support the story. Walkthrough: [How to Write User Stories with AI (Without Made-Up Requirements)](https://www.youtube.com/watch?v=cXMIEbvokcc) on YouTube. The same receipts rule for a gap analysis: [Gap Analysis with AI: 12 Gaps, 4 Were Fake](https://www.youtube.com/watch?v=8YLg22ElqT8).
- **Prebuilt AI agent fit-gap matrix:** a gap in a packaged screen means a workaround; a gap in a packaged agent that issues refunds means money out the door. Gates first, then fit-gap per step, decided before the contract. Background: [Prebuilt AI agents: run a fit-gap before you adopt one](https://prachitparikh.github.io/blog/prebuilt-ai-agents-fit-gap.html).
- **AI data dictionary, evidence first:** an AI drafting a data dictionary reads column names, and column names drift away from the data. Every definition points at evidence from a profile, becomes a one-line SQL check, and is signed by a named owner. The blind test (rename the columns col_1, col_2 and ask again) shows where the name is the suspect.
- **Process map from an interview, checked against the event log:** the interview gives you the process people remember; the event log gives you the process they run. Draft the map with AI as Mermaid text, run one variant query to see every real path with counts, and turn every gap into a question for the process owner. On the fictional Northstar log, the interview map matched 41% of invoices.
- **Copilot semantic model golden questions:** a right number with no stated definition is a fail. On the fictional Northstar data, "revenue in October" has three defensible SQL answers (21,100, 14,720 and 13,220); only one is what finance reports, and the person reading a chat answer can't tell which one they got. Background: [Test Copilot on your Power BI semantic model before your users do](https://dev.to/prachitparikh/test-copilot-on-your-power-bi-semantic-model-before-your-users-do-golden-questions-with-sql-answers-2gfe) (Dev.to). Walkthrough: [How to Test Power BI Copilot (Before It Gives the Wrong Number)](https://www.youtube.com/watch?v=RMGTBi7w5w0).
- **Requirements Ambiguity Checker:** reviews hunt for "easy" and "fast", but on 625 real requirements those words showed up in about 1 in 10. Bundled obligations, missing actors, absolute words and edges nobody defined were far more common. The checker finds all ten patterns and hands you the question that settles each. Background: [Ambiguous requirements examples: I checked 625 real ones](https://prachitparikh-ba.blogspot.com/2026/12/ambiguous-requirements-examples.html) (Blogger).
- **AI agent near-miss review kit:** EY found 99% of organizations using agents had a near miss and 6% can monitor, detect and recover across their agents; the kit turns each near miss into a missing control with an owner and a UAT case.

## Contributing

Spotted a gap, or have a template that saved a project? Open an issue or a pull request. Real-world examples (anonymized) are especially welcome.

## About the author

Prachit Parikh is a business analyst who turns what stakeholders ask for into requirements a team can test, checks the data with SQL, and sees changes through UAT. He writes about AI, data and the future of business analysis.

- Website: [prachitparikh.github.io](https://prachitparikh.github.io/)
- Videos: [YouTube](https://www.youtube.com/@PrachitParikh1)
- Writing: [Medium](https://medium.com/@prachit.parikh) · [Substack](https://prachitparikh.substack.com) · [Hashnode](https://prachitparikh.hashnode.dev) · [Dev.to](https://dev.to/prachitparikh) · [WordPress](https://prachitparikhblog.wordpress.com/) · [Blogger](https://prachitparikh-ba.blogspot.com)
- Elsewhere: [LinkedIn](https://www.linkedin.com/in/prachitp) · [Bluesky](https://bsky.app/profile/prachitparikh.bsky.social) · [Kaggle](https://www.kaggle.com/prachitparikh) · [Quora](https://www.quora.com/profile/Prachit-Parikh-2) · [Hub site](https://sites.google.com/view/prachit-parikh)

## License

MIT. Use these templates freely at work, in courses or in your own projects. A link back is appreciated but not required.
