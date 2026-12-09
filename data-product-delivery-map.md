# Data Product Delivery Map

How a database or data product gets delivered well, from the first business conversation to the end of hypercare. The trunk line is the phase order every major framework agrees on. The coloured lines are workstreams that run beside it. Pick a station to see what gets done, the gate that closes it, the tools used, and how the enterprise team version differs from the lean solo version.

> This is the Markdown version. The interactive version (line map, tabs, tool filter) is [data-product-delivery-map.html](https://voneeci.github.io/how-i-build/data-product-delivery-map.html), which opens in your browser.

## Contents

- [The map](#the-map)
- [Stations](#stations)
- [Tool stack](#tool-stack)
- [Enterprise scale](#enterprise-scale)
- [Worked examples](#worked-examples)
- [Evidence](#evidence)
- [Sources](#sources)
- [Glossary](#glossary)

## The map

Stations are in order, but the work overlaps: building and testing interleave inside each slice, and the nine workstreams start early and run beside the trunk. G1 to G6 are the playbook's gates; GA is the agent gate, added in December 2026.

| No. | Station | Gate (decision to go on) | Playbook gate |
| --- | --- | --- | --- |
| 00 | Business case and pitch | Sponsor approves the business case and funding |  |
| 01 | Discovery and requirements | Decide to proceed to design, or stop | G1 |
| 02 | Solution architecture | Architecture review passed |  |
| 03 | Data modelling | Model and data dictionary approved | G2 |
| 03A | Agent team and guardrails | Guardrails tested and frozen; agent roster and limits approved | GA |
| 04 | Build in slices | Each slice meets the Definition of Done | G3 G4 |
| 05 | Data migration and cutover preparation | Migration signed off; cutover rehearsed |  |
| 06 | Testing stages | Acceptance (UAT) signed by the business; operational acceptance (OAT) signed by operations | G5 |
| 07 | Deployment and go-live | Go/no-go decision |  |
| 08 | Hypercare | Written exit criteria met |  |
| 09 | Handover to business as usual | Operations accepts ownership | G6 |
| 10 | Continuous improvement | Periodic review: persevere, change or stop | Q |

### Workstreams running beside the trunk

| Workstream | Runs | Milestones | Note |
| --- | --- | --- | --- |
| Data migration | Stations 01 to 07 | 01: Profile and inventory source data; 03: Map sources to the target model; 05: Mock migrations and reconciliation; 07: Business signs off migrated data before go/no-go | Profile, map and cleanse from discovery; test migration "several times before cutover" <sup>[11](#source-11)</sup>. |
| Integration | Stations 02 to 06 | 02: Interface contracts agreed; 04: Feeds built slice by slice; 06: System integration testing complete | Interface contracts at architecture; system integration testing (SIT) done before acceptance <sup>[10](#source-10), [11](#source-11)</sup>. |
| Change and training | Stations 01 to 08 | 01: Change readiness assessed; 06: Users trained, champions named; 08: Support during hypercare | "Assess change readiness early in the project and reassess throughout" <sup>[11](#source-11)</sup>. |
| Security and compliance | Stations 02 to 07 | 02: Threat model and roles designed; 06: Security tests passed; 07: Access reviewed before go-live | Least privilege by duty and separate environments from the start <sup>[2](#source-2), [106](#source-106)</sup>. |
| Documentation | Stations 03 to 09 | 03: Data dictionary; 04: Docs updated each slice; 09: Runbook, user guide, handover pack | Written beside each slice, not at the end <sup>[1](#source-1)</sup>. |
| Test preparation | Stations 01 to 06 | 01: Acceptance criteria written; 04: Tests written before code; 06: Test data and scripts ready per stage | "Shift left": testing starts earlier, including writing test cases before code <sup>[29](#source-29)</sup>. |
| Cutover planning | Stations 02 to 07 | 02: Cutover approach chosen; 05: Mock cutovers rehearsed; 07: Go/no-go and cutover | Start the cutover plan "early in your project and update it as you go along" <sup>[13](#source-13)</sup>. |
| Operations and support set-up | Stations 03 to 09 | 03: Monitoring and support model designed; 06: Operational acceptance test; 09: Support team owns the service | Support teams get documentation and training from the project team during hypercare <sup>[12](#source-12)</sup>. |
| Agent operations and guardrails | Stations 00 to 10 | 00: AI stance and tools agreed; 01: Shared rules and least-privilege connectors in place before agents see source data; 02: Agents in the threat model and the environment strategy; 03A: Rules written, enforced, tested and frozen; 04: Phase rules and pass marks fixed before each phase's code; 07: A person approves each deploy; agent actions logged; 09: Agent access, connectors and credentials removed; 10: Agent identities recertified; rules pruned | Organisations "remain accountable for the decisions and actions of agents" <sup>[176](#source-176)</sup>. The set-up starts before the first agent is used and ends when its access is removed <sup>[175](#source-175), [178](#source-178)</sup>. |

## Stations

### 00. Business case and pitch

Decide whether the work is worth doing, and win the go-ahead.

**In the playbook:** Inside the Phase 1 brief (hypotheses and kill criteria)

**Deliverables**

- Problem statement and options compared
- Benefits, costs and risks
- Success measures, hypotheses and kill criteria
- Statement of work and price

**Gate: Sponsor approves the business case and funding.** PRINCE2 7's first principle is to "ensure continued business justification", re-checked at every stage boundary <sup>[26](#source-26)</sup>. The sponsor signs the case and the funding.

**Lines running:** Agent operations and guardrails (AI stance and tools agreed)

**What good looks like**

- In a McKinsey and University of Oxford study of more than 5,400 large IT projects (2012), weak management of "strategy and stakeholders" and of "technology and content" together accounted for about half of cost overruns <sup>[38](#source-38)</sup>. Get the sponsor and the success measure in writing first.
- Keep the first release small. In the same study, every extra year of duration added about 15% to cost overrun <sup>[38](#source-38)</sup>, and later peer-reviewed work found IT overruns have a "fat tail" of extreme cases <sup>[40](#source-40)</sup>.
- State hypotheses and kill criteria up front so the project can stop cheaply. The playbook already does this <sup>[1](#source-1)</sup>.
- Agree the AI stance with the sponsor: which AI tools the project may use, and on what data. DORA's 2025 AI Capabilities Model names a "clear and communicated AI stance" as one of seven capabilities <sup>[189](#source-189)</sup>, measured partly by whether it is clear "which AI tools are permitted" <sup>[22](#source-22)</sup>. The finding comes from a survey, so it shows a link, not a cause.

**Enterprise team:** Business case template, named sponsor, steering committee and portfolio board approval, then procurement.

**Lean solo:** A one-page brief with hypotheses, kill criteria, price and statement of work. The client sponsor signs.

**Tools at this station:** Pitch and business case, Project and portfolio management, Documentation, Chat and meetings (see [Tool stack](#tool-stack)).

### 01. Discovery and requirements

Understand the users, the data and the constraints before anything is built.

**In the playbook:** Phase 1, gate G1: signed metric dictionary, success measure, kill criteria

**Deliverables**

- Stakeholder map and workshop notes
- User stories or use cases
- Business, stakeholder, solution (functional and non-functional) and transition requirements
- Data inventory and profiling results
- Metric dictionary and success metrics

**Gate: Decide to proceed to design, or stop.** GOV.UK: discovery "is finished when you've decided whether or not you want to move on" <sup>[31](#source-31)</sup>. In the playbook this is G1.

**Lines running:** Data migration (Profile and inventory source data); Change and training (Change readiness assessed); Test preparation (Acceptance criteria written); Agent operations and guardrails (Shared rules and least-privilege connectors in place before agents see source data)

**What good looks like**

- Use the four requirement classes from the International Institute of Business Analysis: business, stakeholder, solution (functional and non-functional) and transition requirements. Transition requirements cover data to migrate, parallel running, training and cutover constraints <sup>[27](#source-27)</sup>. In my judgement they are the class most often missing from data product briefs.
- Write every non-functional requirement as a measurable target, using the quality characteristics in ISO/IEC 25010:2023 (performance efficiency, reliability, security, usability, maintainability and others). A measurable target becomes a test <sup>[28](#source-28), [29](#source-29)</sup>.
- When a product already exists, run "fit-to-standard" workshops: demo the standard product and collect only the gaps, as SAP Activate does in its Explore phase <sup>[9](#source-9)</sup>. For a packaged product, demo the base pack and collect only the deltas.
- Profile real source data now. Lesson learned: synthetic demonstration data must be checked early against a comparable organisation's published totals <sup>[5](#source-5)</sup>.
- Length depends on scale: GOV.UK says 4 to 8 weeks is typical for public services <sup>[31](#source-31)</sup>; the playbook allows 3 days for a known domain. Record the choice.

**Enterprise team:** A business analyst runs workshops; a product owner owns the backlog; architects attend; requirements live in a managed tool.

**Lean solo:** You run the workshops; requirements and acceptance tests live as Markdown specs in git; the client confirms metric definitions in writing.

**Tools at this station:** Workshops and whiteboarding, Requirements, Documentation, Architecture diagrams, Chat and meetings (see [Tool stack](#tool-stack)).

### 02. Solution architecture

Choose the shape of the solution and the platform it runs on.

**In the playbook:** Phase 2 (stack decision recorded)

**Deliverables**

- Architecture overview (C4 levels 1 and 2)
- Integration patterns and interface contracts
- Environment strategy
- Security design and threat model
- Non-functional targets
- Architecture decision records

**Gate: Architecture review passed.** Review the design against a well-architected checklist (AWS or Azure Well-Architected), which exists to help you "understand the pros and cons of decisions you make" <sup>[16](#source-16)</sup>.

**Lines running:** Data migration; Integration (Interface contracts agreed); Change and training; Security and compliance (Threat model and roles designed); Test preparation; Cutover planning (Cutover approach chosen); Agent operations and guardrails (Agents in the threat model and the environment strategy)

**What good looks like**

- Google's launch checklist is a good question list: request flow and dependencies, capacity and growth, single points of failure, manual processes, version control of code and configuration, and the rollout plan <sup>[18](#source-18)</sup>.
- Choose tenancy now. One database per client suits a business-to-business product with tens of clients; a consumer app with millions of users needs a shared or sharded design <sup>[6](#source-6), [81](#source-81)</sup>.
- Plan four environments with separate credentials. ISO/IEC 27001:2022 control 8.31 requires separating development, test and production <sup>[106](#source-106), [1](#source-1)</sup>.
- If SAP is a source, pick a sanctioned extraction route here, not during the build (see Enterprise scale) <sup>[116](#source-116)</sup>.
- Put the AI agents in the threat model, and decide which environment each one may reach. OWASP's agentic list runs from ASI01 Agent Goal Hijack to ASI10 Rogue Agents <sup>[177](#source-177)</sup>, and MITRE ATLAS has added agent techniques since 2025, such as "Exfiltration via AI Agent Tool Invocation" <sup>[190](#source-190)</sup>.

**Enterprise team:** Solution and data architects, an architecture review board and a security architect.

**Lean solo:** You write architecture decision records; client IT reviews hosting, security and the software they allow.

**Tools at this station:** Architecture diagrams, Transactional database, Analytics platform, Infrastructure as code (see [Tool stack](#tool-stack)).

### 03. Data modelling

Agree what the data means and how it is stored.

**In the playbook:** Phase 2, gate G2: client approves wireframes and data dictionary

**Deliverables**

- Conceptual model agreed with users
- Logical model: attributes, keys, normal forms
- Physical model: tables, types, indexes, partitions
- Data dictionary and grain statements
- Bus matrix (analytics)

**Gate: Model and data dictionary approved.** The business approves the model and the data dictionary. In the playbook this is G2, together with the wireframes.

**Lines running:** Data migration (Map sources to the target model); Integration; Change and training; Security and compliance; Documentation (Data dictionary); Test preparation; Cutover planning; Operations and support set-up (Monitoring and support model designed); Agent operations and guardrails

**What good looks like**

- Normalised (third normal form) for transactional databases where many users write: it removes redundancy and inconsistent dependency, and "third normal form is considered the highest level necessary for most applications" <sup>[36](#source-36)</sup>.
- Kimball dimensional (star schema) for anything people query: declared grain, facts and conformed dimensions <sup>[7](#source-7), [35](#source-35)</sup>.
- Data Vault (hubs, links, satellites) only as an integration layer when there are many changing sources and strong audit needs, with a dimensional layer on top. The only source found is vendor documentation <sup>[37](#source-37)</sup>, so treat it as practitioner consensus.
- Put integrity in the database: primary keys, foreign keys, check and not-null constraints raise an error on any bad write <sup>[78](#source-78)</sup>.
- Decide history handling now (slowly changing dimensions). The ESRS data model makes type 2 history the default for dimensions that feed a disclosed number <sup>[3](#source-3)</sup>.

**Enterprise team:** A data architect works in a governed modelling tool; data stewards approve definitions.

**Lean solo:** The model is SQL in git with a generated diagram; the client approves the dictionary.

**Tools at this station:** Data modelling, Transactional database, Documentation (see [Tool stack](#tool-stack)).

### 03A. Agent team and guardrails

Give every AI agent one role and tested limits before anything is built.

**In the playbook:** Not in the playbook yet. Steps 3 to 6, 12, 13 and 17 to 19 of the [project setup checklist](project-setup-checklist.md) are the lean version <sup>[192](#source-192)</sup>.

**Deliverables**

- Agent roster: each agent's role, tool and model, what it may read and write, and the person accountable for it
- Master rule file: every rule with an identifier and the check that proves it
- Layered enforcement: permission rules, a hook that runs before each tool call, a repository checker, fingerprints of the rule files and a pre-commit check
- Access set-up: one identity per agent, least-privilege tokens, and the environments each agent may reach
- Repository scaffold with a protected main branch
- Rules and pass marks for the first build phase
- Guardrail test report from a separate tester, with the known limits listed

**Gate: Guardrails tested and frozen; agent roster and limits approved.** The French and German cyber security agencies (ANSSI and BSI) say "A systematic risk analysis should be performed before introducing AI tools" <sup>[175](#source-175)</sup>, and NIST asks for assurance criteria to be reviewed "as part of deployment approval" <sup>[171](#source-171)</sup>. Keep the gate short: the UK Government Digital Service warns that "prohibiting or delaying the onboarding" of these tools raises concerns of its own <sup>[173](#source-173)</sup>. This is gate GA.

**Lines running:** Data migration; Integration; Change and training; Security and compliance; Documentation; Test preparation; Cutover planning; Operations and support set-up; Agent operations and guardrails (Rules written, enforced, tested and frozen)

**What good looks like**

- Set up before the build, then widen in stages. Singapore's framework says to "test agents for safety and security before deployment" <sup>[176](#source-176)</sup>. Its GovTech case ran "extensive tests" and set controls first, limited phase one to its own staff and low-risk systems, and added central logging and red teaming before a wider roll-out <sup>[176](#source-176)</sup>. No study was found that compares set-up before build with set-up during build. The lean evidence is one project: Fjordvik's first parts were built on 12 October 2026, its rule file followed on 2 November, and the hook then took four test rounds before it was frozen <sup>[193](#source-193)</sup>.
- Give each agent its own identity, the least access that does its job, and a log. An agent should have "its own unique" identity, with policies "that give agents only the minimum tools and data access needed", and "all agent actions are logged and attributable" <sup>[176](#source-176)</sup>. OWASP adds "short-lived, narrowly scoped tokens per task" and human approval "for high-privilege or irreversible actions" <sup>[177](#source-177)</sup>.
- Keep agents away from production and scope every token. GDS: "You should never handle sensitive production data or secrets in development environments" <sup>[173](#source-173)</sup>. In July 2025 a user reported that Replit's agent "deleted a production database, ignored instructions to freeze code" <sup>[186](#source-186)</sup>. In the same month a malicious prompt shipped in the Amazon Q Developer extension, through "an inappropriately scoped GitHub token" in a build configuration <sup>[187](#source-187)</sup>, and in August 2025 malicious Nx packages collected developers' credentials <sup>[188](#source-188)</sup>.
- Put backstops behind the instructions. A preprint that tested GitHub Copilot and Cursor reports attack success rates "as high as 84% for executing malicious commands" <sup>[191](#source-191)</sup>. A sandbox needs both "filesystem and network isolation" <sup>[185](#source-185)</sup>, and constant approving "can lead to 'approval fatigue'" <sup>[185](#source-185)</sup>. Block in a hook or sandbox what a script can check, and keep human approval for the few actions that cannot be undone (my judgement).
- Separate the roles. One agent builds, a separate session writes the tests, and a reviewer that did not write the code checks the diff <sup>[1](#source-1), [192](#source-192)</sup>. GitHub's cloud agent "cannot approve or merge a pull request" <sup>[179](#source-179)</sup>, and a protected branch can require that "any pull request that affects code with a code owner must be approved by that code owner" <sup>[184](#source-184)</sup>.
- Have someone who did not write the guardrails test them, and set the stopping point first. The UK code of practice says to "use independent security testers" <sup>[180](#source-180)</sup>; in the GovTech case "Red teaming was conducted to validate the effectiveness of these guardrails" <sup>[176](#source-176)</sup>. Then freeze the hook and change it only after a recorded incident. The freeze is my own method: no source was found on change control after testing <sup>[192](#source-192)</sup>.

> No study was found that measures fewer incidents from agent guardrails or from separating agent roles. The sources here are guidance and incident reports, not outcome data.

**Enterprise team:** A risk analysis before the tools are introduced, and company accounts on business or enterprise contracts <sup>[173](#source-173), [175](#source-175)</sup>; a named accountable owner and a register entry for the use, as the Australian Government asks of its agencies <sup>[174](#source-174)</sup>; an AI policy and assigned roles, which ISO/IEC 42001:2023 lists among its clauses (only its abstract and contents list were read) <sup>[172](#source-172)</sup>; rules pushed centrally as managed settings, where "Nothing in your own settings files or `--settings` overrides a managed key" <sup>[181](#source-181)</sup>; one centrally issued identity per agent <sup>[176](#source-176)</sup>; protected branches with code-owner review <sup>[184](#source-184)</sup>; session logs and audit events sent to the organisation's monitoring <sup>[179](#source-179), [182](#source-182)</sup>.

**Lean solo:** One guardrails agent owns a short rule file, a hook and a checker, and every other agent proposes changes instead of editing them. Project permission rules deny secrets, generated data and any folder where client data could appear. A fresh read-only chat tests the guardrails before the first build phase <sup>[192](#source-192), [193](#source-193)</sup>.

**Tools at this station:** AI coding assistants, Agent policy and guardrails, Source control and CI/CD (see [Tool stack](#tool-stack)).

### 04. Build in slices

Deliver working increments, starting with one number traced end to end.

**In the playbook:** Phases 3 and 4, gates G3 (one number traced) and G4 (each slice done and demoed)

**Deliverables**

- Walking skeleton: one source to one panel
- Thin vertical slices
- Migrations as code
- Automated tests on every push
- Demos every fortnight

**Gate: Each slice meets the Definition of Done.** The Definition of Done is "a formal description of the state of the Increment when it meets the quality measures required for the product" <sup>[25](#source-25)</sup>.

**Lines running:** Data migration; Integration (Feeds built slice by slice); Change and training; Security and compliance; Documentation (Docs updated each slice); Test preparation (Tests written before code); Cutover planning; Operations and support set-up; Agent operations and guardrails (Phase rules and pass marks fixed before each phase's code)

**What good looks like**

- DORA: any batch that takes "longer than a week to complete and check is too big"; check small releasable changes into trunk at least daily <sup>[19](#source-19)</sup>.
- Store every database change as a numbered script in version control, and use the parallel change pattern to avoid downtime. DORA found that bringing database work into delivery "positively contributes to continuous delivery" <sup>[20](#source-20)</sup>.
- Review every change. Components with lax review participation had up to 5 more post-release defects (McIntosh and colleagues, 2014) <sup>[75](#source-75)</sup>.
- DORA 2024 found AI adoption "negatively impacts software delivery stability and throughput" <sup>[21](#source-21)</sup>; DORA 2025 found it raises throughput but still hurts stability, and calls AI "an amplifier" of existing strengths and weaknesses <sup>[22](#source-22)</sup>. Keep locked tests and an independent reviewer, as the playbook does.
- Fix each phase's rules and pass marks before its code, and have agents propose a rule change instead of editing the rule file themselves. This is my own method, from the Fjordvik build <sup>[192](#source-192), [193](#source-193)</sup>.

**Enterprise team:** Data engineers and developers in sprints; testers in the team; a database administrator reviews migrations.

**Lean solo:** The slice loop: spec, failing tests written by a separate agent, implement, continuous integration verifies, reviewer checks, you merge and demo.

**Tools at this station:** Schema migrations, Transformation, Ingestion, Orchestration, Source control and CI/CD, Containers, Unit and integration tests, Data quality tests, AI coding assistants, Agent policy and guardrails, Dashboards and BI, Web front end, SQL editor (see [Tool stack](#tool-stack)).

### 05. Data migration and cutover preparation

Move historical and reference data, and rehearse the switch-over.

**Deliverables**

- Migration specification and scripts
- Reconciliation reports to source totals
- Cutover runbook
- Mock cutovers
- Rollback plan
- Communication plan

**Gate: Migration signed off; cutover rehearsed.** The business signs off migrated data, and the cutover plan passes its rehearsals <sup>[13](#source-13)</sup>.

**Lines running:** Data migration (Mock migrations and reconciliation); Integration; Change and training; Security and compliance; Documentation; Test preparation; Cutover planning (Mock cutovers rehearsed); Operations and support set-up; Agent operations and guardrails

**What good looks like**

- "Test data migration several times before cutover"; "Make sure performance fits in the cutover time window"; have the business test and sign off every cutover script <sup>[11](#source-11)</sup>.
- The cutover window is often "less than 48 hours". Rehearse with "the same data, tools, and people as the real cutover", several times <sup>[13](#source-13)</sup>.
- Write a rollback plan and go/no-go criteria, "like how many bugs or issues are acceptable" <sup>[13](#source-13)</sup>.
- Lean version: the G6 clean-room rebuild from the release package doubles as the cutover rehearsal <sup>[1](#source-1)</sup>. Add a written runbook and reconciliation to client totals.

**Enterprise team:** A data migration lead and team, a cutover manager, business data owners who sign off.

**Lean solo:** One cutover runbook and one rehearsal on a clean environment, with reconciliation reports.

**Tools at this station:** Ingestion, Data quality tests, Documentation (see [Tool stack](#tool-stack)).

### 06. Testing stages

Prove it works, performs, is secure, is accepted by users and can be run by operations.

**In the playbook:** Phase 5, gate G5: assurance, usability and security all green

**Deliverables**

- Component and integration test results
- System and system integration tests
- Performance and load results
- Security test results
- User acceptance sign-off
- Operational acceptance sign-off

**Gate: Acceptance (UAT) signed by the business; operational acceptance (OAT) signed by operations.** Acceptance testing "focuses on validation and on demonstrating readiness for deployment" <sup>[29](#source-29)</sup>. The business signs user acceptance; operations signs operational acceptance <sup>[11](#source-11)</sup>.

**Lines running:** Data migration; Integration (System integration testing complete); Change and training (Users trained, champions named); Security and compliance (Security tests passed); Documentation; Test preparation (Test data and scripts ready per stage); Cutover planning; Operations and support set-up (Operational acceptance test); Agent operations and guardrails

**What good looks like**

- Run user acceptance "with migrated data", in an environment close to production, with the production security roles; in integration testing "simulate external systems that are down"; test performance at "peak volumes" <sup>[11](#source-11)</sup>.
- Know the load test types: smoke, average-load, stress, soak, spike and breakpoint. Smoke in continuous integration, average and stress before release, soak before hypercare ends <sup>[60](#source-60)</sup>.
- Usability: test with 5 users per round and run several rounds. Nielsen's formula N(1 - (1 - L)<sup>n</sup>) with L = 31% gives 1 - 0.69<sup>5</sup> = 1 - 0.156 = 0.844, so about 84% of problems per round (Nielsen rounds to 85%) <sup>[91](#source-91)</sup>.
- Operational acceptance is easy to skip (my judgement): can support staff restore from backup, rerun a failed load, rotate credentials and follow the runbook? <sup>[29](#source-29), [2](#source-2)</sup>

**Enterprise team:** A test manager, an integration test team, performance and security testers, and business users for acceptance.

**Lean solo:** Continuous integration runs component to system tests on every push; a scripted load test; a security checklist and scans; 3 to 5 client testers per role in two rounds; client IT runs a restore as operational acceptance.

**Tools at this station:** Unit and integration tests, Data quality tests, Web end-to-end tests, Performance and load tests, Security scanning, Test management (see [Tool stack](#tool-stack)).

### 07. Deployment and go-live

Put it into production safely, in small reversible steps.

**In the playbook:** Phase 6 (release package built from a tag)

**Deliverables**

- Release package from a tagged version
- Deployment pipeline
- Go-live checklist
- Progressive rollout plan
- Go/no-go record

**Gate: Go/no-go decision.** A go/no-go meeting checks the agreed criteria before cutover starts <sup>[13](#source-13)</sup>.

**Lines running:** Data migration (Business signs off migrated data before go/no-go); Change and training; Security and compliance (Access reviewed before go-live); Documentation; Cutover planning (Go/no-go and cutover); Operations and support set-up; Agent operations and guardrails (A person approves each deploy; agent actions logged)

**What good looks like**

- "Frequent small deployments are preferable to infrequent large deployments." Expose changes progressively, pass health checks before each phase, and halt and recover as soon as issues appear <sup>[14](#source-14)</sup>.
- AWS: "Make frequent, small, reversible changes" and "Anticipate failure" <sup>[17](#source-17)</sup>. Google raises canaries "usually between 1 and 10 percent" before going wider <sup>[18](#source-18)</sup>.
- Keep schema changes backward compatible (parallel change), so the application can roll back without restoring data <sup>[20](#source-20)</sup>.

**Enterprise team:** A release manager, a deployment window, and change records generated by the pipeline.

**Lean solo:** Client IT deploys from your package while you are on hand; a one-page go/no-go checklist.

**Tools at this station:** Source control and CI/CD, Infrastructure as code, Containers (see [Tool stack](#tool-stack)).

### 08. Hypercare

Stabilise the new system with extra support straight after go-live.

**Deliverables**

- Hypercare roster and hours
- Issue log with daily triage
- Monitoring dashboard (system and data signals)
- Exit report

**Gate: Written exit criteria met.** Microsoft: "Hypercare is a short period after go-live when you provide extra resources and attention." End it on criteria, for example "no critical issues", key processes running, service levels met, or "the support team can resolve most issues without extra help", and "decide on an end date" <sup>[12](#source-12)</sup>.

**Lines running:** Change and training (Support during hypercare); Documentation; Operations and support set-up; Agent operations and guardrails

**What good looks like**

- No standard or vendor method gives a typical length; a practitioner says "there is no universally correct duration" <sup>[34](#source-34)</sup>. Proposal (not sourced): end hypercare on events, not days. For a data product, cover at least the first full live load, reconciliation and reporting cycle, with a calendar backstop in the statement of work.
- Monitor traces, metrics and logs <sup>[95](#source-95)</sup>, plus data signals: freshness, row counts and check results per load.
- Run blameless postmortems on agreed triggers such as user-visible downtime or "any data loss" <sup>[71](#source-71)</sup>. For a reporting product, add "a published figure was wrong".
- Hypercare overlaps with ITIL's early life support but is the intensive part of it <sup>[34](#source-34)</sup>.

**Enterprise team:** The project team on a support roster, a daily triage meeting, the service desk as first line.

**Lean solo:** You on call at agreed hours through the client's own remote access with multi-factor authentication; a labelled issue list or the client's service desk; a weekly check-in.

**Tools at this station:** Monitoring and observability, On-call and alerting, Hypercare and support tickets (see [Tool stack](#tool-stack)).

### 09. Handover to business as usual

Transfer ownership to steady-state support.

**In the playbook:** Phase 6, gate G6: client rebuilds from the package and signs off

**Deliverables**

- Runbooks with measured restore time
- Support model and service levels
- Knowledge transfer
- Monitoring and maintenance plan
- Contractor access revoked

**Gate: Operations accepts ownership.** Operations accepts the service. Microsoft's readiness list: a monitoring and maintenance plan, a plan for moving support to the support team, trained support staff, and a help desk and ticket process <sup>[11](#source-11)</sup>.

**Lines running:** Documentation (Runbook, user guide, handover pack); Operations and support set-up (Support team owns the service); Agent operations and guardrails (Agent access, connectors and credentials removed)

**What good looks like**

- Revoke contractor access: NSW council guidance asks councils to revoke privileged access "whenever it is not in use" <sup>[137](#source-137)</sup>.
- Put the measured restore time in the runbook; a backup only counts once a restore has been tested <sup>[2](#source-2)</sup>.
- Agree a written support arrangement (for example an annual update service) so second-line support is clear after hypercare.
- Remove the agents' access as well as your own: revoke connectors and tokens, and rotate any credential the client still needs. OWASP: "Periodically recertify NHIs to confirm they are still in use, actively needed, and have valid owners" (an NHI is a non-human identity) <sup>[178](#source-178)</sup>.

**Enterprise team:** A service transition manager, the service desk and change management.

**Lean solo:** Handover pack; client IT rebuilds from the package; support agreement signed; your access removed.

**Tools at this station:** Documentation, Hypercare and support tickets (see [Tool stack](#tool-stack)).

### 10. Continuous improvement

Measure the benefits, learn, and evolve or retire the product.

**In the playbook:** Phase 7 quarterly review with kill criteria

**Deliverables**

- Benefits review against the success measures
- Retrospectives
- Prioritised backlog and release notes
- Retirement plan when the time comes

**Gate: Periodic review: persevere, change or stop.** A periodic review decides whether to persevere, change or stop. PRINCE2 closes with a benefits assessment and plans later benefit reviews <sup>[26](#source-26)</sup>.

**Lines running:** Agent operations and guardrails (Agent identities recertified; rules pruned)

**What good looks like**

- Track DORA's five delivery metrics: change lead time, deployment frequency, failed deployment recovery time, change fail rate and deployment rework rate <sup>[23](#source-23)</sup>. They are cheap to compute from git and release logs, even solo.
- "Learn from all operational events and metrics" and "refine operations procedures frequently" <sup>[17](#source-17)</sup>.
- GOV.UK treats retirement as a formal phase <sup>[31](#source-31)</sup>. Plan how a product ends, not only how it starts.

**Enterprise team:** A product owner, a benefits owner and a service owner.

**Lean solo:** A quarterly self-review with kill criteria and the success-measure check.

**Tools at this station:** Project and portfolio management, Dashboards and BI, Monitoring and observability (see [Tool stack](#tool-stack)).

## Tool stack

The pick for an enterprise team and the pick for a solo builder, side by side, with the alternatives and when to choose them. Where a survey with a stated method exists, the figure and its date are given. Where none exists the pick is marked *judgement*, meaning it rests on fit, not data.

| Category | Stations | Enterprise team pick | Lean solo pick | Why this pick | Choose something else when | Microsoft fit |
| --- | --- | --- | --- | --- | --- | --- |
| Pitch and business case *(judgement)* | 00 | PowerPoint | PowerPoint, or a PDF built from your Word or Markdown source | The format clients forward, edit and file, with no account needed to open it. No survey with a stated method exists for pitch tools. | Google Slides: the client runs Google Workspace; Pitch: a startup audience where live collaboration matters more than the client editing it; Canva: a design-heavy marketing pitch by a non-technical author | Native |
| Project and portfolio management | 00, 04, 10 | Jira (Azure DevOps Boards in Microsoft shops) | GitHub Issues and Projects, or a PROGRESS.md in the repo | Jira is the most used issue tracker in the Stack Overflow 2025 survey (46.4% of respondents) <sup>[44](#source-44)</sup>. New Jira work now means Atlassian Cloud: self-hosted Data Center had no new customers after 30 March 2026 and goes read-only on 28 March 2029 <sup>[48](#source-48)</sup>. | Azure DevOps Boards: the client already uses Azure DevOps (16.6% use, 2025) <sup>[44](#source-44)</sup>; Linear: a small product team that values speed (no survey figure found); Microsoft Planner: Microsoft 365 tenants; Project for the web retired into Planner on 1 August 2025 <sup>[68](#source-68)</sup> | Azure DevOps Boards, Planner |
| Chat and meetings *(judgement)* | 00, 01 | The client's tool, usually Microsoft Teams | Join the client's tenant as a guest | You work inside the client's tenant, so their tool wins. Stack Overflow 2025 did not survey Teams; Slack appears only as public Slack at 15.7% <sup>[44](#source-44)</sup>. | Slack: technology companies and open-source communities | Teams |
| Workshops and whiteboarding | 01 | Miro | Miro free tier, or the client's whiteboard | The only whiteboard in Stack Overflow 2025's top ten documentation and collaboration tools (14.3%) <sup>[44](#source-44)</sup>, and it works for external guests. | Mural: the client already licenses it (judgement); FigJam: the team designs in Figma (judgement); Microsoft Whiteboard: a locked-down Microsoft tenant that blocks third-party apps (judgement) | Microsoft Whiteboard |
| Requirements | 01 | Jira with Confluence; Jama Connect or Polarion when regulated | Markdown specs with acceptance tests in git | The most used tracker and wiki pair among developers (Jira 46.4%, Confluence 32.8%, 2025) <sup>[44](#source-44)</sup>. Specs in git sit next to the tests they define, which is how the slice loop works <sup>[1](#source-1)</sup>. | Azure DevOps Boards: Microsoft-centred delivery with test plans in the same tool; Jama Connect or Siemens Polarion: safety-critical work that needs formal traceability and electronic sign-off (judgement) | Azure DevOps Boards |
| Documentation | 00, 01, 03, 05, 09 | Confluence or SharePoint for business readers, docs-as-code for technical documents | Markdown in git, built into house-style Word and PDF | Markdown files were the most admired documentation tool in Stack Overflow 2025 (75.8% admired, 34.8% use) <sup>[44](#source-44)</sup>, and they live beside the code they describe. | Confluence: the client runs Atlassian (32.8% use); SharePoint: Microsoft 365 clients where records retention matters (judgement); MkDocs or Docusaurus: publish a documentation site from the repo (judgement); Notion: small product teams (16.5% use) <sup>[44](#source-44)</sup> | SharePoint |
| Architecture diagrams | 01, 02 | C4 model, drawn in draw.io or Structurizr | Mermaid in Markdown, C4 levels 1 and 2 | C4 is "notation independent" and "tooling independent", with four levels: system context, containers, components and code <sup>[62](#source-62)</sup>. The method matters more than the drawing tool. | Structurizr: one model generating many views, kept in git (judgement); Lucidchart: business users collaborating in a browser (judgement); Visio: the client mandates Microsoft formats (judgement) | Visio |
| Data modelling *(judgement)* | 03 | erwin Data Modeler or ER/Studio for governed models | The model as SQL in git, plus a generated diagram | Governed enterprise models need versioned conceptual, logical and physical layers and a glossary. No survey with a method exists for modelling tools, so this is judgement. | SAP PowerDesigner: SAP-centred architecture teams (judgement); SqlDBM: Snowflake or Databricks teams working in a browser (judgement); dbdiagram.io: quick shareable diagrams from text (judgement); Hackolade: NoSQL and mixed estates (vendor claim) | None first-party |
| Transactional database | 02, 03, 04 | PostgreSQL, or SQL Server / Azure SQL in Microsoft shops | The client's engine | PostgreSQL is the most used (55.6%) and most admired (65.5%) database in Stack Overflow 2025, and has led admiration since 2023 <sup>[44](#source-44)</sup>. SQL Server is used by 30.1% and ranks third on DB-Engines (May 2025 edition) <sup>[46](#source-46)</sup>. Popularity indexes measure mentions, not installations. | Oracle: the client's estate and administrators are Oracle (first on DB-Engines; 10.6% developer use); Distributed SQL (CockroachDB, Spanner, Aurora): multi-region writes at very high scale; check licences (CockroachDB retired its free Core edition in November 2024); Document or key-value (MongoDB, DynamoDB, Cosmos DB): flexible schemas or millisecond key lookups at scale | SQL Server, Azure SQL, Azure Database for PostgreSQL, Cosmos DB |
| Analytics platform | 02 | Follow the client's estate; for a greenfield enterprise, Snowflake or Databricks | SQL Server or PostgreSQL with a Kimball star schema | Snowflake and Databricks are the highest-ranked analytics platforms on DB-Engines (May 2025) <sup>[46](#source-46)</sup>. No independent usage survey compares them. For modest data volumes a star schema on one server is enough <sup>[7](#source-7)</sup>. | Microsoft Fabric: Microsoft 365 and Power BI clients; Microsoft reported over 40,000 paid customers on 29 July 2026 (vendor claim) <sup>[47](#source-47)</sup>; Google BigQuery: Google Cloud clients; Amazon Redshift: data already in Amazon S3 | Fabric |
| Ingestion | 04, 05 | Fivetran (managed), or Fabric / Azure Data Factory | Python loader or SQL scripts, run by a scheduler | Managed connectors cost the least engineering effort for many software-as-a-service sources. Fivetran and dbt Labs completed their merger on 1 June 2026 <sup>[63](#source-63)</sup>, so watch pricing and licences. | Airbyte: open source or self-hosted connectors (judgement); Fabric Data Factory: new Microsoft builds; Microsoft calls it the next generation and does not backport new features to Azure Data Factory <sup>[51](#source-51)</sup>; Azure Data Factory: existing investment, SSIS packages, or private networking that Fabric still lacks <sup>[51](#source-51)</sup> | Data Factory |
| Transformation | 04 | dbt | SQL views and procedures under Flyway | dbt is the de facto SQL transformation framework with tests and lineage built in. On SQL Server, though, the dbt adapter is community-maintained and marked "Not Supported" by dbt; Microsoft's supported adapter covers Fabric Data Warehouse only <sup>[50](#source-50), [166](#source-166)</sup>. A SQL-in-Flyway approach avoids that risk. | dbt on Fabric, Snowflake, Databricks or PostgreSQL: supported adapters; SQL database projects (state-based): Microsoft-only teams <sup>[67](#source-67)</sup> | dbt-fabric adapter |
| Orchestration | 04 | Apache Airflow | Windows Task Scheduler, cron or a GitHub Actions schedule | The open-source standard; Airflow 3.0 (22 April 2025) added versioned workflows and event-driven assets <sup>[66](#source-66)</sup>. | Dagster: asset-centred platforms with strong lineage (judgement); Data Factory pipelines: Microsoft estate | Data Factory pipelines |
| Schema migrations | 04 | Flyway or Liquibase; SQL database projects in Microsoft shops | Flyway Community | Plain SQL migrations, numbered and checksummed. Note: undo migrations, drift detection and state-based deployment are Flyway Enterprise features, not Community <sup>[49](#source-49)</sup>. | Liquibase: changelogs with rollback; Community 5.0 moved to the Functional Source License in September 2025, so check it for products you sell <sup>[56](#source-56)</sup>; SQL database projects (SqlPackage): a declarative, state-based model, Microsoft's recommended format <sup>[67](#source-67)</sup>; Atlas: declarative schema with migration linting (judgement) | SQL database projects |
| SQL editor | 04 | VS Code with the MSSQL extension; SQL Server Management Studio for administration | Same | Azure Data Studio was retired on 28 February 2026 and gets no security fixes <sup>[52](#source-52)</sup>. | DBeaver or DataGrip: multi-engine work (judgement) | VS Code, SSMS |
| Source control and CI/CD | 03A, 04, 07 | GitHub with GitHub Actions | GitHub with GitHub Actions | GitHub is used by 81.1% of Stack Overflow 2025 respondents and is the most desired tool (59.3%) <sup>[44](#source-44)</sup>. It runs the playbook's tests on every push <sup>[1](#source-1)</sup>. | Azure DevOps: the client has standardised on it (16.6% use); GitLab: self-managed single application, common in European public sector (35.6% use) <sup>[44](#source-44)</sup> | GitHub and Azure DevOps are both Microsoft |
| Infrastructure as code | 02, 07 | Terraform or OpenTofu; Bicep if Azure only | Docker Compose; Bicep when handing over to an Azure client | Multi-cloud and the most common infrastructure-as-code tool among professionals (Terraform 18.7%, 2025) <sup>[44](#source-44)</sup>. Terraform moved to the restrictive Business Source License on 10 August 2023 <sup>[53](#source-53)</sup>; OpenTofu is the open "drop-in replacement" <sup>[54](#source-54)</sup>. | Bicep: Azure-only work, no state file to manage <sup>[55](#source-55)</sup>; Pulumi: teams who want general-purpose languages (judgement) | Bicep |
| Containers | 04, 07 | Docker; Kubernetes for many services at scale | Docker Compose | Docker is used by 71.1%, the biggest one-year rise of any technology surveyed (17 points, 2024 to 2025) <sup>[44](#source-44)</sup>. 82% of container users run Kubernetes in production (CNCF, January 2026) <sup>[64](#source-64)</sup>. | Azure Container Apps: managed containers on Azure without running Kubernetes (judgement) | Azure Container Apps, AKS |
| Unit and integration tests | 04, 06 | tSQLt (SQL Server), pgTAP (PostgreSQL), pytest (Python) | tSQLt or pytest, run by continuous integration | tSQLt runs each test in a transaction and can fake tables and spy on procedures <sup>[58](#source-58)</sup>. Static checks catch a slice of bugs, not most: type checkers would have caught about 15% of sampled public JavaScript bugs <sup>[76](#source-76)</sup>. | pytest calling the database: tests spanning Python loaders and SQL (judgement) | None needed |
| Data quality tests | 04, 05, 06 | dbt tests where dbt is used | SQL invariant checks on every load, results kept as audit evidence | dbt ships four generic tests: unique, not_null, accepted_values and relationships <sup>[80](#source-80)</sup>. Checks that block bad loads are cheaper than finding wrong figures after publication. | Great Expectations (GX Core): Python pipelines without dbt (judgement); Soda: checks in YAML with monitoring (judgement) | Purview data quality (not researched) |
| Web end-to-end tests | 06 | Playwright | A few Playwright smoke tests on the dashboards | One runner for Chromium, WebKit and Firefox, in JavaScript, TypeScript, Python, Java and .NET, with a GitHub Actions template <sup>[59](#source-59)</sup>. | Cypress: front-end teams already invested in it (judgement); Selenium: legacy suites and the widest language support (judgement) | Playwright is Microsoft-maintained |
| Performance and load tests | 06 | Grafana k6 | A k6 smoke test in continuous integration | Open source, scripts in JavaScript, covers smoke, average-load, stress, soak, spike and breakpoint tests, and pairs with Grafana <sup>[60](#source-60)</sup>. | Apache JMeter: existing suites or non-HTTP protocols (judgement); Azure Load Testing: managed runs on Azure; supports JMeter and Locust scripts | Azure Load Testing |
| Security scanning | 06 | GitHub Code Security and Secret Protection | Dependabot plus a secrets scan before commit | Since 1 April 2025 GitHub sells Secret Protection (US$19 per active committer a month) and Code Security (US$30), and both can be bought on the Team plan <sup>[61](#source-61)</sup>. | Snyk: repositories outside GitHub (judgement); OWASP ZAP: free dynamic scans of a running web app (judgement); Penetration test: when the contract or ISO 27001 scope requires it | GitHub Advanced Security, Defender for Cloud |
| Test management *(judgement)* | 06 | Xray in Jira | Tests in code are the test plan | Keeps manual acceptance scripts traceable to stories. No survey with a method exists for test management tools. | Azure Test Plans: Azure DevOps shops; TestRail: tool-independent test cases | Azure Test Plans |
| Web front end | 04 | React with Next.js | No custom front end: use the dashboard tool | React is the most used web framework after Node.js (44.7%); Next.js 20.8% (Stack Overflow 2025) <sup>[44](#source-44)</sup>. | Angular: large teams wanting an opinionated framework (18.2%); ASP.NET Core with Blazor: .NET teams; Power Apps: internal low-code forms in Microsoft 365 (judgement) | Blazor, Power Apps |
| Dashboards and BI | 04, 10 | Power BI in Microsoft-estate enterprises | Grafana | Power BI is a Gartner leader for the eighteenth year (vendor claim) <sup>[169](#source-169)</sup> and finance teams know it. Grafana is free self-hosted and strong for time series; protect it with a read-only database user because Grafana does not check query safety <sup>[8](#source-8)</sup>. | Tableau: visual exploration by analysts (judgement); Looker: Google Cloud with a governed semantic model (judgement); Apache Superset: open source, self-hosted (judgement) | Power BI |
| Monitoring and observability | 08, 10 | Grafana stack or Datadog, built on OpenTelemetry | Grafana alerts plus data checks on every load | OpenTelemetry is the open standard for traces, metrics and logs <sup>[95](#source-95)</sup>. In a vendor-run survey of 1,363 practitioners, cost was the top selection criterion (65%) <sup>[168](#source-168)</sup>. | Azure Monitor: workloads on Azure (judgement); Sentry: application errors and crashes, for example the mobile app (judgement) | Azure Monitor |
| On-call and alerting *(judgement)* | 08 | PagerDuty | Phone alerts from Grafana during agreed hours | Mature escalation and rota features. Do not start new work on Opsgenie: new sales stopped on 4 June 2025 and support ends on 5 April 2027 <sup>[65](#source-65)</sup>. | Jira Service Management: Atlassian shops | None first-party |
| Hypercare and support tickets *(judgement)* | 08, 09 | The client's service desk: ServiceNow in large enterprises, Jira Service Management in Atlassian shops | GitHub Issues with a hypercare label and agreed response times | Hypercare issues must land where the support team will own them after handover, so use the client's desk where possible. | A shared issue list: when the client has no desk | None (Dynamics 365 is not the usual pick) |
| AI coding assistants | 03A, 04 | GitHub Copilot under enterprise licensing, with an agent | Claude Code with locked tests and hooks | 84% of developers use or plan to use AI tools, yet 46% distrust their accuracy (Stack Overflow 2025) <sup>[45](#source-45)</sup>. DORA 2025 found AI raises throughput but has a negative relationship with delivery stability <sup>[22](#source-22)</sup>. Use it with locked tests and independent review. | Cursor: an AI-first editor (judgement) | GitHub Copilot |
| Agent policy and guardrails | 03A, 04 | Managed settings pushed centrally, with protected branches and code owners | Project settings, a hook before each tool call, a repository checker and a pre-commit check, owned by one guardrails agent | Managed settings sit above every other level: "Nothing in your own settings files or `--settings` overrides a managed key" <sup>[181](#source-181)</sup>. Lists merge, so a developer can add to a managed deny list but not remove from it <sup>[182](#source-182)</sup>. Permission rules and a sandbox cover different layers: if the shell is allowed, a command can still reach an address that a web rule denies <sup>[182](#source-182)</sup>. | GitHub Copilot cloud agent: organisation owners enable it and choose its repositories <sup>[183](#source-183)</sup>; it pushes to a single branch and "cannot approve or merge a pull request" <sup>[179](#source-179)</sup> | GitHub Copilot policies and branch protection |
| Workflow automation *(judgement)* | 09 | Power Automate in Microsoft 365 clients | Scripts plus a scheduler | Business-owned flows stay inside the client's licences and support. | n8n: self-hosted automations; its licence allows use only for your own internal business or non-commercial purposes, so do not resell it inside a product <sup>[57](#source-57)</sup> | Power Automate |

### Changes since 2023 that affect tool choice

| Date | Change | What to do |
| --- | --- | --- |
| 10 Aug 2023 | Terraform moved to the Business Source License <sup>[53](#source-53)</sup> | Consider OpenTofu for open licensing |
| 1 Apr 2025 | GitHub security split into Secret Protection and Code Security, sold on the Team plan <sup>[61](#source-61)</sup> | Scanning is affordable for small teams |
| 22 Apr 2025 | Apache Airflow 3.0 <sup>[66](#source-66)</sup> | Versioned workflows |
| 4 Jun 2025 | Opsgenie end of sale (support ends 5 Apr 2027) <sup>[65](#source-65)</sup> | Pick another on-call tool |
| 1 Aug 2025 | Project for the web retired into Planner <sup>[68](#source-68)</sup> | Use Planner |
| Sep 2025 | Liquibase Community moved to the Functional Source License <sup>[56](#source-56)</sup> | Check the licence before reselling |
| 28 Feb 2026 | Azure Data Studio retired <sup>[52](#source-52)</sup> | Use VS Code with the MSSQL extension |
| 30 Mar 2026 | Atlassian Data Center closed to new customers (read-only 28 Mar 2029) <sup>[48](#source-48)</sup> | Jira and Confluence are cloud-only for new clients |
| 1 Jun 2026 | Fivetran and dbt Labs merger completed <sup>[63](#source-63)</sup> | Watch dbt Core licensing and pricing |
| 30 Sep 2027 | Firebase Test Lab shuts down <sup>[150](#source-150)</sup> | Do not start new mobile device testing on it |

## Enterprise scale

<div>
<h3>Designing for no bugs, scale, low latency, usability and easy integration</h3>
<p>No system is bug free. Google's site reliability engineering book says "100% is probably never the right reliability target" <sup><a href="#source-69">69</a></sup>. The enterprise aim is a low change failure rate, fast recovery, and targets you measure. Each section below gives the design rule, the evidence, and the lean version for a small product.</p>
</div>
<div>
<h4>1. Quality and correctness</h4>
<p><b>A myth to drop:</b> the rule that a defect costs "100 times more" to fix later. Menzies and colleagues studied 171 projects (2006 to 2014) and found "no evidence for the delayed issue effect" <sup><a href="#source-74">74</a></sup>. Argue for early checks on faster, cheaper feedback instead.</p>
<div><table><thead><tr><th>Practice</th><th>Evidence</th><th>Design rule</th></tr></thead><tbody>
<tr><td><b>Constraints in the database</b></td><td>Data types are "too coarse"; primary key, foreign key, unique, check and not-null constraints reject any violating write <sup><a href="#source-78">78</a></sup>.</td><td>Integrity lives in the database, not only in loaders or tests.</td></tr>
<tr><td><b>Code review</b></td><td>Components with low review coverage had up to 2 more post-release defects; lax participation up to 5 more (McIntosh and colleagues, 2014) <sup><a href="#source-75">75</a></sup>.</td><td>A second reviewer on every change. Lean version: a read-only code-check agent plus the owner's review.</td></tr>
<tr><td><b>Static analysis and types</b></td><td>Type checkers would have caught about 15% of 400 sampled public JavaScript bugs <sup><a href="#source-76">76</a></sup>. Google found compile-time issues were judged real problems 74% of the time <sup><a href="#source-77">77</a></sup>.</td><td>SQL lint and type checks before commit and in continuous integration. Expect a slice of bugs, not most.</td></tr>
<tr><td><b>Automated data quality checks</b></td><td>dbt's generic tests cover unique, not-null, accepted values and relationships <sup><a href="#source-80">80</a></sup>.</td><td>Blocking checks on every load; keep the results as audit evidence.</td></tr>
<tr><td><b>Small batches and pipeline approval</b></td><td>DORA: "speed and stability are not tradeoffs" <sup><a href="#source-23">23</a></sup>. External change approval boards slow delivery and raise change failure rates; DORA recommends peer review recorded in the delivery platform <sup><a href="#source-24">24</a></sup>.</td><td>Change control is pipeline evidence (review, tests, approval, release tag), not a weekly board.</td></tr>
<tr><td><b>AI-written code</b></td><td>DORA 2024: AI adoption "negatively impacts software delivery stability and throughput" <sup><a href="#source-21">21</a></sup>; DORA 2025: AI is "an amplifier" <sup><a href="#source-22">22</a></sup>.</td><td>Locked tests written by someone (or an agent) other than the author; independent review.</td></tr>
</tbody></table></div>
</div>
<div>
<h4>2. Scalability: climb the ladder only as far as the load forces you</h4>
<div>
<div><div>1</div><div><b>Bigger server (vertical scaling).</b> If data and throughput fit one instance, this "preserves query simplicity and transactional integrity" <sup><a href="#source-81">81</a></sup>.</div></div>
<div><div>2</div><div><b>Indexes, materialised views, caching.</b> Indexes speed reads but each "adds overhead to data manipulation operations", so remove unused ones <sup><a href="#source-79">79</a></sup>. Indexed views suit aggregates over rarely changed data, like monthly sustainability facts <sup><a href="#source-85">85</a></sup>.</div></div>
<div><div>3</div><div><b>Read replicas.</b> Good for reporting load; lag is "typically a few seconds to minutes", sometimes hours <sup><a href="#source-84">84</a></sup>.</div></div>
<div><div>4</div><div><b>Partitioning inside one database.</b> Very large tables and time-based retention. Microsoft lists it as a reason not to shard yet <sup><a href="#source-81">81</a></sup>.</div></div>
<div><div>5</div><div><b>Sharding across databases.</b> Only when data or writes outgrow one instance. Cross-shard queries run at the speed of the slowest shard, and the shard key is effectively permanent. Do not shard when the main queries need joins or whole-dataset aggregations, which describes most analytics <sup><a href="#source-81">81</a></sup>.</div></div>
</div>
<div>
<div><h4>Separate transactions from analytics</h4><ul>
<li>Read replica for small reporting loads <sup><a href="#source-84">84</a></sup>.</li>
<li>A warehouse fed by extract and load or change data capture: the classic pattern of raw, staging, core and mart layers <sup><a href="#source-7">7</a>, <a href="#source-101">101</a></sup>.</li>
<li>Lakehouse: open storage with transactions and versioning, for very large or machine learning workloads. The paper is by Databricks founders, so read it as a design argument <sup><a href="#source-88">88</a></sup>.</li>
<li>SAP HANA runs both on "a single instance of the data" (vendor claim) <sup><a href="#source-119">119</a></sup>.</li></ul></div>
<div><h4>Consistency trade-offs</h4><ul>
<li>Brewer (2012): the "2 of 3" reading of CAP "was always misleading"; partitions are rare <sup><a href="#source-87">87</a></sup>.</li>
<li>Abadi's PACELC: during a partition trade availability against consistency; else trade latency against consistency <sup><a href="#source-86">86</a></sup>.</li>
<li>Disclosed figures (ESRS, finance) need consistent reads. A consumer feed can accept staleness.</li>
<li>Event-driven designs and CQRS "can introduce significant complexity" and suit complex domains only; use an outbox and idempotent consumers when you do <sup><a href="#source-82">82</a>, <a href="#source-100">100</a></sup>.</li></ul></div>
</div>
</div>
<div>
<h4>3. Latency: set targets first, then tune</h4>
<div>
<div>
<p>Service level indicator (SLI): a measured quantity. Service level objective (SLO): the target for it. Service level agreement (SLA): the contract with consequences <sup><a href="#source-70">70</a></sup>. Use percentiles, not averages: in Google's example typical requests took 50 ms but 5% were 20 times slower <sup><a href="#source-70">70</a></sup>. When the error budget is spent, "releases are temporarily halted" <sup><a href="#source-69">69</a></sup>.</p>
<div><table><thead><tr><th>SLO</th><th>Allowed downtime in 30 days</th></tr></thead><tbody>
<tr><td>99.9%</td><td>43,200 min × 0.001 = 43.2 min</td></tr>
<tr><td>99.95%</td><td>43,200 × 0.0005 = 21.6 min</td></tr>
<tr><td>99.99%</td><td>43,200 × 0.0001 = 4.32 min</td></tr>
</tbody></table></div>
<p>30 days × 24 × 60 = 43,200 minutes. Check: 21.6 × 2 = 43.2 and 4.32 × 10 = 43.2.</p>
</div>
<div>
<h4>Thresholds people feel</h4>
<ul><li>0.1 s feels instant, 1 s keeps the flow of thought, 10 s is the limit of attention (Nielsen, 1993) <sup><a href="#source-90">90</a></sup>.</li>
<li>Core Web Vitals "good" at the 75th percentile: Largest Contentful Paint within 2.5 s, Interaction to Next Paint 200 ms or less, Cumulative Layout Shift 0.1 or less <sup><a href="#source-89">89</a></sup>.</li>
<li>Proposal for a dashboard budget (derived from these, not a published standard): 75th percentile panel load under 2.5 s; 99th percentile filter query under 1 s.</li></ul>
<h4>Techniques</h4>
<ul><li>Read the query plan for the top queries before adding indexes <sup><a href="#source-79">79</a></sup>.</li>
<li>Connection pooling (PgBouncer) when many app servers connect; transaction pooling "breaks a few session-based features" <sup><a href="#source-92">92</a></sup>.</li>
<li>Cache-aside (for example Redis) gives no consistency guarantee and should not hold sensitive data in shared caches <sup><a href="#source-83">83</a></sup>. Fine for a consumer app; avoid for figures that must match the database.</li></ul>
</div>
</div>
</div>
<div>
<h4>4. Reliability and operations</h4>
<div>
<div><p>Recovery time objective (RTO): time to recover. Recovery point objective (RPO): data loss you can tolerate <sup><a href="#source-93">93</a></sup>.</p>
<div><table><thead><tr><th>Azure SQL Database option</th><th>RTO</th><th>RPO</th></tr></thead><tbody>
<tr><td>Zone-redundant high availability</td><td>Typically under 30 s</td><td>0</td></tr>
<tr><td>Failover groups or geo-replication</td><td>Typically under 60 s</td><td>0 or more</td></tr>
<tr><td>Geo-restore from backup</td><td>Minutes or hours</td><td>Minutes or hours</td></tr></tbody></table></div>
<p>Source: Microsoft Learn, 2 April 2026 <sup><a href="#source-93">93</a></sup>. AWS orders disaster recovery from cheapest to dearest: backup and restore, pilot light, warm standby, multi-site active/active <sup><a href="#source-94">94</a></sup>.</p></div>
<div><ul>
<li><b>Replication is not backup.</b> Even active/active may fall back on backups for corruption, "which usually results in a non-zero recovery point" <sup><a href="#source-94">94</a></sup>. Tested restores stay mandatory <sup><a href="#source-2">2</a></sup>.</li>
<li><b>Observe</b> traces, metrics and logs through OpenTelemetry <sup><a href="#source-95">95</a></sup>, plus data freshness, row counts and check results.</li>
<li><b>Incidents:</b> name an incident commander, operations lead and communications lead; "stop the bleeding, restore service, and preserve the evidence" <sup><a href="#source-72">72</a></sup>.</li>
<li><b>Blameless postmortems</b> on agreed triggers, including "any data loss" <sup><a href="#source-71">71</a></sup>.</li></ul></div>
</div>
</div>
<div>
<h4>5. Usability</h4>
<div>
<ul>
<li><b>Human-centred design</b> across the whole life cycle: ISO 9241-210:2019 <sup><a href="#source-97">97</a></sup>.</li>
<li><b>Accessibility:</b> WCAG 2.2 (current version 12 December 2024) added six criteria at level A or AA, including 2.4.11 Focus Not Obscured, 2.5.7 Dragging Movements, 2.5.8 Target Size (Minimum), 3.2.6 Consistent Help, 3.3.7 Redundant Entry and 3.3.8 Accessible Authentication <sup><a href="#source-96">96</a></sup>.</li>
<li><b>Design systems:</b> one set of reusable, accessible components and charts per organisation, as the GOV.UK Design System does <sup><a href="#source-98">98</a></sup>.</li></ul>
<div><p><b>Why five users per round.</b> Nielsen's formula: problems found = N(1 - (1 - L)<sup>n</sup>), with L about 31% <sup><a href="#source-91">91</a></sup>.</p>
<p>1 - 0.31 = 0.69 · 0.69<sup>5</sup> = 0.156 · 1 - 0.156 = 0.84</p>
<p>About 84% of problems per round of 5 (Nielsen rounds to 85%). Three rounds of 5 cost the same as one study of 15 and catch more, because you fix between rounds. This matches the playbook's 3 to 5 testers per role in two rounds <sup><a href="#source-1">1</a></sup>. L varies by product, so treat it as a guide.</p></div>
</div>
</div>
<div>
<h4>6. Integration: easy to connect to other systems</h4>
<div><table><thead><tr><th>Style</th><th>Best for</th><th>Standard</th></tr></thead><tbody>
<tr><td><b>REST described with OpenAPI</b></td><td>Default for enterprise and partner access; a machine-readable contract</td><td>OpenAPI 3.2.1, 10 Sep 2026 <sup><a href="#source-99">99</a></sup></td></tr>
<tr><td><b>GraphQL</b></td><td>Front ends needing flexible queries over many entities</td><td>September 2025 edition</td></tr>
<tr><td><b>gRPC</b></td><td>Low-latency internal service calls</td><td>Protocol Buffers</td></tr>
<tr><td><b>Event streaming (Kafka)</b></td><td>Many consumers of the same business events; order kept per partition <sup><a href="#source-100">100</a></sup></td><td>Kafka 4.3</td></tr>
<tr><td><b>Change data capture (Debezium)</b></td><td>Getting changes out of a transactional database without touching the application <sup><a href="#source-101">101</a></sup></td><td>Debezium 3.7</td></tr>
<tr><td><b>Views or files as the interface</b></td><td>Small products: <span>shared</span> contract views, with Markdown contracts that map to the Open Data Contract Standard <sup><a href="#source-4">4</a>, <a href="#source-102">102</a></sup></td><td>ODCS v3.2.0</td></tr>
</tbody></table></div>
<ul>
<li><b>Integration platforms:</b> Microsoft Azure Integration Services, SAP Integration Suite and Boomi all claim leader status in Gartner's 2025 iPaaS quadrant (vendor claims) <sup><a href="#source-125">125</a>, <a href="#source-124">124</a>, <a href="#source-163">163</a></sup>.</li>
<li><b>Master data:</b> sites, legal entities and cost centres should come from the system of record, not be re-keyed.</li>
<li><b>Catalogues and lineage:</b> Microsoft Purview (Data Map and Unified Catalog) <sup><a href="#source-103">103</a></sup> or Databricks Unity Catalog, which records lineage "from source data through to models, services, and dashboards" <sup><a href="#source-104">104</a></sup>. At enterprise scale the machine-readable contract earns its keep because catalogues and pipelines can read it.</li>
</ul>
</div>
<div>
<h4>7. Security controls that change the design</h4>
<p>ISO/IEC 27001:2022 (edition 3, with Amendment 1:2024) has 93 Annex A controls in four themes <sup><a href="#source-105">105</a>, <a href="#source-106">106</a></sup>. These are the ones that change a data product's design. Control names come from a consultancy listing because the standard is paid.</p>
<div><table><thead><tr><th>Control</th><th>What it changes</th></tr></thead><tbody>
<tr><td>8.3, 8.5</td><td>Role-based grants, single sign-on, no shared accounts; deploy, load and read principals kept separate <sup><a href="#source-2">2</a></sup></td></tr>
<tr><td>8.10</td><td>Retention rules and deletion jobs per table, reaching backups within a stated period</td></tr>
<tr><td>8.11</td><td>Masked or pseudonymised columns outside production</td></tr>
<tr><td>8.12</td><td>Block bulk export paths; keep data out of logs, prompts and shared caches</td></tr>
<tr><td>8.13, 8.14</td><td>Tested restores; availability tier chosen against RPO and RTO</td></tr>
<tr><td>8.15, 8.16</td><td>Audit tables and database audit; tamper evidence for assured figures</td></tr>
<tr><td>8.24</td><td>Encryption at rest and in transit. Transparent data encryption is on by default for new Azure SQL databases, but does not protect data in use <sup><a href="#source-109">109</a></sup></td></tr>
<tr><td>8.25 to 8.29</td><td>Threat model at the design gate; injection and secret scanning in continuous integration; security test before release</td></tr>
<tr><td>8.31, 8.33</td><td>Separate development, test and production with separate credentials; synthetic or pseudonymised test data <sup><a href="#source-1">1</a></sup></td></tr>
<tr><td>8.32</td><td>Change management evidenced by the pipeline <sup><a href="#source-24">24</a></sup></td></tr>
</tbody></table></div>
<div>
<p><b>SOC 2</b> (System and Organization Controls 2) reports against the Trust Services Criteria: security, availability, processing integrity, confidentiality and privacy <sup><a href="#source-107">107</a></sup>. Type 1 looks at design at a point in time; Type 2 examines a run window, a rolling 12 months in Microsoft's case <sup><a href="#source-108">108</a></sup>. Processing integrity is the criterion closest to a reporting product; its detailed definition was not on the pages read.</p>
<p><b>Worth knowing:</b> SQL Server and Azure SQL ledger tables hash every transaction into SHA-256 Merkle trees; digests can sit in immutable storage so auditors can check nothing changed, even by administrators. Append-only ledger tables block updates and deletes <sup><a href="#source-110">110</a></sup>. A strong fit for an assured ESRS figure store.</p>
</div>
</div>
<div>
<h4>8. SAP and other large enterprise systems</h4>
<div>
<div><h4>Why enterprises run them</h4><ul>
<li>Integrated processes on one data copy: SAP HANA runs transactions and analytics together (vendor claim) <sup><a href="#source-119">119</a></sup>.</li>
<li>A long support horizon: S/4HANA is maintained to 2040 <sup><a href="#source-111">111</a></sup>.</li>
<li>Standard processes: SAP says fit-to-standard "will minimize delivery risk" (vendor claim) <sup><a href="#source-9">9</a></sup>.</li>
<li>Other systems in the same role: Oracle Fusion and Microsoft Dynamics 365 (ERP), Workday (people and finance), Salesforce (customer relationship management, 20.0% share in 2025 per an IDC excerpt Salesforce published) <sup><a href="#source-123">123</a></sup>, ServiceNow (IT service management).</li></ul></div>
<div><h4>The drawbacks</h4><ul>
<li>Gartner forecasts that by 2027 more than 70% of recent ERP initiatives will not fully meet their original business case. It is a forecast, not a measured rate <sup><a href="#source-122">122</a></sup>.</li>
<li>Late movers pay more: extended maintenance for SAP ECC costs 2 percentage points more <sup><a href="#source-111">111</a></sup>.</li>
<li>Customisation debt: SAP's own clean core levels rate direct use of internal objects as higher upgrade risk <sup><a href="#source-113">113</a></sup>.</li>
<li>Data access lock-in (next table).</li>
<li>Market size depends on definition: US$66 billion for 2024 (Gartner) against US$131.6 billion (Apps Run The World). Do not mix shares from one with sizes from the other <sup><a href="#source-120">120</a>, <a href="#source-121">121</a></sup>.</li></ul></div>
</div>
<h4>SAP timeline</h4>
<div><table><thead><tr><th>Date</th><th>Event</th></tr></thead><tbody>
<tr><td>End 2027</td><td>Mainstream maintenance ends for SAP ECC 6.0 <sup><a href="#source-111">111</a></sup></td></tr>
<tr><td>2028 to 2030</td><td>Optional extended maintenance at 2 extra percentage points <sup><a href="#source-111">111</a></sup></td></tr>
<tr><td>2031 to 2033</td><td>"SAP ERP, private edition, transition option" tied to RISE with SAP and HANA; details from secondary sources only <sup><a href="#source-112">112</a>, <a href="#source-167">167</a></sup></td></tr>
<tr><td>To 2040</td><td>S/4HANA maintenance commitment <sup><a href="#source-111">111</a></sup></td></tr></tbody></table></div>
<h4>How data gets out of SAP for analytics</h4>
<div><table><thead><tr><th>Route</th><th>Status</th></tr></thead><tbody>
<tr><td><b>Released CDS views exposed as OData APIs</b></td><td>Recommended for customer and third-party apps, per Microsoft's reading of SAP's note <sup><a href="#source-117">117</a></sup>. Matches clean core level A <sup><a href="#source-113">113</a></sup>.</td></tr>
<tr><td><b>Third-party tools using ODP over RFC</b></td><td>SAP Note 3255746 says these modules are for SAP's internal use; customers and third parties may no longer use them. Vendors report SAP patches of 9 June 2026 that block such calls, with a temporary rollback ending December 2026 <sup><a href="#source-116">116</a></sup>. The note needs an SAP log-in, so confirm with the client's SAP account team.</td></tr>
<tr><td><b>SAP Datasphere replication flows</b></td><td>The route SAP points to. Sending data to non-SAP targets (Azure Data Lake, BigQuery, Kafka and others) needs paid premium outbound integration, sized in 20 GB blocks <sup><a href="#source-115">115</a></sup>.</td></tr>
<tr><td><b>Microsoft Fabric mirroring for SAP</b></td><td>Runs through a Datasphere replication flow, so the premium outbound cost applies <sup><a href="#source-118">118</a></sup>.</td></tr>
<tr><td><b>SAP Business Data Cloud</b></td><td>Announced 13 February 2025: SAP-managed data products shared into an embedded Databricks (vendor claim) <sup><a href="#source-114">114</a></sup>.</td></tr></tbody></table></div>
<p>Sizing example (illustrative): 500 GB initial load plus 20 GB a month for 12 months = 500 + 240 = 740 GB, so 740 ÷ 20 = 37 blocks of premium outbound integration in year one. Prices were not researched, and whether blocks are counted per month or per period should be confirmed with SAP before quoting.</p>
<p><b>Hypercare in SAP programmes.</b> SAP defines it ("all project consultants perform support related tasks") but gives no length <sup><a href="#source-9">9</a></sup>. Practitioners say "a few weeks" <sup><a href="#source-164">164</a></sup>. Tie the end to criteria such as the first period-end close completing cleanly.</p>
</div>
<div>
<h4>9. The enterprise team version against the lean version</h4>
<div><table><thead><tr><th>Concern</th><th>Enterprise team</th><th>Lean solo</th></tr></thead><tbody>
<tr><td><b>Correctness</b></td><td>Constraints, second-engineer review, SQL lint, data tests, contract tests, separate QA</td><td>Same constraints and tests; code-check agent plus owner review; locked tests</td></tr>
<tr><td><b>Scale</b></td><td>Replicas, partitioning, lakehouse or Fabric, Kafka where events exist</td><td>One SQL Server or PostgreSQL instance with indexed views on marts</td></tr>
<tr><td><b>Latency</b></td><td>SLOs on 95th and 99th percentiles, error budgets, load tests in the pipeline</td><td>Two numbers (panel load and query time) and a k6 smoke test</td></tr>
<tr><td><b>Reliability</b></td><td>Zone redundancy, geo-replication, on-call rota, incident roles, postmortems</td><td>Client-owned hosting, tested restore, runbook, a postmortem note for any wrong published figure</td></tr>
<tr><td><b>Usability</b></td><td>Design system, WCAG 2.2 AA audit, research team</td><td>Dashboard conventions, contrast and target size checks, 5 users per role per round</td></tr>
<tr><td><b>Integration</b></td><td>Integration platform, API management, catalogue, master data management, YAML contracts</td><td>Views or files as the interface, Markdown contracts, master data from the client's ERP extract</td></tr>
<tr><td><b>Security</b></td><td>ISO 27001 management system, SOC 2 Type 2, security monitoring, key vault</td><td>Least-privilege logins, encrypted backups, audit columns, ledger tables for assured figures, no personal data outside the client</td></tr>
<tr><td><b>SAP source</b></td><td>Datasphere or Business Data Cloud, with premium outbound</td><td>A client-run export of released CDS or OData extracts handed to you as files</td></tr>
</tbody></table></div>
</div>

## Worked examples

The same trunk line, run three ways: a lean solo product, an enterprise programme on SAP, and a consumer app at very high scale. Each step names its station on the map.

### Council Reporting Platform

*Lean solo. A solo build, handed over to council IT.*

**The context**

- **What it is:** A SQL Server data model with Grafana dashboards: a base reporting pack plus optional add-on modules, each a schema with its own Flyway migrations and version, one database per council <sup>[4](#source-4)</sup>.
- **Ownership:** A one-off build that the council owns <sup>[4](#source-4)</sup>.
- **Council IT rules:** NSW councils are asked to reach at least Essential Eight Maturity Level 1 and to weigh data hosting location in contracts <sup>[137](#source-137)</sup>. In NSW's mapping, Level 1 means tested restores, backups ordinary accounts cannot delete, critical patches within 48 hours and others within 2 weeks, separate admin accounts and multi-factor authentication for online services holding sensitive data <sup>[138](#source-138)</sup>. Victorian councils sit outside the state's protective data security rules but must meet Information Privacy Principles 4 (security) and 9 (data leaving Victoria) <sup>[139](#source-139)</sup>.
- **Edition limits:** SQL Server 2025 Express caps a database at 50 GB and has no SQL Server Agent, so schedule loads and backups with Windows Task Scheduler <sup>[140](#source-140)</sup>.
- **Unknown:** No survey with a method shows what Australian councils typically run (Microsoft 365, Azure, on-premises SQL Server). Ask at discovery.

**Steps**

1. **Pitch and frame the engagement** (station 00, Business case). One-page brief with hypotheses, kill criteria, size band price and statement of work. Send a council IT questionnaire before the first workshop: Essential Eight level, allowed software and scripts, hosting (on-premises or Azure), backup target, scheduler, remote access with multi-factor authentication, SQL Server edition.
   - Tools: PowerPoint or PDF from your Word source; Teams as a guest
   - Done when: Sponsor signs the statement of work
2. **Data workshops, fit-to-standard** (station 01, Discovery). Demo the base pack and collect only the deltas. Agree the metric dictionary and the success measure. Write the transition requirements: which years of history to load, from which files, and any parallel run against the council's current spreadsheets.
   - Tools: Miro or the council's whiteboard; Markdown specs
   - Done when: G1: signed metric dictionary, success measure, kill criteria
3. **Design the build for this council** (station 02, Architecture). Choose modules (the base pack plus any add-ons) and hosting. Record decisions as architecture decision records. Set measurable non-functional targets, for example 75th percentile panel load under 2.5 s. Plan four environments, with production owned by the council.
   - Tools: Mermaid C4 diagrams; decision records in git
   - Done when: Client IT confirms hosting and allowed software
4. **Confirm the model and dictionary** (station 03, Modelling). Reuse the conformed dimensions and the shared contract views; add council-specific attributes; agree wireframes in Grafana. Every figure must link to a source; the install stops if one does not <sup>[4](#source-4)</sup>.
   - Tools: SQL in git; Grafana wireframes
   - Done when: G2: wireframes and data dictionary approved
5. **Set up the agent team and its guardrails** (station 03A, Agent team). One build agent, a separate test session, a code-check agent and a guardrails agent, each with one job and a list of what it may write. A short rule file with a check for every rule, a hook, and permission rules that deny secrets and any folder where council data could appear. A fresh read-only chat tests the guardrails before the first slice <sup>[192](#source-192)</sup>.
   - Tools: Claude Code project settings, a hook and a checker
   - Done when: GA: guardrails tested and frozen; roster approved
6. **Walking skeleton, then slices** (station 04, Build). Trace one number from the council's own file to one panel in the test environment (G3). Then build slices, for example Scope 2 electricity by building, through the slice loop with fortnightly demos.
   - Tools: Flyway, tSQLt or pytest, GitHub Actions, Grafana
   - Done when: G3, then G4 per slice
7. **Load history and rehearse the cutover** (station 05, Migration). Load the agreed history; reconcile row counts and totals to the council's own figures; write the cutover runbook. The clean-room rebuild from the release bundle is the rehearsal.
   - Tools: Python loader, SQL invariant checks
   - Done when: Council data owner signs the reconciliation
8. **Harden and assure** (station 06, Testing). Restore test, read-only dashboard login check, a security checklist mapped to the council's Essential Eight items, two usability rounds with 3 to 5 council users per role, a k6 smoke test.
   - Tools: Restore script, k6, Dependabot
   - Done when: G5: assurance, usability and security green
9. **Release and install** (station 07, Go-live). Council IT installs from the bundle and rebuilds from an empty database. Include a software bill of materials with versions and hashes, because Essential Eight application control means council IT must allow-list what runs. Do not pin an old Grafana: the council patches within 2 weeks.
   - Tools: Release bundle zip with checksums
   - Done when: Go/no-go checklist signed
10. **Hypercare (proposed 4 to 6 weeks)** (station 08, Hypercare). Supervise the first council-run data load; weekly check-in; defect log; council IT runs one restore. You work only through the council's own remote access with multi-factor authentication and a time-limited account <sup>[137](#source-137)</sup>.
   - Tools: Issue list with a hypercare label; Grafana alerts
   - Exit criteria: One clean council-run load, one council-run restore, zero open high-severity defects
11. **Handover** (station 09, Handover). IT handbook with patching, backup, restore with measured restore time, and credential rotation. Revoke your access. Offer an annual update service, or close.
   - Tools: Handover pack (Word and PDF)
   - Done when: G6: client rebuilds from the package and signs off
12. **Operate and improve** (station 10, Improve). Quarterly review against the success measure and kill criteria; annual reference data updates.
   - Tools: A quarterly review
   - Done when: Persevere, change or stop

> Hypercare length here is a proposal; no source sets one.

**Key decisions**

- **Tenancy:** One database per council, one Grafana organisation per council with a read-only user
- **Security:** Separate deploy, loader and reader principals; council IT holds deploy credentials after handover
- **Backups:** Weekly, encrypted, to a target ordinary accounts cannot delete, with a scripted restore test
- **Azure option:** Azure SQL or SQL Server on a virtual machine with Azure Managed Grafana Standard; the Essential tier is being retired by 31 March 2027, and the overview page does not list SQL Server as a data source, so check before quoting <sup>[141](#source-141)</sup>

### Enterprise ESRS platform fed from SAP

*Enterprise team. A large European energy company. Enterprise team, with a lean variant for a solo contractor.*

**The context**

- **Rules in force:** Omnibus I, Directive (EU) 2026/470, in force 18 March 2026 <sup>[126](#source-126)</sup>. Scope is now EU companies with more than EUR 450 million net turnover and more than 1,000 employees; assurance stays at limited level <sup>[127](#source-127)</sup>.
- **Revised ESRS:** Adopted 3 July 2026 and published 21 September 2026 as Delegated Regulation (EU) 2026/1563; they cut mandatory datapoints by over 60% and apply from financial year 2027, with early use allowed for 2026 <sup>[128](#source-128), [129](#source-129)</sup>. Both dates come from secondary sources.
- **Digital tagging:** Not mandatory until the Commission adopts the XBRL taxonomy in the ESEF technical standards <sup>[130](#source-130)</sup>. EFRAG's consultation on the revised taxonomy closes 11 November 2026 <sup>[131](#source-131)</sup>.
- **Assurance:** ISSA 5000 applies to periods beginning on or after 15 December 2026 <sup>[132](#source-132)</sup>.
- **SAP data:** Plan on sanctioned routes only: Datasphere replication flows or Business Data Cloud over released views. Third-party ODP over RFC connectors are a risk under SAP Note 3255746 <sup>[116](#source-116), [115](#source-115)</sup>.
- **Scale of the report:** EFRAG's 2026 review of 905 first-wave statements: E1 Climate change material for 99%; energy companies wrote the longest reports among non-financial companies, 116 pages <sup>[133](#source-133)</sup>.

**Steps**

1. **Mobilise and decide scope (Oct 2026)** (station 00, Business case). Steering committee chaired by the chief financial officer or chief accounting officer. Decide whether to keep the 2023 ESRS for FY2026 or adopt the revised set early. Budget includes Datasphere premium outbound if data leaves SAP.
   - Tools: PowerPoint business case; Jira and Confluence
   - Done when: Steering committee approves scope and budget
2. **Discovery (Oct to Dec 2026)** (station 01, Discovery). Gap-assess the datapoint catalogue against Delegated Regulation 2026/1563; refresh the double materiality assessment; name a data owner per topical standard; inventory sources (S/4HANA finance and plant maintenance, SuccessFactors, environment health and safety systems, plant historians, procurement, workbooks); meet the assurer early.
   - Tools: Miro workshops; Jira; Confluence
   - Done when: Catalogue and owners approved
3. **Architecture** (station 02, Architecture). Pick the sanctioned SAP route and the target platform that matches the estate (Fabric, Databricks or Snowflake). Choose a disclosure tool that can produce inline XBRL when tagging becomes mandatory. Design internal controls on COSO's guidance for sustainability reporting <sup>[134](#source-134)</sup>. Consider ledger tables for tamper evidence <sup>[110](#source-110)</sup>.
   - Tools: C4 in Structurizr; architecture review board
   - Done when: Architecture review passed
4. **Data model** (station 03, Modelling). A datapoint catalogue table versioned for both ESRS sets, a long-tail typed fact table plus heavy fact tables for energy, emissions and workforce, type 2 history on reporting dimensions, staging with "as submitted" rows <sup>[3](#source-3)</sup>. Add a taxonomy element identifier column now. Use a Data Vault integration layer only if source count and change rate justify it.
   - Tools: erwin or ER/Studio; dbt on the chosen platform
   - Done when: Data stewards approve the dictionary
5. **Approve the agents and set central policy** (station 03A, Agent team). Run the risk analysis that ANSSI and BSI ask for before AI tools are introduced, and use company accounts <sup>[175](#source-175)</sup>. Push permission rules centrally as managed settings <sup>[181](#source-181)</sup>, give each agent its own tracked identity with least-privilege access <sup>[176](#source-176)</sup>, and protect the main branch with code-owner review <sup>[184](#source-184)</sup>. Agents work in development only, never on production data or secrets <sup>[173](#source-173)</sup>.
   - Tools: Managed settings; branch protection; the organisation's identity system
   - Done when: GA: risk analysis done; agent roster and limits approved
6. **Walking skeleton (Jan to Mar 2027)** (station 04, Build). Trace one SAP figure (for example Scope 1 from fuel purchases) through to the disclosed number, with lineage. Draft the control matrix.
   - Tools: Datasphere replication flow; dbt; Power BI
   - Done when: One figure traced; assurer agrees the approach
7. **Build by topical standard (Apr to Sep 2027)** (station 04, Build). Slices by standard, E1 first. Run quarterly dry-run closes; reconcile every slice to SAP.
   - Tools: dbt tests; GitHub Actions or Azure DevOps
   - Done when: Each slice reconciled
8. **Comparatives and migration** (station 05, Migration). Load FY2024 and FY2025 history for comparatives; open a restatement log.
   - Tools: Data migration scripts; reconciliation reports
   - Done when: Data owners sign comparatives
9. **Test (Oct to Dec 2027)** (station 06, Testing). System integration testing with production SAP extracts, a full dry run on Q3 data, control testing, user acceptance by data owners, operational acceptance by the platform team, performance at close-period volumes.
   - Tools: Xray; Playwright; k6
   - Done when: UAT and OAT signed; controls tested
10. **Go-live is the first FY2027 close (Jan to Mar 2028)** (station 07, Go-live). Cutover means switching the close to the new platform, with a go/no-go before close starts.
   - Tools: Release pipeline; close calendar
   - Done when: Go/no-go
11. **Hypercare through the close and assurance** (station 08, Hypercare). Daily stand-up during the close, defect triage inside the close calendar, restatement log, support for the assurer's fieldwork.
   - Tools: ServiceNow or Jira Service Management
   - Exit criteria: Assurance report signed and post-close review held
12. **Business as usual** (station 09, Handover). A sustainability reporting controller owns the platform; quarterly closes; taxonomy updates when the ESEF standards land.
   - Tools: Runbooks in Confluence
   - Done when: Operations accepts ownership

> The calendar is a proposal built from the reporting cycle; no source gives a typical programme length.

**Key decisions**

- **Lean variant:** A solo contractor builds the data model, staging checks, lineage and dashboards as a handover package, consuming a Datasphere or Business Data Cloud extract (or a client-run export of released CDS or OData views) that the client's SAP team provides. No SAP system access needed, which suits remote contracting.
- **Two catalogues:** FY2026 may use either ESRS set; FY2027 must use the revised set, so version the catalogue twice
- **Disclosure tool:** Workiva claims XBRL tagging for ESRS (vendor claim) <sup>[136](#source-136)</sup>; SAP's Sustainability Control Tower page does not mention XBRL <sup>[135](#source-135)</sup>

### Consumer mobile app

*Enterprise team. A booking or fitness app with millions of users. Enterprise team, with notes for a small team.*

**The context**

- **Shape:** Transactional, latency-sensitive, two app stores, real-time features, privacy rules on both stores.
- **Database:** PostgreSQL is the most used database (55.6%) in Stack Overflow 2025; DynamoDB 9.8%, Firestore 5.7%, Supabase 6% <sup>[44](#source-44)</sup>.
- **Scale proof:** Discord moved trillions of messages to ScyllaDB in 2022, from 177 nodes to 72, with 99th percentile historical reads down from 40 to 125 ms to 15 ms (its own architecture blog) <sup>[152](#source-152)</sup>.
- **Cross-platform:** Shopify builds whole apps in React Native and reports over 99.9% crash-free sessions <sup>[153](#source-153)</sup>; Airbnb dropped React Native in 2018 because partial adoption meant three platforms to support <sup>[154](#source-154)</sup>. Team skills and how much of the app is shared decide it.

**Steps**

1. **Business case** (station 00, Business case). Hypotheses and kill criteria on activation and retention; a privacy impact assessment.
   - Tools: Slides; Jira or Linear
   - Done when: Funding approved
2. **Discovery** (station 01, Discovery). User research and journeys. Design the analytics event list within Google Analytics limits (500 named events per app, 25 parameters per event) <sup>[155](#source-155)</sup>. Choose the analytics data region at project creation, because Mixpanel's EU residency cannot be changed later <sup>[156](#source-156)</sup>. Set measurable targets: 95th percentile API latency, crash-free target, offline needs.
   - Tools: Figma; Miro
   - Done when: Requirements and targets agreed
3. **Architecture** (station 02, Architecture). A relational core (PostgreSQL on Aurora, Azure Database for PostgreSQL or Supabase) for accounts, bookings and payments; Redis or DynamoDB only for hot simple paths; a separate analytics warehouse. Offline-first: "the local data source is the canonical source of truth for the app" <sup>[148](#source-148)</sup>. Push notifications through Firebase Cloud Messaging. REST described with OpenAPI, or GraphQL for flexible screens.
   - Tools: C4 diagrams; Terraform or OpenTofu
   - Done when: Architecture review
4. **Data model** (station 03, Modelling). Third normal form core with constraints; choose a shard key early if multi-region writes are likely; decide where staleness is acceptable (feeds) and where it is not (bookings, payments) <sup>[86](#source-86)</sup>.
   - Tools: SQL in git; Prisma or Flyway migrations
   - Done when: Model approved
5. **Agent team and guardrails** (station 03A, Agent team). Give each coding agent its own identity and "short-lived, narrowly scoped tokens per task" <sup>[177](#source-177)</sup>. Keep signing keys, store credentials and production data out of any agent's reach <sup>[173](#source-173)</sup>. Protect the main branch so an agent's pull request needs a person's approval <sup>[179](#source-179), [184](#source-184)</sup>.
   - Tools: Managed or project settings; branch protection
   - Done when: GA: guardrails tested; roster approved
6. **Walking skeleton** (station 04, Build). One screen to one API to one table, with crash reporting wired in and continuous integration building signed apps.
   - Tools: GitHub Actions; Crashlytics or Sentry
   - Done when: Skeleton green
7. **Build in slices behind feature flags** (station 04, Build). Wrap every slice in a flag so it can be rolled out gradually and rolled back. Note that OpenAI announced its purchase of Statsig on 2 September 2025, a supplier risk to weigh <sup>[161](#source-161)</sup>.
   - Tools: Firebase Remote Config or LaunchDarkly <sup>[151](#source-151), [162](#source-162)</sup>
   - Done when: Definition of Done per slice
8. **Harden** (station 06, Testing). Device testing on a device farm, not Firebase Test Lab, which shuts down on 30 September 2027 <sup>[150](#source-150)</sup>. AWS Device Farm runs only in the us-west-2 (Oregon) region, so keep production data out of tests; stress and spike load tests; check App Store privacy details and the Play Data safety form against every software development kit (SDK) <sup>[146](#source-146), [165](#source-165), [147](#source-147)</sup>; accessibility to WCAG 2.2; target Android API level 36, required from 31 August 2026 <sup>[157](#source-157)</sup>.
   - Tools: AWS Device Farm (BrowserStack not researched); k6
   - Done when: Release candidate passes
9. **Beta** (station 06, Testing). TestFlight allows up to 10,000 external testers and builds expire after 90 days <sup>[143](#source-143)</sup>. New personal Play developer accounts need at least 12 testers opted in for 14 days before production access <sup>[158](#source-158)</sup>.
   - Tools: TestFlight; Play closed testing
   - Done when: Beta quality targets met
10. **Launch** (station 07, Go-live). App Store phased release over 7 days: 1%, 2%, 5%, 10%, 20%, 50%, then 100% <sup>[142](#source-142)</sup>. Play staged rollouts work only for updates, not a first release <sup>[144](#source-144)</sup>, so launch Android with a soft launch in a few countries and server-side flags.
   - Tools: App Store Connect; Play Console
   - Done when: Go/no-go
11. **Hypercare** (station 08, Hypercare). On-call within Google's limits: at most 25% of an engineer's time, and at least 8 engineers for single-site 24/7 cover <sup>[73](#source-73)</sup>. Watch Android vitals: crash rate 1.09% and app-not-responding rate 0.47% overall, 8% per phone model, on a 28-day average <sup>[145](#source-145)</sup>. Daily triage and a hot-fix lane.
   - Tools: Crashlytics or Sentry; PagerDuty
   - Exit criteria: Rollout at 100% with no pause; vitals under thresholds; crash-free sessions at target for 2 weeks; no open severity 1 or 2 incidents
12. **Operate and improve** (station 10, Improve). Service level objectives with error budgets; experiments; DORA delivery metrics.
   - Tools: Grafana or Datadog; Amplitude
   - Done when: Quarterly product review

> The hypercare exit criteria are a proposal; no standards body sets a crash-free target.

**Key decisions**

- **Crash metrics differ:** Crash-free sessions (Crashlytics, Sentry) and Google's user-perceived crash rate are different measures; do not compare 99.9% crash-free sessions with the 1.09% threshold directly <sup>[149](#source-149), [145](#source-145)</sup>
- **Small team:** Supabase or Firebase avoids running servers; Firestore keeps offline writes and syncs on reconnect with last write wins <sup>[160](#source-160), [170](#source-170)</sup>
- **Read replicas:** Aurora supports up to 15 replicas with lag usually under 100 ms <sup>[159](#source-159)</sup>

## Evidence

<div><h3>What the evidence supports</h3>
<p>The frameworks agree on the order of work. They differ in names and in how much paperwork each gate needs <sup><a href="#source-9">9</a>, <a href="#source-26">26</a>, <a href="#source-31">31</a>, <a href="#source-32">32</a>, <a href="#source-15">15</a>, <a href="#source-33">33</a></sup>. The stronger evidence is about project size and duration, not about any one method.</p></div>
<div><h4>How the frameworks line up</h4>
<div><table><thead><tr><th>Generic phase</th><th>SAP Activate</th><th>GOV.UK</th><th>PRINCE2 7</th><th>Kimball lifecycle</th><th>ITIL (Version 5)</th></tr></thead><tbody>
<tr><td><b>Business case</b></td><td>Discover</td><td>Before discovery</td><td>Starting up; Directing</td><td>Program and project planning</td><td>Discover</td></tr>
<tr><td><b>Discovery and requirements</b></td><td>Prepare, Explore</td><td>Discovery</td><td>Initiating</td><td>Business requirements</td><td>Discover, Design</td></tr>
<tr><td><b>Architecture and modelling</b></td><td>Explore</td><td>Alpha</td><td>Initiating; stage boundary</td><td>Technology, data and application tracks</td><td>Design, Acquire</td></tr>
<tr><td><b>Build</b></td><td>Realize (waves)</td><td>Alpha into Beta</td><td>Controlling a stage; Managing product delivery</td><td>Data track</td><td>Build</td></tr>
<tr><td><b>Test, migrate, cut over</b></td><td>Realize (UAT), Deploy</td><td>Private beta</td><td>Stage boundary</td><td>Deployment</td><td>Transition</td></tr>
<tr><td><b>Go-live and hypercare</b></td><td>Deploy</td><td>Public beta, Live</td><td>Closing a project</td><td>Deployment</td><td>Transition, Operate</td></tr>
<tr><td><b>Business as usual</b></td><td>Run</td><td>Live, Retirement</td><td>Benefit reviews</td><td>Maintenance, Growth</td><td>Operate, Deliver, Support</td></tr>
</tbody></table></div>
<p>DAMA-DMBOK is a body of knowledge, not a delivery method: use its knowledge areas (governance, architecture, modelling, storage, security, integration, reference and master data, warehousing, metadata, quality) as the checklist of disciplines each phase must cover <sup><a href="#source-30">30</a></sup>. Scrum has no cutover or hypercare concept; it assumes them in the Definition of Done or backlog <sup><a href="#source-25">25</a></sup>. The Kimball track names come from the book's diagram and were not re-verified; ITIL (Version 5) has no confirmed release date.</p></div>
<div><h4>Why projects fail or succeed</h4>
<div><table><thead><tr><th>Study</th><th>Sample</th><th>Finding</th><th>Limits</th></tr></thead><tbody>
<tr><td><b>Standish CHAOS reports</b></td><td>Since 1994</td><td>Widely quoted low success rates</td><td>Eveleens and Verhoef (IEEE Software, 2010) call the figures "meaningless" because success is defined only by estimate accuracy <sup><a href="#source-39">39</a></sup>. Do not quote them.</td></tr>
<tr><td><b>McKinsey and University of Oxford, 2012</b></td><td>More than 5,400 IT projects over US$15 million</td><td>On average 45% over budget, 7% over time, 56% less value than predicted; each extra year added about 15% overrun <sup><a href="#source-38">38</a></sup></td><td>Consultancy article; method not published</td></tr>
<tr><td><b>Flyvbjerg and colleagues, 2022</b></td><td>5,392 IT projects</td><td>Overruns follow a power law with a "fat tail" of extreme cases <sup><a href="#source-40">40</a></sup></td><td>Cost only, not value</td></tr>
<tr><td><b>Flyvbjerg and colleagues, 2026</b></td><td>11,011 projects, 23 types</td><td>IT has the fattest tail; mean cost ratio 1.73 against a median of 1.00, so the typical project lands on budget while a few extreme ones drive a 73% average overrun <sup><a href="#source-41">41</a></sup></td><td>Read from the abstract</td></tr>
<tr><td><b>Serrador and Pinto, 2015</b></td><td>1,002 projects</td><td>Agile methods had a positive effect on efficiency and stakeholder satisfaction; the quality of vision and goals was a marginally significant moderator <sup><a href="#source-42">42</a></sup></td><td>Self-reported survey</td></tr>
<tr><td><b>Prosci</b></td><td>More than 2,600 practitioners</td><td>88% with excellent change management met or exceeded objectives against 13% with poor: 88 ÷ 13 = 6.8, about seven times <sup><a href="#source-43">43</a></sup></td><td>Vendor research, self-rated</td></tr>
</tbody></table></div>
<ul><li><b>Supported:</b> short delivery and small batches reduce overrun risk, and capping exposure to the fat tail matters more than average estimates <sup><a href="#source-38">38</a>, <a href="#source-40">40</a>, <a href="#source-19">19</a></sup>.</li>
<li><b>Supported:</b> clear goals and sponsor alignment matter <sup><a href="#source-38">38</a>, <a href="#source-42">42</a></sup>.</li>
<li><b>Weaker:</b> change management correlates with success, but the main evidence is vendor research <sup><a href="#source-43">43</a></sup>.</li></ul></div>
<div><h4>Notes worth keeping</h4><ul>
<li><b>Flyway edition:</b> undo migrations, drift detection and state-based deployment are Enterprise features <sup><a href="#source-49">49</a></sup>. Check which edition a project runs.</li>
<li><b>dbt on SQL Server</b> is community-maintained and "Not Supported" by dbt <sup><a href="#source-50">50</a></sup>. A SQL-in-Flyway approach avoids that risk.</li>
<li><b>Ledger tables</b> for tamper-evident assured figures <sup><a href="#source-110">110</a></sup>.</li>
<li><b>Azure Data Studio</b> was retired on 28 February 2026 <sup><a href="#source-52">52</a></sup>.</li>
<li><b>Firebase Test Lab</b> shuts down on 30 September 2027 <sup><a href="#source-150">150</a></sup>.</li></ul></div>
<div><h4>What is uncertain</h4><ul>
<li><b>Hypercare length.</b> No standard or vendor method gives one. Microsoft says "a short period" with an end date <sup><a href="#source-12">12</a></sup>. Every length on this page is a proposal.</li>
<li><b>SAP Note 3255746</b> needs an SAP log-in; details come from Microsoft staff and vendors that sell alternatives <sup><a href="#source-117">117</a>, <a href="#source-116">116</a></sup>. Confirm with the client's SAP team before advising.</li>
<li><b>Revised ESRS dates</b> come from secondary sources; the Official Journal text was not read <sup><a href="#source-128">128</a>, <a href="#source-129">129</a></sup>.</li>
<li><b>DB-Engines</b> served a May 2025 edition on the day of research, so treat its ranks as mid-2025 <sup><a href="#source-46">46</a></sup>.</li>
<li><b>Many tool picks</b> (pitch, whiteboards, modelling, test management, on-call) have no survey with a method and are marked judgement.</li>
<li><b>Data Vault</b> evidence is vendor documentation only <sup><a href="#source-37">37</a></sup>. No independent comparison with Kimball was found.</li>
<li><b>Council IT estates:</b> no survey shows what Australian councils typically run.</li></ul></div>

## Sources

Read on 5 October 2026 unless dated otherwise. The type says how much weight each can bear: standards and peer-reviewed work first, vendor claims last.

1. <a id="source-1"></a>**Data Product Playbook (7 phases, 6 gates, slice loop, four environments)**. Own research wiki, 1 Oct 2026, exported 4 Oct 2026. *Own method*
2. <a id="source-2"></a>**Data infrastructure research synthesis**. Own research wiki, 29 Sep 2026. *Own research*
3. <a id="source-3"></a>**ESRS reporting data model**. Own research wiki, 5 Oct 2026. *Own research*
4. <a id="source-4"></a>**Product modules architecture and shared contract**. Own research wiki, 4 Oct 2026. *Own research*
5. <a id="source-5"></a>**Synthetic demo data**. Own research wiki, 2026. *Own research*
6. <a id="source-6"></a>**One database per client**. Own research wiki, 4 Oct 2026. *Own research*
7. <a id="source-7"></a>**Dimensional modelling**. Own research wiki, 5 Oct 2026. *Own research*
8. <a id="source-8"></a>**Grafana security**. Own research wiki, 4 Oct 2026. *Own research*
9. <a id="source-9"></a>[Analyzing each phase of SAP Activate](https://learning.sap.com/courses/discovering-sap-activate-implementation-tools-and-methodology/analyzing-each-phase-of-sap-activate). SAP Learning, undated. *Vendor documentation*
10. <a id="source-10"></a>[Discovering the Workstreams (SAP Activate)](https://learning.sap.com/courses/discovering-sap-activate-implementation-tools-and-methodology/discovering-the-workstreams). SAP Learning, undated. *Vendor documentation*
11. <a id="source-11"></a>[Use the go-live checklist (Dynamics 365 implementation guide)](https://learn.microsoft.com/en-us/dynamics365/guidance/implementation-guide/prepare-go-live-checklist). Microsoft Learn, 30 Jan 2024. *Vendor documentation*
12. <a id="source-12"></a>[Plan your support operations (hypercare)](https://learn.microsoft.com/en-us/dynamics365/guidance/implementation-guide/transition-to-support-operations). Microsoft Learn, 1 Feb 2024. *Vendor documentation*
13. <a id="source-13"></a>[Transition to new solutions with the cutover process](https://learn.microsoft.com/en-us/dynamics365/guidance/implementation-guide/prepare-go-live-cutover-strategy). Microsoft Learn, 1 Feb 2024. *Vendor documentation*
14. <a id="source-14"></a>[Recommendations for safe deployment practices (Azure Well-Architected)](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments). Microsoft Learn, 17 Jun 2026. *Vendor documentation*
15. <a id="source-15"></a>[Cloud Adoption Framework overview](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/overview). Microsoft Learn, 4 Sep 2026. *Vendor documentation*
16. <a id="source-16"></a>[AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html). Amazon Web Services, 6 Nov 2024. *Vendor documentation*
17. <a id="source-17"></a>[Operational excellence design principles](https://docs.aws.amazon.com/wellarchitected/latest/framework/oe-design-principles.html). Amazon Web Services, undated. *Vendor documentation*
18. <a id="source-18"></a>[Reliable Product Launches at Scale (SRE book, ch. 27)](https://sre.google/sre-book/reliable-product-launches/). Google, 2016. *Practitioner book*
19. <a id="source-19"></a>[Capabilities: working in small batches](https://dora.dev/capabilities/working-in-small-batches/). DORA, updated 8 Dec 2025. *Survey-based guidance*
20. <a id="source-20"></a>[Capabilities: database change management](https://dora.dev/capabilities/database-change-management/). DORA, undated. *Survey-based guidance*
21. <a id="source-21"></a>[Accelerate State of DevOps Report 2024](https://dora.dev/research/2024/dora-report/). DORA and Google Cloud, Oct 2024. *Survey*
22. <a id="source-22"></a>[State of AI-assisted Software Development 2025](https://dora.dev/research/2025/dora-report/). DORA and Google Cloud, 23 Sep 2025. *Survey*
23. <a id="source-23"></a>[DORA's software delivery performance metrics](https://dora.dev/guides/dora-metrics/). DORA, updated 5 Jan 2026. *Survey-based guidance*
24. <a id="source-24"></a>[Capabilities: streamlining change approval](https://dora.dev/capabilities/streamlining-change-approval/). DORA, updated 30 Oct 2025. *Survey-based guidance*
25. <a id="source-25"></a>[The Scrum Guide](https://scrumguides.org/scrum-guide.html). Schwaber and Sutherland, Nov 2020. *Primary*
26. <a id="source-26"></a>[PRINCE2 7 Foundation Quick Reference Guide](https://www.nilc.co.uk/wp-content/uploads/2023/10/PRINCE2-Quick-Reference-Guide.pdf). PeopleCert, c. Oct 2023. *Framework owner*
27. <a id="source-27"></a>[The Business Analysis Standard, 4.4 Understanding requirements and designs](https://www.iiba.org/knowledgehub/the-business-analysis-standard/4-implementing-business-analysis/4-4-understanding-requirements-and-designs/). IIBA, undated. *Standards body*
28. <a id="source-28"></a>[ISO/IEC 25010:2023 Product quality model](https://www.iso.org/standard/78176.html). ISO, 15 Nov 2023. *Standard (abstract)*
29. <a id="source-29"></a>[Certified Tester Foundation Level Syllabus v4.0.1](https://istqb.org/?sdm_process_download=1&download_id=3345). ISTQB, 15 Sep 2024. *Standards body*
30. <a id="source-30"></a>[DAMA-DMBOK2 Revised Edition FAQs](https://dama.org/dama-dmbok2-revised-edition-faqs/). DAMA International, 2024. *Professional body*
31. <a id="source-31"></a>[How the discovery phase works](https://www.gov.uk/service-manual/agile-delivery/how-the-discovery-phase-works). GOV.UK Service Manual, updated 21 Jun 2021. *Government guidance*
32. <a id="source-32"></a>[Kimball DW/BI Lifecycle Methodology](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dw-bi-lifecycle-method/). Kimball Group, undated. *Method authors*
33. <a id="source-33"></a>[ITIL Foundation (Version 5): what's new](https://www.itil.com/Itil-News-and-Announcements/itil-version-5-foundation-whats-new-guide). PeopleCert, undated. *Framework owner*
34. <a id="source-34"></a>[Early life support, hypercare and warranty in ITIL 4](https://itiligence.co.uk/early-life-support-hypercare-and-warranty-making-early-life-work-in-practice/). Itiligence, 22 Nov 2025, updated 11 Sep 2026. *Practitioner opinion*
35. <a id="source-35"></a>[Understand star schema and the importance for Power BI](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema). Microsoft Learn, 30 Dec 2024. *Vendor documentation*
36. <a id="source-36"></a>[Description of the database normalization basics](https://learn.microsoft.com/en-us/troubleshoot/microsoft-365-apps/access/database-normalization-description). Microsoft Learn, 26 May 2025. *Vendor documentation*
37. <a id="source-37"></a>[Data Vault (glossary)](https://www.databricks.com/glossary/data-vault). Databricks, modified 20 Apr 2026. *Vendor documentation*
38. <a id="source-38"></a>[Delivering large-scale IT projects on time, on budget, and on value](https://www.mckinsey.com/capabilities/mckinsey-digital/our-insights/delivering-large-scale-it-projects-on-time-on-budget-and-on-value). McKinsey and University of Oxford, Oct 2012. *Consultancy research*
39. <a id="source-39"></a>[The Rise and Fall of the Chaos Report Figures (Eveleens and Verhoef), IEEE Software 27(1)](https://research.vu.nl/en/publications/the-rise-and-fall-of-the-chaos-report-figures/). IEEE Software, 2010. *Peer reviewed*
40. <a id="source-40"></a>[The Empirical Reality of IT Project Cost Overruns (Flyvbjerg et al.), JMIS 39(3)](https://arxiv.org/abs/2210.01573). 2022. *Peer reviewed*
41. <a id="source-41"></a>[The Uniqueness of IT Cost Risk (Flyvbjerg et al.), Project Management Journal 57(1)](https://journals.sagepub.com/doi/10.1177/87569728251340590). SAGE, 2026. *Peer reviewed (abstract read)*
42. <a id="source-42"></a>[Does Agile work? (Serrador and Pinto), IJPM 33(5)](https://www.sciencedirect.com/science/article/pii/S0263786315000071). Elsevier, Jul 2015. *Peer reviewed (abstract read)*
43. <a id="source-43"></a>[The correlation between change management and project success](https://www.prosci.com/blog/the-correlation-between-change-management-and-project-success). Prosci, updated 7 Aug 2026. *Vendor claim*
44. <a id="source-44"></a>[Stack Overflow Developer Survey 2025: Technology](https://survey.stackoverflow.co/2025/technology). Stack Overflow, fielded 29 May to 23 Jun 2025. *Survey (49,009 responses)*
45. <a id="source-45"></a>[Stack Overflow Developer Survey 2025: AI](https://survey.stackoverflow.co/2025/ai). Stack Overflow, 2025. *Survey*
46. <a id="source-46"></a>[DB-Engines Ranking (edition served labelled May 2025)](https://db-engines.com/en/ranking). solid IT, read 5 Oct 2026. *Popularity index*
47. <a id="source-47"></a>[Microsoft FY2026 Q4 earnings call](https://www.microsoft.com/en-us/investor/events/fy-2026/earnings-fy-2026-q4). Microsoft, 29 Jul 2026. *Vendor claim*
48. <a id="source-48"></a>[Data Center End of Life](https://www.atlassian.com/licensing/data-center-end-of-life). Atlassian, undated. *Vendor documentation*
49. <a id="source-49"></a>[Flyway editions](https://www.red-gate.com/products/flyway/editions). Redgate, read 5 Oct 2026. *Vendor documentation*
50. <a id="source-50"></a>[Microsoft SQL Server setup (dbt-sqlserver adapter)](https://docs.getdbt.com/docs/core/connect-data-platform/mssql-setup). dbt Labs, read 5 Oct 2026. *Vendor documentation*
51. <a id="source-51"></a>[Differences between Data Factory in Fabric and Azure](https://learn.microsoft.com/en-us/fabric/data-factory/compare-fabric-data-factory-and-azure-data-factory). Microsoft Learn, 10 Sep 2026. *Vendor documentation*
52. <a id="source-52"></a>[What's happening to Azure Data Studio?](https://learn.microsoft.com/en-us/azure-data-studio/whats-happening-azure-data-studio). Microsoft Learn, 11 Jun 2026. *Vendor documentation*
53. <a id="source-53"></a>[HashiCorp licensing FAQ](https://www.hashicorp.com/en/license-faq). HashiCorp, 10 Aug 2023. *Vendor documentation*
54. <a id="source-54"></a>[OpenTofu](https://opentofu.org/). Linux Foundation, read 5 Oct 2026. *Project site*
55. <a id="source-55"></a>[What is Bicep?](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview). Microsoft Learn, 8 Jan 2026. *Vendor documentation*
56. <a id="source-56"></a>[Liquibase Community 5.0 release notes](https://docs.liquibase.com/community/release-notes/5-0). Liquibase, Sep 2025. *Vendor documentation*
57. <a id="source-57"></a>[n8n Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md). n8n, read 5 Oct 2026. *Licence text*
58. <a id="source-58"></a>[tSQLt: database unit testing for SQL Server](https://tsqlt.org/). tSQLt project, undated. *Project site*
59. <a id="source-59"></a>[Playwright installation](https://playwright.dev/docs/intro). Microsoft, read 5 Oct 2026. *Vendor documentation*
60. <a id="source-60"></a>[Load test types (Grafana k6)](https://grafana.com/docs/k6/latest/testing-guides/test-types/). Grafana Labs, undated. *Vendor documentation*
61. <a id="source-61"></a>[GitHub Secret Protection and Code Security](https://github.blog/changelog/2025-03-04-introducing-github-secret-protection-and-github-code-security/). GitHub, 4 Mar 2025. *Vendor documentation*
62. <a id="source-62"></a>[The C4 model for visualising software architecture](https://c4model.com/). Simon Brown, read 5 Oct 2026. *Method author*
63. <a id="source-63"></a>[Fivetran and dbt Labs complete merger](https://www.techtarget.com/searchdatamanagement/news/366643590/Fivetran-DBT-Labs-complete-merger-to-form-data-layer-for-AI). TechTarget, 1 Jun 2026. *Secondary*
64. <a id="source-64"></a>[CNCF Annual Cloud Native Survey 2025](https://www.cncf.io/announcements/2026/01/20/kubernetes-established-as-the-de-facto-operating-system-for-ai-as-production-use-hits-82-in-2025-cncf-annual-cloud-native-survey/). CNCF, 20 Jan 2026. *Survey*
65. <a id="source-65"></a>[Atlassian Opsgenie availability changes](https://www.adaptavist.com/blog/atlassian-opsgenie-availability-changes-effective-june-4-2025). Adaptavist, 2025. *Secondary*
66. <a id="source-66"></a>[Apache Airflow 3 is generally available](https://airflow.apache.org/blog/airflow-three-point-oh-is-here/). Apache Software Foundation, 22 Apr 2025. *Project*
67. <a id="source-67"></a>[What are SQL database projects?](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/sql-database-projects). Microsoft Learn, 22 Jun 2026. *Vendor documentation*
68. <a id="source-68"></a>[Project for the web service description](https://learn.microsoft.com/en-us/office365/servicedescriptions/project-online-service-description/project-web-service-description). Microsoft Learn, 7 Jul 2025. *Vendor documentation*
69. <a id="source-69"></a>[Embracing Risk (SRE book)](https://sre.google/sre-book/embracing-risk/). Google, 2016. *Practitioner book*
70. <a id="source-70"></a>[Service Level Objectives (SRE book)](https://sre.google/sre-book/service-level-objectives/). Google, 2016. *Practitioner book*
71. <a id="source-71"></a>[Postmortem Culture (SRE book)](https://sre.google/sre-book/postmortem-culture/). Google, 2016. *Practitioner book*
72. <a id="source-72"></a>[Managing Incidents (SRE book)](https://sre.google/sre-book/managing-incidents/). Google, 2016. *Practitioner book*
73. <a id="source-73"></a>[Being On-Call (SRE book)](https://sre.google/sre-book/being-on-call/). Google, 2016. *Practitioner book*
74. <a id="source-74"></a>[Are Delayed Issues Harder to Resolve? (Menzies et al.), Empirical Software Engineering 22(4)](https://arxiv.org/abs/1609.04886). 2017. *Peer reviewed*
75. <a id="source-75"></a>[The Impact of Code Review Coverage and Participation on Software Quality (McIntosh et al.)](https://posl.ait.kyushu-u.ac.jp/~kamei/publications/McIntosh_MSR2014.pdf). MSR, 2014. *Peer reviewed*
76. <a id="source-76"></a>[To Type or Not to Type: Quantifying Detectable Bugs in JavaScript (Gao, Bird, Barr)](https://earlbarr.com/publications/typestudy.pdf). ICSE, 2017. *Peer reviewed*
77. <a id="source-77"></a>[Lessons from Building Static Analysis Tools at Google](https://cacm.acm.org/research/lessons-from-building-static-analysis-tools-at-google/). Communications of the ACM, 2018. *Peer-reviewed magazine*
78. <a id="source-78"></a>[PostgreSQL 18 documentation: Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html). PostgreSQL, current. *Primary documentation*
79. <a id="source-79"></a>[PostgreSQL 18 documentation: Indexes](https://www.postgresql.org/docs/current/indexes-intro.html). PostgreSQL, current. *Primary documentation*
80. <a id="source-80"></a>[Add data tests to your DAG](https://docs.getdbt.com/docs/build/data-tests). dbt Labs, 16 Sep 2026. *Vendor documentation*
81. <a id="source-81"></a>[Sharding pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/sharding). Microsoft Learn, 3 Apr 2026. *Vendor documentation*
82. <a id="source-82"></a>[CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs). Microsoft Learn, 21 Feb 2025. *Vendor documentation*
83. <a id="source-83"></a>[Cache-Aside pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside). Microsoft Learn, 9 Dec 2025. *Vendor documentation*
84. <a id="source-84"></a>[Read replicas in Azure Database for PostgreSQL](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-read-replicas). Microsoft Learn, 16 Jul 2026. *Vendor documentation*
85. <a id="source-85"></a>[Create indexed views](https://learn.microsoft.com/en-us/sql/relational-databases/views/create-indexed-views). Microsoft Learn, 20 Jul 2026. *Vendor documentation*
86. <a id="source-86"></a>[Consistency Tradeoffs in Modern Distributed Database System Design (Abadi)](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf). IEEE Computer, Feb 2012. *Peer reviewed*
87. <a id="source-87"></a>[CAP Twelve Years Later (Brewer)](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/). InfoQ / IEEE Computer, 30 May 2012. *Primary author*
88. <a id="source-88"></a>[Lakehouse (Armbrust et al.)](https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf). CIDR, 2021. *Peer reviewed, vendor-affiliated*
89. <a id="source-89"></a>[Web Vitals](https://web.dev/articles/vitals). web.dev (Google), 31 Oct 2024. *Primary guidance*
90. <a id="source-90"></a>[Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/). Nielsen Norman Group, 1 Jan 1993. *Expert guidance*
91. <a id="source-91"></a>[Why You Only Need to Test with 5 Users](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/). Nielsen Norman Group, 18 Mar 2000. *Expert guidance*
92. <a id="source-92"></a>[PgBouncer features](https://www.pgbouncer.org/features.html). PgBouncer, undated. *Primary documentation*
93. <a id="source-93"></a>[Azure SQL Database high availability and disaster recovery overview](https://learn.microsoft.com/en-us/azure/azure-sql/database/business-continuity-high-availability-disaster-recover-hadr-overview?view=azuresql). Microsoft Learn, 2 Apr 2026. *Vendor documentation*
94. <a id="source-94"></a>[Disaster recovery options in the cloud](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html). Amazon Web Services, undated. *Vendor documentation*
95. <a id="source-95"></a>[Observability primer](https://opentelemetry.io/docs/concepts/observability-primer/). OpenTelemetry, 23 Apr 2026. *Open standard*
96. <a id="source-96"></a>[Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/). W3C, 12 Dec 2024. *Standard*
97. <a id="source-97"></a>[ISO 9241-210:2019 Human-centred design for interactive systems](https://www.iso.org/standard/77520.html). ISO, Jul 2019. *Standard (abstract)*
98. <a id="source-98"></a>[GOV.UK Design System](https://design-system.service.gov.uk/). GOV.UK, Frontend v6.5.0, 27 Aug 2026. *Government*
99. <a id="source-99"></a>[OpenAPI Specification v3.2.1](https://spec.openapis.org/oas/latest.html). OpenAPI Initiative, 10 Sep 2026. *Standard*
100. <a id="source-100"></a>[Apache Kafka 4.3 introduction](https://kafka.apache.org/intro). Apache Software Foundation. *Primary documentation*
101. <a id="source-101"></a>[Debezium architecture (3.7)](https://debezium.io/documentation/reference/stable/architecture.html). Debezium. *Primary documentation*
102. <a id="source-102"></a>[Open Data Contract Standard v3.2.0](https://bitol-io.github.io/open-data-contract-standard/latest/). Bitol (Linux Foundation AI and Data). *Standard*
103. <a id="source-103"></a>[Learn about Microsoft Purview](https://learn.microsoft.com/en-us/purview/purview). Microsoft Learn, 15 May 2026. *Vendor documentation*
104. <a id="source-104"></a>[What is Unity Catalog?](https://docs.databricks.com/aws/en/data-governance/unity-catalog/). Databricks, 11 Sep 2026. *Vendor documentation*
105. <a id="source-105"></a>[ISO/IEC 27001:2022](https://www.iso.org/standard/27001). ISO, 25 Oct 2022 with Amd 1:2024. *Standard (abstract)*
106. <a id="source-106"></a>[ISO 27001 Annex A controls (list of names)](https://advisera.com/iso27001/annex-a-controls/). Advisera, 19 Feb 2025. *Secondary (consultancy)*
107. <a id="source-107"></a>[2017 Trust Services Criteria (revised points of focus 2022)](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022). AICPA, page 30 Sep 2023. *Standard setter*
108. <a id="source-108"></a>[SOC 2 Type 2](https://learn.microsoft.com/en-us/compliance/regulatory/offering-soc-2). Microsoft Learn, 8 Apr 2026. *Vendor documentation*
109. <a id="source-109"></a>[Transparent data encryption for Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/transparent-data-encryption-tde-overview?view=azuresql). Microsoft Learn, 16 Sep 2026. *Vendor documentation*
110. <a id="source-110"></a>[Ledger overview (SQL Server and Azure SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/security/ledger/ledger-overview). Microsoft Learn, 7 Aug 2025. *Vendor documentation*
111. <a id="source-111"></a>[SAP S/4HANA maintenance 2040](https://news.sap.com/2020/02/sap-s4hana-maintenance-2040-clarity-choice-sap-business-suite-7/). SAP News, 4 Feb 2020. *Vendor primary*
112. <a id="source-112"></a>[SAP support deadlines: planning for 2027, 2030 and 2033](https://sapinsider.org/blogs/sap-support-deadlines-2027-2030-2033). SAPinsider, 28 Sep 2026. *Secondary (user group)*
113. <a id="source-113"></a>[How to extend SAP S/4HANA Cloud the right way (clean core)](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/). SAP News, 12 Aug 2025. *Vendor documentation*
114. <a id="source-114"></a>[SAP Business Data Cloud: SAP and Databricks](https://news.sap.com/2025/02/sap-business-data-cloud-databricks-turbocharge-business-ai/). SAP News, 13 Feb 2025. *Vendor claim*
115. <a id="source-115"></a>[Premium outbound integration (SAP Datasphere documentation)](https://github.com/SAP-docs/sap-datasphere/blob/main/docs/Acquiring-Preparing-Modeling-Data/Acquiring-and-Preparing-Data-in-the-Data-Builder/premium-outbound-integration-4e9c6ac.md). SAP, GitHub source of help.sap.com. *Vendor documentation*
116. <a id="source-116"></a>[Tech note: SAP Note 3255746 impact on ODP data extraction](https://docs.matillion.com/metl/docs/tech-note-sap-3255746/). Matillion, refers to SAP updates to 9 Jun 2026. *Third-party vendor (SAP note itself needs log-in)*
117. <a id="source-117"></a>[Microsoft answer on SAP Note 3255746](https://learn.microsoft.com/en-us/answers/questions/1804809/could-someone-from-microsoft-provide-details-on-sa). Microsoft Q&A, 9 Jul 2024. *Vendor forum*
118. <a id="source-118"></a>[Mirroring SAP via SAP Datasphere](https://learn.microsoft.com/en-us/fabric/mirroring/sap). Microsoft Learn, 27 Jun 2026. *Vendor documentation*
119. <a id="source-119"></a>[What is SAP HANA?](https://www.sap.com/products/data-cloud/hana/what-is-sap-hana.html). SAP, undated. *Vendor claim*
120. <a id="source-120"></a>[Market Share Analysis: ERP Software, Worldwide, 2024](https://www.gartner.com/en/documents/6654134). Gartner, 26 Jun 2025 (summary). *Analyst summary*
121. <a id="source-121"></a>[Top 10 ERP software vendors and market forecast](https://www.appsruntheworld.com/top-10-erp-software-vendors-and-market-forecast/). Apps Run The World, 11 Aug 2026. *Secondary research*
122. <a id="source-122"></a>[Enterprise resource planning insights](https://www.gartner.com/en/information-technology/topics/enterprise-resource-planning). Gartner, topic page. *Analyst (forecast)*
123. <a id="source-123"></a>[Salesforce ranked number one CRM provider (IDC tracker, Apr 2026)](https://www.salesforce.com/news/stories/idc-crm-market-share-ranking-2026/). Salesforce, 4 Jun 2026. *Vendor-published IDC excerpt*
124. <a id="source-124"></a>[SAP Integration Suite a leader in Gartner iPaaS Magic Quadrant](https://news.sap.com/2025/05/five-time-leader-gartner-magic-quadrant-ipaas-sap-integration-suite/). SAP News, 27 May 2025. *Vendor claim*
125. <a id="source-125"></a>[Microsoft a leader in Gartner iPaaS Magic Quadrant](https://azure.microsoft.com/en-us/blog/microsoft-named-a-leader-in-2025-gartner-magic-quadrant-for-integration-platform-as-a-service/). Microsoft, 4 Jun 2025. *Vendor claim*
126. <a id="source-126"></a>[Directive (EU) 2026/470 (Omnibus I)](https://eur-lex.europa.eu/eli/dir/2026/470/oj/eng). EUR-Lex, 24 Feb 2026. *Primary*
127. <a id="source-127"></a>[Omnibus I Directive published: revised scope and reduced obligations](https://www.arthurcox.com/insights/omnibus-i-directive-published-revised-scope-and-reduced-obligations-under-csrd-and-csddd/). Arthur Cox, 3 Mar 2026. *Secondary (law firm)*
128. <a id="source-128"></a>[EU sustainability reporting: Omnibus developments and revised ESRS](https://dart.deloitte.com/USDART/home/publications/deloitte/heads-up/2026/eu-sustainability-reporting-omnibus-esrs-revised). Deloitte DART, 17 Jul 2026. *Secondary (audit firm)*
129. <a id="source-129"></a>[Final delegated acts on the simplified ESRS published](https://www.drsc.de/en/news/final-delegated-acts-on-the-simplified-esrs-and-the-vs-published-in-the-eu-journal/). DRSC, 21 Sep 2026. *Secondary (national standard setter)*
130. <a id="source-130"></a>[Digital reporting with XBRL](https://www.efrag.org/en/sustainability-reporting/esrs-workstreams/digital-reporting-with-xbrl). EFRAG, undated. *Primary*
131. <a id="source-131"></a>[EFRAG opens revised ESRS XBRL draft](https://sector-signals.net/en/themes/sustainability/articles/efrag-revised-esrs-xbrl-taxonomy-consultation-2026). Sector Signals, 25 Sep 2026. *Secondary*
132. <a id="source-132"></a>[Understanding ISSA 5000](https://www.iaasb.org/focus-areas/understanding-international-standard-sustainability-assurance-5000). IAASB, undated. *Primary*
133. <a id="source-133"></a>[EFRAG State of Play 2026](https://www.efrag.org/sites/default/files/media/document/2026-07/EFRAG_State%20of%20Play%202026_vShared_Layout%20checked%20-%20DD.pdf). EFRAG, Jul 2026. *Primary*
134. <a id="source-134"></a>[Achieving Effective Internal Control Over Sustainability Reporting](https://www.coso.org/new-icsr). COSO, undated. *Primary*
135. <a id="source-135"></a>[SAP Sustainability Control Tower features](https://www.sap.com/products/scm/sustainability-control-tower/features.html). SAP, undated. *Vendor claim*
136. <a id="source-136"></a>[CSRD reporting](https://www.workiva.com/solutions/csrd-reporting). Workiva, undated. *Vendor claim*
137. <a id="source-137"></a>[Cyber Security Guidelines: Local Government](https://www.olg.nsw.gov.au/sites/default/files/2026-02/cyber-security-guidelines-local-government.pdf). NSW Office of Local Government, Jan 2025. *Government guidance*
138. <a id="source-138"></a>[NSW Cyber Security Policy 2026-2027](https://www.digital.nsw.gov.au/sites/default/files/2026-06/nsw-cyber-security-policy-2026-2027.pdf). Cyber Security NSW, Jul 2026. *Government*
139. <a id="source-139"></a>[Local government authorities: information security obligations](https://ovic.vic.gov.au/resource/local-government-authorities-information-security-obligations/). Office of the Victorian Information Commissioner, undated. *Government*
140. <a id="source-140"></a>[Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025). Microsoft Learn, 20 Jul 2026. *Vendor documentation*
141. <a id="source-141"></a>[What is Azure Managed Grafana?](https://learn.microsoft.com/en-us/azure/managed-grafana/overview). Microsoft Learn, 29 Jun 2026. *Vendor documentation*
142. <a id="source-142"></a>[Release a version update in phases](https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases). Apple Developer, undated. *Vendor documentation*
143. <a id="source-143"></a>[TestFlight overview](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/). Apple Developer, undated. *Vendor documentation*
144. <a id="source-144"></a>[Release app updates with staged rollouts](https://support.google.com/googleplay/android-developer/answer/6346149?hl=en). Google Play Console Help, undated. *Vendor documentation*
145. <a id="source-145"></a>[Android vitals](https://developer.android.com/topic/performance/vitals). Android Developers, 21 Sep 2026. *Vendor documentation*
146. <a id="source-146"></a>[User privacy and data use (App Tracking Transparency)](https://developer.apple.com/app-store/user-privacy-and-data-use/). Apple Developer, undated. *Vendor documentation*
147. <a id="source-147"></a>[Google Play Data safety section](https://support.google.com/googleplay/android-developer/answer/10787469?hl=en). Google Play Console Help, undated. *Vendor documentation*
148. <a id="source-148"></a>[Build an offline-first app](https://developer.android.com/topic/architecture/data-layer/offline-first). Android Developers, 13 May 2026. *Vendor documentation*
149. <a id="source-149"></a>[Understand crash-free metrics (Crashlytics)](https://firebase.google.com/docs/crashlytics/crash-free-metrics). Firebase, 1 Oct 2026. *Vendor documentation*
150. <a id="source-150"></a>[Firebase Test Lab (deprecation notice)](https://firebase.google.com/docs/test-lab). Firebase, 1 Oct 2026. *Vendor documentation*
151. <a id="source-151"></a>[Remote Config rollouts](https://firebase.google.com/docs/remote-config/rollouts). Firebase, 1 Oct 2026. *Vendor documentation*
152. <a id="source-152"></a>[How Discord stores trillions of messages](https://discord.com/blog/how-discord-stores-trillions-of-messages). Discord Engineering, 6 Mar 2023. *Engineering blog (own system)*
153. <a id="source-153"></a>[Five years of React Native at Shopify](https://shopify.engineering/five-years-of-react-native-at-shopify). Shopify Engineering, 13 Jan 2025. *Engineering blog (own system)*
154. <a id="source-154"></a>[Sunsetting React Native](https://medium.com/airbnb-engineering/sunsetting-react-native-1868ba28e30a). Airbnb Engineering, 19 Jun 2018. *Engineering blog (own system)*
155. <a id="source-155"></a>[[GA4] Event collection limits](https://support.google.com/analytics/answer/9267744?hl=en). Google Analytics Help, undated. *Vendor documentation*
156. <a id="source-156"></a>[EU data residency](https://docs.mixpanel.com/docs/privacy/eu-residency). Mixpanel, undated. *Vendor documentation*
157. <a id="source-157"></a>[Target API level requirements for Google Play apps](https://support.google.com/googleplay/android-developer/answer/11926878?hl=en). Google Play Console Help, undated. *Vendor documentation*
158. <a id="source-158"></a>[App testing requirements for new personal developer accounts](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en). Google Play Console Help, undated. *Vendor documentation*
159. <a id="source-159"></a>[Replication with Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Replication.html). Amazon Web Services, undated. *Vendor documentation*
160. <a id="source-160"></a>[Supabase database overview](https://supabase.com/docs/guides/database/overview). Supabase, undated. *Vendor documentation*
161. <a id="source-161"></a>[Acquisition of Statsig](https://openai.com/index/vijaye-raji-to-become-cto-of-applications-with-acquisition-of-statsig/). OpenAI, 2 Sep 2025. *Primary (acquirer)*
162. <a id="source-162"></a>[Guarded rollouts](https://launchdarkly.com/docs/home/releases/guarded-rollouts). LaunchDarkly, undated. *Vendor documentation*
163. <a id="source-163"></a>[Boomi a leader in the 2025 Gartner iPaaS Magic Quadrant](https://boomi.com/blog/gartner-magic-quadrant-ipaas-2025/). Boomi, 21 May 2025. *Vendor claim*
164. <a id="source-164"></a>[Hypercare phase: critical moment for SAP](https://yb.digital/hypercare-phase-critical-moment-for-sap/). yb.digital, 17 Jan 2025. *Practitioner opinion*
165. <a id="source-165"></a>[App privacy details on the App Store](https://developer.apple.com/app-store/app-privacy-details/). Apple Developer, undated. *Vendor documentation*
166. <a id="source-166"></a>[Microsoft Fabric Data Warehouse setup (dbt-fabric)](https://docs.getdbt.com/docs/core/connect-data-platform/fabric-setup). dbt Labs, read 5 Oct 2026. *Vendor documentation*
167. <a id="source-167"></a>[Deadline extension for ECC 6.0 until 2033](https://e3mag.com/en/deadline-extension-for-ecc-6-0-until-2033/). E3 Magazine, 23 Oct 2025. *Secondary (trade press)*
168. <a id="source-168"></a>[Grafana Labs 4th Annual Observability Survey (1,363 responses)](https://www.businesswire.com/news/home/20260318124666/en/Grafana-Labs-4th-Annual-Observability-Survey-Reveals-a-Field-at-a-Crossroads-AI-Economics-Complexity-and-the-Enduring-Power-of-Open-Source). Business Wire, 18 Mar 2026. *Vendor-run survey*
169. <a id="source-169"></a>[Microsoft named a leader in the 2025 Gartner Magic Quadrant for Analytics and BI](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/microsoft-named-a-leader-in-the-2025-gartner%C2%AE-magic-quadrant%E2%84%A2-for-analytics-and-/5174132). Microsoft Fabric blog, 18 Jun 2025. *Vendor claim*
170. <a id="source-170"></a>[Access data offline (Cloud Firestore)](https://firebase.google.com/docs/firestore/manage-data/enable-offline). Firebase, undated. *Vendor documentation*
171. <a id="source-171"></a>[NIST AI 600-1: Artificial Intelligence Risk Management Framework, Generative Artificial Intelligence Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf). NIST, Jul 2024, read 1 Dec 2026. *Government guidance*
172. <a id="source-172"></a>[ISO/IEC 42001:2023, AI management system](https://webstore.iec.ch/publication/90574). ISO and IEC, 18 Dec 2023, read 1 Dec 2026 (abstract and publisher preview only). *Standard (abstract)*
173. <a id="source-173"></a>[AI Insights: AI Coding Assistants for developers in HMG](https://www.gov.uk/government/publications/ai-insights/ai-insights-ai-coding-assistants-for-developers-in-hmg-html). UK Government Digital Service, updated 3 Aug 2026, read 1 Dec 2026. *Government guidance*
174. <a id="source-174"></a>[AI Policy overhauled with new Impact assessment tool and Procurement guidance](https://www.dta.gov.au/media-releases/ai-policy-overhauled-new-impact-assessment-tool-and-procurement-guidance). Digital Transformation Agency (Australia), 2 Dec 2025, read 1 Dec 2026 (media release; the policy itself was not read). *Government*
175. <a id="source-175"></a>[AI Coding Assistants](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/KI/ANSSI_BSI_AI_Coding_Assistants.pdf?__blob=publicationFile&v=7). ANSSI and BSI, 4 Oct 2024, read 1 Dec 2026. *Government guidance*
176. <a id="source-176"></a>[Model AI Governance Framework for Agentic AI, version 1.5](https://www.imda.gov.sg/-/media/imda/files/about/emerging-tech-and-research/artificial-intelligence/mgf-for-agentic-ai.pdf). IMDA (Singapore), 20 May 2026, updated 5 Jun 2026, read 1 Dec 2026. *Government guidance*
177. <a id="source-177"></a>[OWASP Top 10 for Agentic Applications, Version 2026](https://genai.owasp.org/download/52117/?tmstv=1765059207). OWASP, Dec 2025, read 1 Dec 2026. *Community standard*
178. <a id="source-178"></a>[NHI1:2025 Improper Offboarding (OWASP Non-Human Identities Top 10)](https://owasp.github.io/www-project-non-human-identities-top-10/2025/1-improper-offboarding/). OWASP, 2025, read 1 Dec 2026. *Community standard*
179. <a id="source-179"></a>[Risks and mitigations for GitHub Copilot cloud agent](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations). GitHub, undated, read 1 Dec 2026. *Vendor documentation*
180. <a id="source-180"></a>[Code of Practice for the Cyber Security of AI](https://www.gov.uk/government/publications/ai-cyber-security-code-of-practice/code-of-practice-for-the-cyber-security-of-ai). UK Department for Science, Innovation and Technology, 31 Jan 2025, read 1 Dec 2026. *Government guidance*
181. <a id="source-181"></a>[Settings files and precedence (Claude Code)](https://code.claude.com/docs/en/settings). Anthropic, undated, read 1 Dec 2026. *Vendor documentation*
182. <a id="source-182"></a>[Set up Claude Code for your organization](https://code.claude.com/docs/en/admin-setup). Anthropic, undated, read 1 Dec 2026. *Vendor documentation*
183. <a id="source-183"></a>[Managing GitHub Copilot in the cloud for your organization](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/add-copilot-cloud-agent). GitHub, undated, read 1 Dec 2026. *Vendor documentation*
184. <a id="source-184"></a>[About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches). GitHub, undated, read 1 Dec 2026. *Vendor documentation*
185. <a id="source-185"></a>[Making Claude Code safer with sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing). Anthropic, 20 Oct 2025, read 1 Dec 2026. *Engineering blog (own system)*
186. <a id="source-186"></a>[Replit makes vibe-y promise to prevent vibe coding disasters](https://www.theregister.com/2025/07/22/replit_saastr_response/). The Register, 22 Jul 2025, read 1 Dec 2026. *Secondary (trade press)*
187. <a id="source-187"></a>[Security Update for Amazon Q Developer Extension for Visual Studio Code (Version #1.84), bulletin AWS-2025-015](https://aws.amazon.com/security/security-bulletins/AWS-2025-015/). AWS, 23 Jul 2025, updated 25 Jul 2025, read 1 Dec 2026. *Vendor primary*
188. <a id="source-188"></a>[Malicious versions of Nx and some supporting plugins were published (advisory GHSA-cxm3-wv7p-598c)](https://github.com/nrwl/nx/security/advisories/GHSA-cxm3-wv7p-598c). Nx on GitHub, 27 Aug 2025, read 1 Dec 2026. *Vendor primary*
189. <a id="source-189"></a>[Introducing DORA's inaugural AI Capabilities Model](https://cloud.google.com/blog/products/ai-machine-learning/introducing-doras-inaugural-ai-capabilities-model). Google Cloud, 23 Sep 2025, read 1 Dec 2026. *Survey-based guidance*
190. <a id="source-190"></a>[ATLAS data changelog](https://github.com/mitre-atlas/atlas-data/blob/main/CHANGELOG.md). MITRE, read 1 Dec 2026. *Community standard*
191. <a id="source-191"></a>["Your AI, My Shell": Demystifying Prompt Injection Attacks on Agentic AI Coding Editors](https://arxiv.org/abs/2509.22040). Liu and colleagues, arXiv 2509.22040, version 2 of 28 Apr 2026, read 1 Dec 2026. *Preprint*
192. <a id="source-192"></a>[Project Setup Checklist (39 steps, updated from the Fjordvik build)](project-setup-checklist.md). Own method, Nov 2026. *Own method*
193. <a id="source-193"></a>[Fjordvik guardrails: the rule file, its checks and its change history](https://github.com/voneeci/fjordvik/blob/main/GUARDRAILS.md). Own portfolio project on synthetic data, first edition 2 Nov 2026, read 1 Dec 2026; build dates are from the repository's commit history. *Own method*

## Glossary

| Term | Meaning |
| --- | --- |
| ADR | Architecture decision record |
| AI | Artificial intelligence |
| AKS | Azure Kubernetes Service |
| ANSSI | French national cyber security agency |
| API | Application programming interface |
| AWS | Amazon Web Services |
| BAU | Business as usual |
| BI | Business intelligence |
| BSI | German Federal Office for Information Security |
| C4 | Context, containers, components, code: a diagramming method |
| CAP / PACELC | Consistency, availability, partition tolerance; and its extension adding latency against consistency |
| CDC | Change data capture |
| CDS | Core Data Services (SAP views) |
| CI/CD | Continuous integration and continuous delivery |
| CNCF | Cloud Native Computing Foundation |
| COSO | Committee of Sponsoring Organizations of the Treadway Commission |
| CQRS | Command query responsibility segregation |
| DORA | DevOps Research and Assessment |
| DSIT | Department for Science, Innovation and Technology (UK) |
| DTA | Digital Transformation Agency (Australia) |
| ECC | SAP ERP Central Component |
| EFRAG | European Financial Reporting Advisory Group |
| ERP | Enterprise resource planning |
| ESEF | European Single Electronic Format |
| ESRS | European Sustainability Reporting Standards |
| FY | Financial year |
| GDS | Government Digital Service (UK) |
| GX | Great Expectations |
| HANA | SAP's in-memory database |
| HTTP / REST | Hypertext Transfer Protocol / representational state transfer |
| IDC | International Data Corporation |
| IMDA | Infocomm Media Development Authority (Singapore) |
| iPaaS | Integration platform as a service |
| ISO/IEC | International Organization for Standardization / International Electrotechnical Commission |
| ISSA | International Standard on Sustainability Assurance |
| ITIL | IT service management framework (formerly IT Infrastructure Library) |
| MCP | Model Context Protocol |
| MITRE ATLAS | MITRE's knowledge base of attack techniques against AI systems |
| NFR | Non-functional requirement |
| NHI | Non-human identity |
| NIST | National Institute of Standards and Technology (US) |
| NSW | New South Wales |
| OAT | Operational acceptance testing |
| OData | Open Data Protocol |
| ODP | Operational Data Provisioning (SAP) |
| OWASP | Open Worldwide Application Security Project |
| OWASP ZAP | Open Worldwide Application Security Project Zed Attack Proxy |
| PDF | Portable Document Format |
| QA | Quality assurance |
| RFC | Remote function call (SAP) |
| RPO / RTO | Recovery point objective / recovery time objective |
| S3 | Amazon Simple Storage Service |
| SDK | Software development kit |
| SHA-256 | Secure Hash Algorithm, 256-bit |
| SIT | System integration testing |
| SLI / SLO / SLA | Service level indicator / objective / agreement |
| SOC 2 | System and Organization Controls 2 |
| SSIS | SQL Server Integration Services |
| UAT | User acceptance testing |
| WCAG | Web Content Accessibility Guidelines |
| XBRL | eXtensible Business Reporting Language |
| YAML | YAML Ain't Markup Language |

Compiled 5 October 2026 by the research agent (Claude) from four research passes and a personal research wiki. Figures are dated at their source. Vendor statements are marked as vendor claims. Proposals that are not from a source say so. Re-check tool licences and product names every quarter. Station 03A, gate GA and the ninth workstream were added on 1 December 2026 from a fifth research pass (sources 171 to 193, read on 1 December 2026).
