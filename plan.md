# Security Advisory Process: Implementation Plan (TO BE REMOVED)

Basis for the issues and implementation work needed to run the process described in the handbook, section 6.4 ([`docs/vulnerability-management-and-coordinated-disclosure.md`](docs/vulnerability-management-and-coordinated-disclosure.md)).

Each task has an ID, the repo it lands in, what it involves, acceptance criteria and dependencies, so it can be turned directly into an issue.

## Outcomes

1. Advisories are tracked automatically from report to publication, visible in the current sprint, and owned by the rotating Security Chair.
2. Reporters are acknowledged automatically and all communication stays in the advisory.
3. An AI first pass assists triage without ever writing to the advisory or contacting the reporter itself.
4. Fixes are developed in the private fork, validated with the full `core` CI in private, and merged by a bot as one commit containing exactly the tested files, with a commit message written by the approver that doesn't reveal the vulnerability.
5. Advisories are published or closed only through gated workflows, with package names, patched versions, release notes and CVEs handled consistently, and any bypass caught by a nightly audit.
6. Nobody enters information in the tracking issue: it carries a title (GHSA ID and advisory title), the `Advisory status` field and labels only.
7. Until each workflow exists, the matching step is done manually following the same checks (see the note in the handbook).

## Repos and components

| Repo / scope | What changes |
|---|---|
| `openremote/handbook` | Process documentation (done); link fixes |
| `openremote/core` | `SECURITY.md`; reusable CI; rulesets on `main`; repo settings |
| `openremote/team-private` | All security automation: workflows, scripts, config, labels, issue template, environments |
| Organization `openremote` | Security bot GitHub App; `security-managers` team; `Advisory status` issue field; **All Projects** project |

## Where process data lives

The tracking issue holds no data beyond its title (`<GHSA ID>: <advisory title>`, both taken from the advisory), the `Advisory status` field and labels. Everything the workflows need is read from where it already exists:

| Data | Source |
|---|---|
| Advisory | Issue title starts with the GHSA ID; URL derived from it. The rest of the title mirrors the advisory's title (`summary`) |
| Status | The `Advisory status` issue field on the tracking issue (O5) |
| Acceptance date | Issue timeline: when `Advisory status` was first set to `Accepted` (it can return to `Accepted` after a new push, which must not reset the date) |
| Severity, CWE, affected packages, CVE | The advisory |
| Fix due date | Severity + acceptance date + working-day table |
| Embargo date | The latest embargo comment the bot posted on the advisory (`advisory-accept.yml`, then `advisory-embargo.yml`); default 90 days from when `Advisory status` was first set to `Accepted` (or `Won't fix`) |
| Acknowledgement sent | The bot's acknowledgement comment on the advisory |
| Validated commit and base | `security/validated` commit status on the fork commit (description holds the `core` base SHA, `target_url` the run) |
| Merged commit | The commit link (`https://github.com/openremote/core/commit/<sha>`) that the merge workflow adds to the advisory's references. It is private until publication and, unlike anything on the fork, which publishing deletes, it is kept afterwards. Fallback if S3 shows the API cannot add references: the SHA in the bot's merge comment on the advisory, in a fixed format |
| Release containing the fix | Derived: published release tags containing the commit |
| AI triage output | Workflow run summary and artifacts; run named `AI triage <GHSA ID>` |
| Approvals and attestations | Approval labels (`Approve won't fix`, `Approve publish`): who added them, from the issue timeline, checked against `security-managers` membership. Adding the label is the attestation. Merge approval: who ran `advisory-merge.yml`, with the commit message and attestation as inputs. Other inputs are `workflow_dispatch` inputs, kept with the run |
| Won't-fix approval | Issue timeline: who added `Approve won't fix` |
| Reporter's last comment | Advisory comments API |

## Process diagrams

### Advisory status

The tracking issue always carries the `ADVISORY ⚠️` label, and its `Advisory status` field holds one of these values. Only the security bot sets it. Edges show what moves it on. S11 records why this is an issue field rather than labels or a project status.

```mermaid
stateDiagram-v2
    state "Fix validated" as FixValidated
    state "Fix merged" as FixMerged
    state "Fix released" as FixReleased
    state "Won't fix" as WontFix
    state "Published (no fix)" as PublishedNoFix
    state "Not applicable" as NotApplicable

    [*] --> Triage : advisory-sync
    Triage --> Accepted : advisory-accept
    Triage --> WontFix : advisory-wont-fix
    Triage --> Duplicate : advisory-close
    Triage --> NotApplicable : advisory-close
    Accepted --> FixValidated : advisory-validate passes
    FixValidated --> Accepted : new push to fork
    FixValidated --> FixMerged : advisory-merge
    FixMerged --> FixReleased : release contains fix
    FixReleased --> Published : advisory-publish
    WontFix --> PublishedNoFix : advisory-publish
    Published --> [*]
    PublishedNoFix --> [*]
    Duplicate --> [*]
    NotApplicable --> [*]
```

### Implementation

Workflows in `openremote/team-private` are the blue boxes; steps people take are yellow.

```mermaid
flowchart TD
    classDef wf fill:#e8f0fe,stroke:#1a56db,stroke-width:2px
    classDef person fill:#fef3c7,stroke:#b45309

    subgraph S1["1. Intake"]
        R["Reporter submits advisory,<br/>or Security Chair enters an email report"]
        SYNC["advisory-sync<br/>hourly in working hours"]
        S1a["Tracking issue: ADVISORY label, status Triage<br/>All Projects, current sprint, unassigned"]
        S1b["Advisory: add security-managers team,<br/>post acknowledgement comment"]
        R --> SYNC
        SYNC --> S1a
        SYNC --> S1b
    end

    subgraph S2["2. Triage"]
        AI["advisory-ai-triage<br/>prepare, analyse (AI, no tokens), report (schema check)"]
        S2a["Run summary and artifacts,<br/>AI triaged label"]
        CH{"Security Chair reviews"}
        APPLY["advisory-ai-apply<br/>edit advisory or post reply"]
        ACC["advisory-accept (idempotent)<br/>check CVSS, CWE, packages against config<br/>request CVE, post embargo comment"]
        WF["advisory-wont-fix<br/>started by Approve won't fix label from a security manager<br/>sets status Won't fix"]
        CLOSE["advisory-close<br/>gate per outcome, comment, close advisory"]
        EMB["advisory-embargo<br/>reporter agreed, new date comment"]
        AI --> S2a
        S2a --> CH
        CH -->|"AI apply / AI send reply"| APPLY
        CH -->|"Fix"| ACC
        CH -->|"Won't fix"| WF
        CH -->|"Duplicate / Not applicable"| CLOSE
        CH -.->|"Split: new advisories for the others"| SYNC
        ACC -.-> EMB
    end

    subgraph S3["3-4. Fix and validation"]
        DEV["Developer pushes commits<br/>to the fork main branch"]
        VAL["advisory-validate<br/>fetch (bot token), checks and core CI (no secrets), report"]
        VOK["security/validated success on the fork commit<br/>records base commit and run link<br/>status Fix validated"]
        VKO["security/validated failure<br/>status Accepted"]
        DEV --> VAL
        VAL -->|"pass"| VOK
        VAL -->|"fail"| VKO
        VKO --> DEV
    end

    subgraph S5["5. Merge on release day"]
        MRG["advisory-merge<br/>run by a security manager who is not an author,<br/>with the commit message; status still valid, main unchanged"]
        M1["Bot pushes one commit to core main<br/>with exactly the validated files<br/>comment to reporter, status Fix merged"]
        MRG --> M1
    end

    subgraph S6["6. Release and publish"]
        REL["Release cut, sync finds a tag containing the fix<br/>status Fix released"]
        PUB["advisory-publish<br/>started by Approve publish label from a security manager<br/>set patched version, gate, publish, release notes"]
        P1["Status Published or Published (no fix)<br/>closing comment, tracking issue closed"]
        REL --> PUB
        PUB --> P1
    end

    subgraph S7["Ongoing"]
        AUD["advisory-audit<br/>nightly"]
        A1["Overdue label: triage, fix due, embargo<br/>drift outside workflows<br/>CVE follow-up, global advisory database check"]
        AUD --> A1
    end

    SYNC -->|"new advisory or reporter comment"| AI
    SYNC -->|"new fork head"| VAL
    ACC --> DEV
    VOK --> MRG
    M1 --> REL
    WF --> PUB

    class SYNC,AI,APPLY,ACC,WF,CLOSE,EMB,VAL,MRG,PUB,AUD wf
    class R,CH,DEV person
```

## Milestones

| Milestone | Delivers | Tasks |
|---|---|---|
| **M0 Spikes** | Confirms the platform assumptions the design depends on | S1–S11 |
| **M1 Foundations** | Bot, docs, labels, template, rulesets, `SECURITY.md`, test guidance, config | H1–H3, O1–O3, O5, C1–C3, C5, T1–T3 |
| **M2 Intake and acceptance** | Tracking issues, sprint placement, acknowledgement, acceptance, won't-fix approval, embargo changes | T4, T13, T14, T18 |
| **M3 Fix pipeline** | Validation and merge | C4, T5–T6 |
| **M4 Publish and close** | Release detection, publish and close gates, audit, reporting | T7–T10, O4, T15 |
| **M5 AI triage** | AI pass and reproduction, apply and reply, test set, report skill | T11–T12, T16–T17 |

M5 is independent of M3–M4 and can run in parallel once M2 is done.

---

## M0: Spikes (verify before building)

Run each against a dummy advisory on a throwaway public repo in the org (or on `core` with a clearly marked test advisory that is closed afterwards).

### S1. GitHub App access to temporary private forks
- **Question:** Can an org-installed GitHub App read, fetch from, and set commit statuses on an advisory's temporary private fork? Is the fork exposed via `private_fork` on `GET /repos/{owner}/{repo}/security-advisories/{ghsa_id}`?
- **Question:** Can the App, or an org admin, delete an advisory's fork (`DELETE /repos/{owner}/{fork}`)? Publishing deletes the fork, but closing does not: the fork of GHSA-r3h5-q32f-pf6q (`openremote/openremote-ghsa-r3h5-q32f-pf6q`, started by the reporter when they reported it) was still there five months after the advisory was closed. Its web page shows no **Settings**, although the API reports admin rights. If deletion needs the Administration: write permission, do not give it to the bot, as that would also let it change `core`'s settings and rulesets: deletion then stays manual (T9, T10).
- **Why it matters:** the `security/validated` commit status is where validation results live (no issue body).
- **Fallback:** a machine user added as an advisory collaborator, using a fine-grained token.
- **Done when:** documented answer, with the permissions required, and the fork of GHSA-r3h5-q32f-pf6q deleted.

### S2. Advisory comments API
- **Question:** Can the App list and add advisory comments through the REST comments API (public preview)? Is the author of each comment identifiable (needed to find the bot's embargo and acknowledgement comments and to detect reporter comments)? Rate limits?
- **Done when:** a comment posted and read back by the App; known limitations noted (no delete via API, confidential comments not returned).

### S3. Advisory updates and state changes through the API
- **Question:** Does `PATCH /repos/{owner}/{repo}/security-advisories/{ghsa_id}` accept `state: published` and `state: closed` from the App, and which fields can be updated (summary, description, `cvss_vector_string`, `cwe_ids`, `vulnerabilities` including `patched_versions`, `credits`, `collaborating_teams`)? Is CVSS 4 accepted? Can references be added (the merge workflow records the fix commit there, T6)?
- **Question:** Can the App request a CVE (`POST .../security-advisories/{ghsa_id}/cve`)?
- **Done when:** a test advisory updated, CVE requested, published (or closed) by the App.

### S4. Ruleset commit message restrictions
- **Question:** Are "metadata restrictions" (commit message must not match) available on `openremote/core` with the current plan? Do they apply to pushes by a bypassing App?
- **Done when:** a ruleset in Evaluate mode shows a matching test commit as a violation in Rule Insights.

### S5. Environment approvals in a private repo
- **Question:** Are environment "required reviewers" and "prevent self-review" available for `openremote/team-private` on the current plan?
- **Fallback:** approval by label, with the workflow checking that the labeller is in `openremote/security-managers` (timeline events API).
- **Result:** OpenRemote is on GitHub Team, where required reviewers are only available for public repositories. Approval is by label (T8, T18). Merge (T6) is approved by running the workflow instead, because the approver provides the commit message. Verified on 2026-12-07 (results in `Claude outputs/s5-results.md`):
  - The timeline and events APIs both report who added a label, and agree; `github.event.sender` matches the timeline actor.
  - Team membership returns `active` for members and 404 for non-members and unknown logins, so the check fails closed.
  - Removing and re-adding a label creates new events; adding a label that is already present creates no event and starts no run.
  - **`GITHUB_TOKEN` cannot read team membership** (404 even for an active member): every membership check must use the App token.
  - Timeline timestamps have 1-second resolution, so the latest event must be chosen by timeline order (or `id`), not `created_at`.
  - The org enforces SHA pinning for actions (`sha_pinning_required`).
  - Remaining: repeat the timeline and membership calls with an App installation token once O1 exists (part of O1's done-when).
- **Done when:** label approval verified end to end on a test issue.

### S6. LFS with the worktree flow
- **Question:** Using the commands in the handbook (step 3), does checkout work without `GIT_LFS_SKIP_SMUDGE`, and does pushing to the fork need `--no-verify`?
- **Done when:** the handbook snippet confirmed or corrected (H2).

### S7. Projects API with a GitHub App
- **Question:** Can the App add an issue from `team-private` to the org-level **All Projects** project and set the sprint iteration field (`addProjectV2ItemById`, `updateProjectV2ItemFieldValue`)? What is the iteration field's name and ID?
- **Done when:** a test issue placed in the current sprint by the App.

### S8. Finding CVEs and global advisories for our advisories
- **Question:** How can a job find (a) a CVE record that references one of our advisory URLs, and (b) global advisories in the GitHub Advisory Database describing OpenRemote vulnerabilities under another GHSA ID? Candidates: NVD API keyword search on the GHSA ID, CVE Services, `GET /advisories?affects=io.openremote:openremote-manager` and `?cve_id=`.
- **Done when:** a working query for each, tested against the cases in team-private #60 (for example GHSA-6ff4-4frc-r287 / CVE-2026-81679, GHSA-fv8q-rwj8-2c55 / CVE-2026-65009).

### S9. Supported ecosystems for npm and Docker
- **Question:** Which OpenRemote npm packages and Docker images can be listed as affected packages on an advisory, given the ecosystems the GitHub Advisory Database supports? Check how GHSA-976w-636w-jp76 records them.
- **Done when:** the allowed package list for T3 agreed.

---

### S10. Running single specs from another repo
- **Question:** Can `team-private` call `core`'s `unit-tests.yml` and `integration-tests.yml` with a bundle and a `--tests` filter, and how long does a single integration spec take (Keycloak and PostgreSQL start-up included)? Does the reproduction job work with egress limited to package and container registries?
- **Done when:** a single spec from the `test` module and one from `manager` run from `team-private` against a chosen ref, with timings recorded.

### S11. Tracking advisory status
- **Question:** Can an organization issue field hold the advisory status instead of labels, and can the bot set it?
- **Result: yes, use an issue field named `Advisory status`.** Tested on 2026-12-13 in `openremote/advisory-status-test`, with a test App holding only Issues: read/write (plus the automatic Metadata: read):
  - The App set the field with `POST /repos/{owner}/{repo}/issues/{issue_number}/issue-field-values`. No Contents permission was needed, although GitHub's docs mention push access.
  - Setting a new value replaced the old one, so there is always one status.
  - All four changes (two by the App, two by a person) started a workflow through `issues: field_added`, which fires for first values and updates. The payload has the new value, and the old one under `changes`.
  - The timeline recorded each change with time and actor (`Bot` or `User`): `issue_field_added` and `issue_field_changed` in REST; `IssueFieldAddedEvent` and `IssueFieldChangedEvent` in GraphQL, which also gave the old and new values.
  - Remaining: read the field history with the bot's own installation token (part of O1's done-when); the test read it with a user's login.
- **Why not the project's `Status` field (rejected):**
  - **It is shared.** **All Projects** has one `Status` field for all work, so the 11 advisory statuses would appear as options and board columns for every team.
  - **It belongs to the project item, not the issue.** Removing the issue from the project loses its status, and the process would depend on project membership.
  - **It cannot start a workflow.** GitHub Actions has no trigger for project item changes; they are only sent as an organization webhook (`projects_v2_item`), which would need a relay or polling.
  - A separate advisories project would fix only the first point. A custom project field would too, but GitHub's timeline event for project changes covers only `Status`, so the acceptance date and days in status would be lost.
- **Other options rejected:**
  - **Status labels** (the original design): work, but "exactly one" must be enforced in code and a project board cannot use individual labels as its columns. They remain the fallback.
  - **GitHub's built-in issue statuses** (public preview, November 2026): a fixed list (Backlog, Todo, In progress and so on) that does not fit the process.

## M1: Foundations

### `openremote/handbook`

#### H1. Fix links to the old section anchors
- Search the repo (including `versioned_docs`, sidebars, other pages) for links to the old 6.3/6.4 anchors ending in `-–-placeholder` and update them to `#6.3-coordinated-vulnerability-disclosure` / `#6.4-security-advisory-process`.
- **Done when:** the site builds with no broken anchor warnings.

#### H2. Update the handbook with spike outcomes
- Adjust step 3 (LFS/worktree) per S6, the package rules per S9 and the CVE follow-up per S8. (Approval by label from S5 is already in steps 5–6.)
- Remove the rollout note in 6.4 once M4 is complete.
- **Depends on:** S6, S8, S9.

#### H3. Enable Mermaid diagrams on the handbook site
- The site has no Mermaid support yet, so the status diagram in 6.4 renders as a code block.
- Add `@docusaurus/theme-mermaid` at the same version as `@docusaurus/core` in `package.json`, then in `docusaurus.config.ts` set `markdown: { mermaid: true }` and add `'@docusaurus/theme-mermaid'` to `themes`.
- **Done when:** the 6.4 status diagram renders in light and dark mode.

### Organization

#### O1. Create the security bot GitHub App
- Name, for example `openremote-security-bot`. Installed on `openremote/core` and `openremote/team-private` only.
- Repository permissions:
  - Contents: read/write (`core`: push to `main` and edit release notes; `team-private`: read)
  - Repository security advisories: read/write
  - Commit statuses: read/write (fork `security/validated` status)
  - Issues: read/write (`team-private`)
  - Actions: read (`team-private`: find AI triage runs and artifacts)
  - Metadata: read
- Organization permissions: Projects read/write; Members read (team membership checks; `GITHUB_TOKEN` cannot do these, per S5).
- Store `SECURITY_BOT_CLIENT_ID` (variable; `actions/create-github-app-token` has deprecated the App ID input) and `SECURITY_BOT_PRIVATE_KEY` (secret) in `team-private`. Tokens minted per job with `actions/create-github-app-token`, scoped to the repos the job needs.
- **Done when:** with an installation token, the S5 calls work: the issue timeline shows who added a label and who changed an issue field, with the field's old and new values, and `security-managers` membership returns `active` for a member and 404 for a non-member (closes the remaining checks in S5 and S11).
- **Depends on:** S1, S3, S7 (permissions confirmed).

#### O2. Teams and roles
- `openremote/security-managers` is the approving team (won't fix, merge, publish). Confirm its membership.
- Record the Security Chair rota process in Sprint Planning (no tooling needed).

#### O3. All Projects: sprint field
- Confirm the iteration field used for sprints and that future iterations are created ahead of time (the sync job needs a current iteration to exist).

#### O4. All Projects: Advisories view
- Add a saved view named **Advisories** to **All Projects**: filter `label:"ADVISORY ⚠️"`, board layout with `Advisory status` as the columns, showing labels, assignee and sprint.
- Gives security managers and stand-up a live status view with no code. Severity, due dates and trends come from the report (T15).
- **Done when:** the view shows every open advisory tracking issue in its current status.
- **Depends on:** O5 (field), T1 (labels), T4 (issues created by sync).

#### O5. `Advisory status` issue field
- An organization admin creates it under **Settings → Planning → Issue fields**: single-select, visibility **Restricted**, not pinned to any issue type so it stays out of other repos' issue sidebars. It counts towards the limit of 25 fields per organization.
- Options:
  - Fix path: `Triage`, `Accepted`, `Fix validated`, `Fix merged`, `Fix released`, `Published`
  - Won't fix: `Won't fix`, `Published (no fix)`
  - Not published (issue closed): `Duplicate`, `Not applicable`
- Store its ID as the `ADVISORY_STATUS_FIELD_ID` variable in `team-private`.
- When changing options through the API, send every existing option with its `id`: the list is replaced as a whole, and options sent without an `id` may be deleted and recreated. Deleting the field removes its values from every issue.
- **Done when:** the field can be added to a `team-private` issue and the variable is set.
- **Depends on:** S11.

### `openremote/core`

#### C1. Update `SECURITY.md`
The file already exists (core 3edacfe). Align it with handbook 6.3. In progress: [openremote/core#3724](https://github.com/openremote/core/pull/3724) (draft) adds the timelines, embargo, reporter fixes, and the reproduction and AI questions:
- Keep email (security@openremote.io) as a reporting channel (see D4).
- Move the reporter-facing content from handbook 6.3 here; 6.3 keeps a summary and links to it.
- Ask reporters to confirm they reproduced the issue themselves and whether AI was used (not the prompts; reports are not closed for being AI-generated, only as duplicate or not applicable).
- Invite a failing Spock test as the proof of concept (as a `git format-patch` attachment by email, or in the report), linking to the Tests section of `AGENTS.md` (C5) for how to write it.
- Add the timelines table (acknowledgement within one working day), the 90-day default embargo as the latest publication date, extensions by agreement, communication in advisory comments, and credits.
- Invite reporters to write the fix: they are added as a collaborator on the private fork, and the same rules apply.
- Reword "even when they share a theme" around its own rule of thumb (one change fixes everything = one report), matching the handbook.
- State the package naming used for affected products.
- Confirm private vulnerability reporting is enabled in repo settings.

#### C5. Test guidance in `AGENTS.md`, readable by all agents
- `core`'s `AGENTS.md` already has a Tests section (Spock, unit tests in `<project>/src/test/groovy`, integration tests in `test` only when a running manager is needed, container in `setupSpec`). Add the regression-test guidance there, phrased for every bug fix rather than for security fixes, so the public file does not describe how security fixes are made. Draft, to go after the `setupSpec` paragraph:

  > ### Regression tests for bug fixes
  >
  > Every bug fix includes a test that fails without the fix and passes with it. Write the test first and run it against the unfixed code to see it fail.
  >
  > - Extend the specification that already covers the area, if there is one, rather than adding a new one.
  > - Assert the correct behavior, not the faulty one: for example, that a request is rejected with 403, not that it succeeds.
  > - Use only APIs that already exist, so the test compiles against the code before the fix.
  > - When the bug lets data reach someone who should not see it, create a distinctive marker value (an asset, attribute value or temporary file) that only the rightful party can read, and assert that it does not appear in the response.
  > - Name feature methods after the expected behavior, such as `"a user cannot read the users of another realm"`.

- Under "Running tests", add how to run a single specification: `./gradlew :<project>:test --tests '<fully qualified spec class>'` (`:test:test` for integration tests).
- The handbook (6.4 "Reproduction") links to this section instead of repeating it, and keeps only the security-specific rules.
- **Done when:** merged to `core`; an agent asked to write a regression test in a fresh checkout follows the guidance.

#### C2. Rulesets on `main`
- **Ruleset A (existing branch protection):** remove human bypass actors; add the security bot App as the only bypass actor.
  - Before changing, check whether product owners rely on bypass for other operations (releases, hotfixes) and agree an alternative (D3).
- **Ruleset B (new), no bypass actors:** commit message must not match `(?i)(ghsa-[0-9a-z]{4}-|cve-\d{4}-\d+)`.
  - Start in Evaluate mode for two weeks, review Rule Insights, then set Active.
- **Depends on:** O1, S4.

#### C3. Squash merge message setting
- Set the default squash commit message to "Pull request title" so CVE IDs in Dependabot PR bodies don't trip ruleset B.

### `openremote/team-private`

#### T1. Labels
Manage labels as code (`.github/labels.yml` plus a sync workflow) so they can't drift.

| Group | Labels |
|---|---|
| Type (permanent, on every tracking issue) | `ADVISORY ⚠️` (existing label, kept as is) |
| AI | `AI triaged`, `AI rerun`, `AI apply`, `AI send reply` |
| Approval (added by a security manager, removed by the workflow) | `Approve won't fix`, `Approve publish` (merge is approved by running T6) |
| Audit | `Overdue` |
| Report | `Report` (only on the pinned report issue, T15) |

Status is not a label: it is the `Advisory status` field (O5).

Migration from the labels used by the current template:

| Current | New |
|---|---|
| `ADVISORY ⚠️` | Keep unchanged; it stays on every tracking issue |
| `Publishable` | Remove; replaced by the `Advisory status` matching each issue's current state |
| `Duplicate` | Set `Advisory status` to `Duplicate`, then remove the label |
| `Split` | Keep on past issues as a record only: a split no longer closes the advisory. Set their `Advisory status` from the advisory's state, as for other issues |
| `Rejected` | Set `Advisory status` to `Not applicable`, then remove the label |

- One-off migration script, run with the bot's token so that the audit does not report its changes: add `ADVISORY ⚠️` to every security advisory issue, open or closed, that lacks it, and convert the outcome labels as above on open and closed issues. Then, for each open tracking issue, set `Advisory status` from the advisory's state (published → `Published` or `Published (no fix)`; closed → by its old outcome label; draft/triage → `Triage` or `Accepted` by the chair's judgement), rename it to `<GHSA ID>: <advisory title>`, and add it to **All Projects**. Existing issue bodies are left as history.

#### T2. Replace the issue template
`.github/ISSUE_TEMPLATE/security-advisory.md` (team-private #57) is a manual checklist that conflicts with the new process: outcome labels, an **Outcome** field and **Target release** in the body, discussion in issue comments, and assignment to `security-managers`.

- **Replace it with a minimal template** used only when the sync job is unavailable: title `GHSA-xxxx-xxxx-xxxx: <advisory title>`, label `ADVISORY ⚠️`, no assignees, and a body that is an HTML comment pointing to handbook 6.4 (so nothing renders and nothing is filled in). Issue templates cannot set issue fields, so the sync job sets the status when it next runs (T4).
- **Move every checklist item** to where it is now enforced, so nothing is lost:

| Current checklist item | Now handled by |
|---|---|
| Advisory read in full, checked for content that must not be published | Publish dispatch input (attestation) |
| Covers one vulnerability; no other advisory covers it | AI duplicate check (T11); Security Chair at triage |
| Issue reproduced, by whom, against what | Spock reproduction test from AI triage (T11) or written by the Chair; how it was reproduced is an input on the accept dispatch (T13); manual reproductions posted on the advisory |
| Outcome recorded, label applied | `Advisory status` (T13, T9, T18) |
| Reporter informed of the outcome | Accept and close workflows post the comment |
| Target release recorded | Dropped: releases are on demand; fix due date derived |
| Affected product and version range, package naming | Accept gate (T13) and publish gate (T8), against the allowed package list (T3) |
| CVSS score agreed with the team | Accept gate checks vector is set; Security Chair attests on the accept dispatch |
| CVE requested | Accept workflow requests it (T13) |
| Duplicate: surviving advisory recorded, reporter credited | Close workflow inputs and gate (T9) |
| Split: advisories recorded, reporter credited | Security Chair's comment on the original advisory listing the new ones; publish gate checks credits (T8) |
| Rejected: reason recorded | Close workflow reason input, posted on the advisory (T9) |
| Test written, fix pushed, branch up to date, checks pass | Validation (T5) |
| Squashed | Merge workflow squashes the fork's commits (T6) |
| Changes reviewed | Merge approval by a non-author security manager (T6) |
| Advisory text reviewed internally | Publish approval (T8) |
| Related issues checked | Merge dispatch input (attestation) |
| Fix merged by `security-managers` | Merge workflow (T6) |
| Release published containing the fix | Release detection (T7) |
| Patched version set | Publish workflow sets it from the release (T8) |
| Release notes describe the fix | Publish workflow adds the advisory to the release notes (T8) |
| Release notes updated with the CVE link | Audit adds it once the CVE is assigned (T10) |
| Superseded or duplicate advisories closed | Close workflow (T9); audit flags leftovers (T10) |

#### T3. Shared foundations
- Composite action `.github/actions/bot-token` wrapping `actions/create-github-app-token`.
- Composite action `.github/actions/fetch-fork`: given a GHSA ID, resolves the fork, fetches public `core` `main` and the fork's `main`, and outputs a git bundle artifact. This is the only place fork credentials are used.
- Helper module (`scripts/lib/`) for: find tracking issue by GHSA ID (title starting with `<GHSA ID>:` among issues labelled `ADVISORY ⚠️`, so the lookup still works after the advisory title changes); build the issue title (`<GHSA ID>: <summary>`, truncated to GitHub's 256-character limit); set `Advisory status` with `POST .../issue-field-values` (not `PUT`, which replaces the issue's other field values too); read the current status and its history from the timeline (who set it and when, and when a value was first set); read label timeline and find who currently holds a label (latest `labeled` event with no later `unlabeled`, chosen by timeline order or event `id`, not `created_at`, which has 1-second resolution); check `security-managers` membership with the App token (404 = not a member; actors of type `Bot` are never approvers); read the bot's latest embargo comment; working-day arithmetic.
- `config/packages.yml`: allowed ecosystems and package names (`io.openremote:openremote-manager`, `-agent`, `-model`, `-container`, plus npm/Docker per S9).
- `config/restricted-commit-pattern.txt`: the commit message pattern, referenced by the handbook.
- Concurrency groups per GHSA ID (`concurrency: advisory-${{ inputs.ghsa_id }}`) so workflows can't overlap for one advisory.
- Pin every `uses:` to a full commit SHA, including `actions/create-github-app-token`: the org enforces this (`sha_pinning_required`), so unpinned workflows will not run.

---

## M2: Intake and acceptance

### T4. `advisory-sync.yml`
- **Trigger:** `schedule` hourly during working hours (for example `0 7-17 * * 1-5`, UTC), plus `workflow_dispatch`. Not every 30 minutes, which would be about 1,440 billed runs a month in a private repository. The acknowledgement target is one working day to match.
- **For each advisory on `openremote/core`** (`GET /repos/openremote/core/security-advisories`; use the org-level endpoint if advisories on other repos are in scope):
  1. **Advisory in `triage` or `draft` state with no tracking issue** (`draft` covers advisories the team creates, for email reports and splits):
     - Create the issue (title `<GHSA ID>: <advisory summary>`, label `ADVISORY ⚠️`, empty body) and set `Advisory status` to `Triage`.
     - Add to **All Projects** and set the sprint to the iteration whose date range includes today (GraphQL). Leave unassigned.
     - Add `openremote/security-managers` as a collaborating team on the advisory.
     - Post the acknowledgement comment (template in `templates/acknowledgement.md`) unless the bot has already posted one.
     - Dispatch `advisory-ai-triage.yml` (once M5 exists).
  2. **New reporter comment** newer than the latest AI triage run for that GHSA ID, while status is `Triage`: dispatch `advisory-ai-triage.yml` again.
  3. **Fork head changed** (status `Accepted` or `Fix validated`, and the fork's head commit has no `security/validated` status): set status `Accepted` and dispatch `advisory-validate.yml`.
  4. **Title changed:** the advisory's summary differs from the tracking issue title after the GHSA ID (edited by the Security Chair, the reporter, or `AI apply`) → update the issue title. The GHSA ID prefix never changes.
  5. **Tracking issue with no status** (created from the template, or a run that stopped part-way): set `Advisory status` to `Triage` and complete the remaining steps for a new advisory.
  6. **State drift:** advisory published or closed outside the workflows → left to the audit (T10).
- **Done when:** a new test advisory gets a tracking issue in the current sprint, the team as collaborator and an acknowledgement within one run; reruns are idempotent.
- **Depends on:** O1, O3, O5, T1, T3, S2, S7.

### T13. `advisory-accept.yml`
- **Trigger:** `workflow_dispatch` (inputs `ghsa_id`, `embargo_until` optional date, `severity_agreed` boolean, `reproduction` choice: `spock` | `manual`).
- **Idempotent:** every step checks whether it has already been done and skips it, so re-running with any inputs after a successful run changes nothing. Changing the embargo is T14's job, not this workflow's.
- **Steps:**
  1. Status must be `Triage` or `Accepted`; anything else fails without changes.
  2. Gate: `severity_agreed` ticked; `reproduction` given; CVSS 4 vector and at least one CWE set; affected packages set, each on the allowed list with a vulnerable range. With `manual`, the run summary reminds the Chair to post the reproduction steps on the advisory.
  3. Request the CVE (`POST .../cve`) unless a CVE ID is set or a request is already pending (S3: confirm the API exposes a pending request).
  4. If the bot has not yet posted an embargo comment: post one (template `templates/embargo.md`) with `embargo_until`, or 90 days from the acceptance date, in a fixed format the helper can parse.
  5. If status is `Triage`: set `Accepted`. The acceptance date (when `Accepted` was first set) is what the 90-day default and fix due date count from.
- **Done when:** a test advisory is accepted with a CVE requested and an embargo comment; a second run makes no API writes.
- **Depends on:** T3, S2, S3.

### T14. `advisory-embargo.yml`
- **Purpose:** extends the embargo. The embargo date is the latest publication date: a released fix is published without moving it, so the date is never brought forward.
- **Trigger:** `workflow_dispatch` (inputs `ghsa_id`, `embargo_until` required date, `reporter_agreed` boolean).
- **Steps:**
  1. Status must be `Accepted`, `Fix validated`, `Fix merged`, `Fix released` or `Won't fix`; anything else fails without changes.
  2. Gate: `reporter_agreed` ticked; `embargo_until` is later than the current embargo date. If the reporter does not respond, the date is not changed.
  3. If the bot's latest embargo comment already shows `embargo_until`, stop without changes.
  4. Otherwise post a new embargo comment with the new date (same template and format as T13). The latest bot embargo comment is the embargo date from then on.
  5. If the issue has `Overdue` only because of the embargo date, remove it.
- **Done when:** a date change posts one comment; re-running with the same date posts nothing; the audit and publish gate use the new date.
- **Depends on:** T13.

### T18. `advisory-wont-fix.yml`
- **Trigger:** `issues: labeled` with `Approve won't fix` on a tracking issue. Adding the label is the approval.
- **Approval check:** the person who added the label is an active member of `openremote/security-managers` (checked with the App token); otherwise stop and post the reason in the run summary.
- **Steps:**
  1. Status must be `Triage`; anything else fails without changes.
  2. Set status `Won't fix`.
  3. Always (`if: always()`): remove `Approve won't fix`. The timeline keeps the record of who approved.
- **Done when:** a security manager's label sets the status; a label added by anyone else is removed and the status is unchanged.
- **Depends on:** O5, T1, T3, S5.

---

## M3: Fix pipeline

### C4. Reusable test workflows in `openremote/core`
- `core` already has `unit-tests.yml` (`./gradlew test -x :test:test`) and `integration-tests.yml` (`./gradlew :test:test`, with Keycloak and PostgreSQL from `profile/dev-testing.yml`), both callable with `workflow_call`. Extend them rather than adding a new CI definition.
- New inputs:
  - `artifact-name`: restore the repo from a git bundle artifact instead of `actions/checkout`, then fetch LFS objects from public `openremote/core`.
  - `tests`: optional Gradle `--tests` filters, to run only named specs.
  - `allow-failure`: report the result (JUnit XML uploaded as an artifact) instead of failing the job, for the fail-before step and reproduction runs.
- **No secrets and no publishing** when called this way. Verify by reviewing every step that uses `secrets.*`.
- **Done when:** normal PR CI still passes; a call from `team-private` with a bundle runs both suites; a call with `tests` runs only the named spec and returns its result.

### T5. `advisory-validate.yml`
- **Trigger:** `workflow_dispatch` (inputs `ghsa_id`, `no_test_reason` optional), dispatched by sync.
- **Test exception:** when `no_test_reason` is set, the run must be started by an active member of `openremote/security-managers` (`github.actor` and `github.triggering_actor`, checked with the App token); the test-presence check and `fail-before` are skipped and the reason is written to the run summary. Sync never sets it.
- **Jobs:**
  1. `fetch` (bot token): `fetch-fork` action → bundle artifact; outputs `fork_sha`, `base_sha` (current public `main`). Sets a `pending` `security/validated` status on `fork_sha`.
  2. `checks` (no token):
     - `git merge-base fork base == base` (based on current `main`; any number of commits).
     - Author and committer names of every commit in `base..fork` do not match `config/restricted-commit-pattern.txt`. Commit messages are not checked, as they never reach `main` (T6 writes the message).
     - No changes under `.github/`.
     - At least one Spock spec added or changed (`test/src/test/groovy/**`, `*/src/test/groovy/**`), or a UI test for a UI-only issue.
     - No GHSA or CVE IDs anywhere in the diff (`(?i)(ghsa-[0-9a-z]{4}-|cve-\d{4}-\d+)`).
     - No new LFS pointers.
  3. `fail-before` (no token): build a bundle of `base` plus only the test files changed in `base..fork`; run just those specs through C4 with `tests` and `allow-failure`. Require that they compile and that at least one feature fails. A compile failure fails validation with "the test must compile against main".
  4. `ci`: `uses:` C4's `unit-tests.yml` and `integration-tests.yml` with the fork bundle. Everything must pass, including the specs from step 3 (pass after). No secrets passed.
  4. `report` (bot token, `if: always()`):
     - Set `security/validated` on `fork_sha`: `success` or `failure`, description `base <base_sha>`, `target_url` the run.
     - On success: status `Fix validated`. On failure: `Accepted`.
- **Done when:** a compliant test fix of several commits is validated; each rule rejects a crafted bad commit; a fix whose test passes without the fix is rejected.
- **Depends on:** C4, T3, T4, S1.

### T6. `advisory-merge.yml`
- **Trigger:** `workflow_dispatch` with inputs `ghsa_id`, `commit_message` (one line) and `related_checked` (boolean: related issues and the variant analysis have been checked). Running it is the approval. Not a label, because the approver provides the commit message.
- **Approval checks** (App token): `github.actor` and `github.triggering_actor` (they differ when someone re-runs a run) are both active members of `openremote/security-managers`, and neither is the author of any commit in `base..fork`. A commit whose author has no linked GitHub account stops the merge, so the check fails closed. Otherwise stop and give the reason in the run summary.
- **Steps:**
  1. Require status `Fix validated` and `related_checked` ticked.
  2. `commit_message` is not empty, is at most 72 characters and does not match `config/restricted-commit-pattern.txt`.
  3. Re-fetch the fork head; require a `success` `security/validated` status on it, and that public `main` equals the base SHA in its description. If `main` moved: stop with instructions to rebase (sync will revalidate).
  4. Squash: `git commit-tree ${fork_sha}^{tree} -p ${base_sha} -m "$COMMIT_MESSAGE"`. The tree is the validated one, so the files on `main` are exactly those tested. Author: the author of the fork's commits, with `Co-authored-by:` trailers for any others (their names are already checked in T5); committer: the bot.
  5. Push: `git push https://x-access-token:${TOKEN}@github.com/openremote/core.git ${squash_sha}:refs/heads/main` (no `--force`; rejected if `main` moved).
  6. Add `https://github.com/openremote/core/commit/<squash_sha>` to the advisory's references (S3), so the commit is recorded on the advisory and survives the fork's deletion at publication.
  7. Post `templates/merged.md` on the advisory (release and publication follow shortly). Status `Fix merged`.
- **Done when:** a validated fix of several commits lands on `main` as one commit whose tree equals the validated head's; runs by a non-member, by one of the authors, with a restricted word in the message, after `main` moved, and a re-run by someone else are all refused; the advisory references the merged commit.
- **Depends on:** T5, C2, S5.

---

## M4: Publish and close

### T7. Release detection
- Part of `advisory-sync.yml`: for each issue in `Fix merged`, take the merged `core` commit from the advisory's references and check published releases on `core` for a tag containing it (`GET /repos/openremote/core/compare/{sha}...{tag}`, status `ahead` or `identical`).
- On match: status `Fix released`.

### T8. `advisory-publish.yml`
- **Trigger:** `issues: labeled` with `Approve publish` on a tracking issue. Adding the label is the approval and confirms the advisory text contains nothing that must not be published.
- **Approval check:** the person who added the label is an active member of `openremote/security-managers` (checked with the App token); otherwise stop. The label is always removed at the end (`if: always()`).
- **Steps:**
  1. Status must be `Fix released` or `Won't fix`; anything else fails without changes.
  2. For `Fix released`: find the release containing the fix and set `patched_versions` on each affected package to its version.
  3. Gate script `scripts/publish-gate` checks, printing a pass/fail checklist to the run summary:
     - All: CVSS 4 vector; at least one CWE; CVE requested or assigned; affected packages on the allowed list with vulnerable ranges; reporter in credits (or opt-out noted in the advisory); description has non-empty `Impact`, `Patches`, `Workarounds`, `References`. The embargo date is not checked: it is the latest publication date, not the earliest.
     - `Fix released`: patched version set for each package and outside the vulnerable range; the advisory references the fix commit (added by T6).
     - `Won't fix`: `Approve won't fix` was added by a security manager (timeline, including after the label's removal), so setting the field by hand is not enough; no patched version; `Workarounds` states that no fix is planned.
  4. On pass: PATCH `state: published`; append the advisory link to the release notes (fix only); post `templates/published.md`; status `Published` or `Published (no fix)`; close the tracking issue.
- **Depends on:** T7, T3, S3, S5.

### T9. `advisory-close.yml`
- **Trigger:** `workflow_dispatch` (inputs `ghsa_id`, `outcome` = `duplicate` | `not-applicable`, `reason` (choice: not reproducible, out of scope, intended behaviour, not exploitable in a supported configuration, upstream issue), `url` (upstream link), `related_ghsas` (the primary advisory, for a duplicate)).
- Gate per outcome: duplicate → primary advisory exists and credits the reporter; not applicable → reason given (and URL for upstream). Splits are not closed: the original continues with one vulnerability (handbook 6.4, triage decisions).
- On pass: post the outcome on the advisory from a template (neutral wording, including the reason and related advisories), PATCH `state: closed`, delete the private fork if there is one, whatever it holds: it may hold a reporter's copy or a reproduction attempt, and anything worth keeping has been posted on the advisory or moved to the primary advisory's fork first (if S1 shows the bot cannot, the run summary asks an org admin to delete it and the audit tracks it), set status `Duplicate` or `Not applicable`, close the tracking issue.

### T10. `advisory-audit.yml`
- **Trigger:** nightly schedule.
- **Flags** (adds `Overdue` to the tracking issue; for an advisory with no tracking issue, creates it as the sync job would and adds `Overdue`):
  - Advisories with no tracking issue.
  - Published advisories whose tracking issue is not `Published` or `Published (no fix)`, and closed advisories whose tracking issue is not `Duplicate` or `Not applicable` (changed outside the workflows).
  - `Triage` for more than 10 working days.
  - Past the fix due date (severity from the advisory + acceptance date from the timeline).
  - Past the embargo date (latest bot embargo comment, or 90 days from acceptance).
  - Accepted advisories with no CVE requested.
- **Leftover forks:** lists closed advisories whose private fork still exists, in the run summary and the report (T15), for an org admin to delete.
- **Manual status changes:** lists tracking issues whose `Advisory status` was last set by anyone other than the bot, in the run summary and the report (T15). Turn this on once every workflow that sets a status is live, as statuses are set by hand until then.
- **Follow-up on published advisories:**
  - No CVE three weeks after publication: search for a CVE record referencing the advisory (S8) and report candidates for the Security Chair to assign.
  - CVE assigned since publication: append it to the release notes.
  - Global advisories describing an OpenRemote vulnerability under another GHSA ID (S8): report them for a manual "suggest improvements" follow-up.

### T15. Advisory report: `scripts/report` and `advisory-report.yml`
- **One report generator** (`scripts/report`), reusing the T3 helpers and T10's calculations, with Markdown and `--json` output. The workflow and the skill (T16) both call it, so numbers are computed in one place.
- **Data sources:** the same as the audit: advisories API, `Advisory status` and its timeline, the bot's embargo comments, releases, and the S8 CVE / global advisory database queries. Nothing is stored in tracking issues.
- **Contents:**
  - **Open advisories:** one row each with GHSA ID, summary, severity, status, days in status, assignee, fix due date, embargo date, `Overdue` flag.
  - **This period:** received; accepted; published (fix / no fix); closed by outcome (duplicate, not applicable).
  - **Against targets:** days from report to triage outcome (target 10 working days); days from acceptance to release by severity against the fix targets (10 / 30 / 60 working days); embargo dates missed.
  - **Follow-ups:** published without a CVE after three weeks; global advisory database entries not matching ours; anything changed outside the workflows.
- **Trigger:** weekly `schedule` (before the sprint review or management meeting), plus `workflow_dispatch` with inputs `period` (for example `last-7d`, `last-30d`, `YYYY-MM`) and `snapshot` (boolean). On-demand runs restricted to `security-managers` (membership check on `github.actor`, with the App token).
- **Outputs:**
  - Overwrites the body of one pinned issue, **Security advisory report**, in `team-private` (labelled `Report`, not `ADVISORY ⚠️`; it is not a tracking issue, so the no-content rule does not apply). One stable link for security managers.
  - Writes the same report to the run summary.
  - With `snapshot` (and on the first scheduled run of each month), commits `reports/YYYY-MM.md`, kept as evidence for the handbook's evidence register and performance evaluation.
- **Done when:** a scheduled run and a manual run both update the pinned issue; figures match a manual count on the test advisories; a monthly snapshot is committed.
- **Depends on:** T10, T3, S8.

---

## M5: AI triage

### T11. `advisory-ai-triage.yml`
- **Trigger:** `workflow_dispatch` (from sync), and `issues: labeled` with `AI rerun` (remove the label at start). `run-name: AI triage ${{ inputs.ghsa_id }}`.
- **Jobs:**
  1. `prepare` (bot token, read-only scope): export advisory JSON and comments to an artifact; check out public `core` `main` and list recent release tags.
  2. `analyse` (AI, **no GitHub token**, `permissions: {}`):
     - Egress restricted to the model API only (for example `step-security/harden-runner` with `egress-policy: block`, or a self-hosted runner with firewall rules).
     - Inputs: advisory artifact, `core` checkout, build, `config/packages.yml`. Model API key as the only secret.
     - Prompt and tool configuration versioned in `ai/triage/`. Report text clearly delimited as untrusted.
     - Writes a candidate reproduction following the Tests section of `core`'s `AGENTS.md` (C5), which the agent reads from the checkout. The triage prompt adds only the security-specific rules from handbook 6.4 "Reproduction" (no GHSA/CVE IDs or attack descriptions in code).
     - A second, adversarial pass challenges the classification and the test (does it really demonstrate the reported issue?).
     - Outputs: `report.md`, `classification.json`, `reply.md`, `proposed-advisory.json`, `repro/` (spec files plus a manifest of module, path and spec class).
  3. `reproduce` (no AI, no secrets, egress limited to Maven/Gradle and container registries): run the candidate spec through C4 with `tests` and `allow-failure` against current `main` (a failing assertion means *reproduced*), then against release tags newest first until it no longer reproduces or no longer compiles. Output `reproduction.json`: outcome per ref (*reproduced*, *not reproduced*, *inconclusive*) and the earliest reproducing release.
  4. `report` (bot token, no AI):
     - Include `reproduction.json` in the summary; when it found an earliest reproducing release, show it next to the proposed vulnerable range.
     - Validate `proposed-advisory.json` against a JSON schema allowing only: `summary`, `description`, `cvss_vector_string`, `cwe_ids`, `vulnerabilities[].package`, `vulnerabilities[].vulnerable_version_range`, `vulnerabilities[].patched_versions`, `credits`; packages must be on the allowed list.
     - Write the report and a diff against the current advisory to the run summary; upload outputs as artifacts; add `AI triaged`.
- **Done when:** for a known past advisory, the run produces a spec that fails on the vulnerable release and passes on the fixed one.
- **Depends on:** T4, T3, C4, S10; decision D2.

### T12. `advisory-ai-apply.yml`
- **Trigger:** `issues: labeled` with `AI apply` or `AI send reply`.
- Check the labeller is the assignee (Security Chair) or a security manager.
- Find the latest successful `AI triage <GHSA ID>` run and download its artifacts.
- `AI apply`: re-validate `proposed-advisory.json` against the schema and PATCH the advisory.
- `AI send reply`: post `reply.md` as an advisory comment.
- Remove the label. Never runs a model.

### T17. Triage test set
- A known-outcome set built from the existing advisories (published, duplicates, closed), with the human outcome, CVSS vector, CWE, affected range and, for fixed ones, the fix commit.
- A workflow that runs T11 against the set (using the vulnerable and fixed releases) whenever the prompts, skill or model change, and reports agreement on classification, CVSS, CWE, reproduction and affected range.
- **Done when:** a baseline is measured and the security managers have agreed the level at which AI suggestions are relied on.
- **Depends on:** T11.

### T16. `advisory-report` skill (optional)
- A Claude Code / Codex skill in `team-private` (for example `.claude/skills/advisory-report/SKILL.md`) for on-demand questions and briefings ("what is at risk of missing its embargo?", "summarise this month for the management review").
- The skill runs `scripts/report --json` (T15) for every number and date, and only writes narrative and answers on top of it; it never counts or computes from raw API data itself, so its output always matches the report.
- Runs locally for someone with read access to `team-private` and the advisories (`gh` authenticated as a security manager); read-only, no writes.
- **Depends on:** T15; decision D2 (embargoed advisory data is sent to the model provider).

---

## Cross-cutting

- **Security of the automation itself:** no `pull_request_target`; minimal `permissions:` per job; bot tokens scoped per job to the repos needed; jobs that run fork code or AI never hold tokens; actions pinned by SHA; CODEOWNERS on `team-private/.github/` and `config/` requiring security-manager review.
- **Testing:** a test harness that runs each workflow's scripts against recorded API fixtures, plus an end-to-end dry run on a dummy advisory per milestone.
- **Observability:** every workflow writes a run summary; failures mention the tracking issue's assignee in the run summary and the `Overdue` path, without adding content to the issue.
- **Docs:** a `team-private/docs/security-automation.md` runbook: how to run each workflow manually, how to recover from a failed merge or publish, how to rotate the App key.

## Open decisions

| # | Decision | Owner | Blocks |
|---|---|---|---|
| D2 | Model provider, key handling, retention for embargoed content | Security managers | T11, T16 |
| D3 | Alternative for operations that currently rely on product-owner bypass of `main` | Product owners | C2 |
| D4 | Keep email as a reporting channel (currently in `SECURITY.md` and handbook 6.3) or GitHub only | Security managers | C1 |
| D5 | Whether EU Cyber Resilience Act reporting applies and who files | Product owners / legal | Handbook 6.4 |
| D6 | Self-hosted runners for `team-private`, for cost and privacy. Jobs that run fork code or AI need an ephemeral runner per job | Security managers / operations | T4, T5, T11 |
