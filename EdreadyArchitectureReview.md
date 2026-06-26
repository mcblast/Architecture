# Ed/Ready Architecture Review Packet

**Prepared for:** external architecture / career-positioning review  
**Prepared by:** Kal Ninov  
**Date:** 2026-06-26  
**Status:** Draft v0.1 — packaged from current repository docs and active PR #53

---

## 1. Review Objective

I am looking for review/comments on two connected things:

1. **Technical architecture credibility** — whether the current Ed/Ready architecture work, documentation, and PR direction represent a credible architecture/security contribution.
2. **Professional positioning** — what title/role signal best matches the work without overstating it.

Current candidate positioning:

> Architecture Associate / Platform Architecture Associate / Security & Lab Platform Architecture Associate

The work is not just code cleanup. It includes documentation structure, system overview work, lab platform architecture mapping, authorization-boundary design, org-scoped lab ownership, LTI launch boundaries, and Save Version architecture/security modeling.

---

## 2. Executive Summary

Ed/Ready is a cybersecurity education lab platform built around a Nuxt/Vue application, PostgreSQL/Drizzle data layer, Lucia authentication, organization-scoped access control, LTI/Open edX integration, Guacamole-based remote lab access, Socket.IO realtime events, and AWS/Pulumi lab lifecycle infrastructure.

My current contribution package has three main tracks:

1. **Repository orientation and documentation cleanup**
   - Created/updated contributor-facing docs, codemaps, environment/runbook docs, and current architecture maps.
   - Converted scattered or Obsidian-heavy material into GitHub-readable documentation.

2. **Lab platform architecture understanding**
   - Mapped the current system shape across frontend, backend, database, LTI, Guacamole, Socket.IO, AWS lifecycle, and Pulumi boundaries.
   - Produced or refreshed diagrams/docs for current lab session flow.

3. **Current PR #53 architecture/security work**
   - Adds a foundation for org-scoped lab ownership, org-scoped authoring, LTI-compatible launch controls, public lab adoption, creator/admin/owner authorization, and container-backed Save Version registration.
   - Separates current MVP implementation from future architecture cleanup issues.

Important caveat:

> This packet separates **current main-branch architecture** from **active PR architecture**. Some current docs still describe AMI-oriented lab versions, while PR #53 introduces the container-backed Save Version foundation.

---

## 3. Current System Overview

### High-level runtime shape

```text
Browser / Vue / Pinia
  -> Nuxt 3 app
  -> Nitro server routes and APIs
  -> PostgreSQL through Drizzle
  -> Lucia auth/session tables
  -> Socket.IO realtime events
  -> GuacamoleLite websocket bridge
  -> guacd
  -> lab target over RDP/SSH

Open edX or other LMS
  -> LTI 1.3 OIDC/LTI launch
  -> Express LTI sidecar using LTIJS
  -> Ed/Ready user/session bridge
  -> Nuxt app or lab launch route

Nuxt lab session flow
  -> app-side AWS lifecycle API client
  -> protected API Gateway lifecycle endpoint
  -> Lambda create/delete handlers
  -> EC2 lab instances
```

### Main application structure

```text
lab_platform/
├── assets/              # Styles and static frontend assets
├── components/          # Vue components
├── composables/         # Vue/Nuxt composables
├── layouts/             # Nuxt layouts
├── middleware/          # Nuxt route middleware
├── pages/               # Nuxt page routes
├── public/              # Public static files
├── server/
│   ├── api/             # Nitro API routes mounted under /api
│   ├── database/        # Drizzle schema and migrations
│   ├── plugins/         # Server startup plugins
│   ├── routes/          # Custom server routes such as lab session creation
│   ├── types/           # Server-side type declarations
│   └── utils/           # Server-side service/helper modules
├── stores/              # Pinia stores
└── utils/               # Shared/frontend utility code
```

### Current tech stack snapshot

| Area | Current stack |
|---|---|
| Frontend | Nuxt 3, Vue 3, Vue Router, TypeScript |
| UI | Nuxt UI, Tailwind CSS, FormKit Auto-Animate |
| State | Pinia, composables, local component state |
| Backend | Nuxt Nitro, Node.js server utilities and routes |
| Database | PostgreSQL, Drizzle ORM, Drizzle Kit |
| Auth | Lucia v2, password auth, Google OAuth support |
| Realtime | Socket.IO, optional Redis adapter |
| Remote lab access | GuacamoleLite + guacd |
| Billing | Stripe |
| Observability | Sentry module present, Plausible module present |
| LTI | LTIJS Express sidecar and related database tables |
| Infrastructure | AWS/Pulumi material in `pulumi_infra/` |

---

## 4. Current Architecture Boundaries

These are the important boundaries I am trying to preserve when working in the repo.

| Boundary | Rule |
|---|---|
| App vs infrastructure | Nuxt should call the configured lifecycle API, not directly create EC2 instances from UI/server code. |
| LTI vs Nuxt pages | LTI launch/deep-linking is handled by the Express/LTIJS sidecar; Nuxt pages provide app UI. |
| Guacamole vs lab target | Browser connects to GuacamoleLite/guacd, not directly to the lab target. |
| Docs vs code | Codemaps orient contributors; source files remain authoritative. |
| Current vs future | Roadmap ideas should not be documented as current app behavior unless implemented in code. |
| Auth boundary | Lab/session/versioning routes should validate app/session/org authorization server-side. |
| Tenant boundary | Org/lab authorization should be derived from stored ownership, not caller-supplied organization IDs. |

---

## 5. Lab Session Flow

The current lab launch/session path is documented as a GitHub-readable Mermaid flow.

### High-level flow

```mermaid
flowchart TD
    A[User launches lab from Lab Portal] --> B[Nuxt lab page / labland route]
    B --> C[labdisplay layout]
    C --> D[LabNavBar]
    C --> E[LabContentPanel]
    C --> F[LabMachineDisplay]

    A --> G[POST /createsession]
    G --> H[server/routes/createsession.ts]
    H --> I[server/utils/labSession.ts]
    I --> J[(Database lab_session record)]

    H --> K[AWS_INSTANCE_API_URL]
    K --> L[API Gateway]
    L --> M[Lambda TOKEN Authorizer]
    M --> N[createEc2Instance Lambda]
    N --> O[Tagged EC2 lab instance]
    N --> P[Guacamole connection data]

    H --> Q[Socket.IO session events]
    Q --> R[stores/lab-session.ts]
    R --> F

    S[POST /deletesession] --> T[server/routes/deletesession.ts]
    T --> U[deleteEc2Instance Lambda]
    U --> V[Terminate tagged EC2 instance]
    T --> W[Remove/close lab_session]
```

### Security boundary from PR #43

```mermaid
sequenceDiagram
    participant Nuxt as Nuxt server route
    participant Config as Runtime config
    participant API as AWS API Gateway
    participant Auth as Lambda TOKEN Authorizer
    participant Lambda as EC2 lifecycle Lambda

    Nuxt->>Config: Read AWS_INSTANCE_API_URL
    Nuxt->>Config: Read AWS_INSTANCE_API_TOKEN
    Nuxt->>API: POST lifecycle request with Authorization: Bearer token
    API->>Auth: Validate bearer token
    Auth-->>API: Allow or deny
    API->>Lambda: Invoke if authorized
    Lambda-->>API: Return EC2/session result
    API-->>Nuxt: Return response
```

---

## 6. Current PR #53 — Architecture/Security Package

**PR title:** `feat(lab): add org-scoped lab ownership and launch controls`  
**Status:** Open draft PR  
**Purpose:** Add the authorization and data-model foundation for org-owned labs, org-scoped authoring, LTI-compatible launch controls, and container-backed Save Version registration.

### PR summary

PR #53 adds the foundation for:

```text
org-owned lab definitions
org-scoped instruction authoring
org-scoped deliverable/question authoring
creator/admin/owner authorization
public lab adoption bridge for current LTI compatibility
LTI course/context to EdReady org binding
active/inactive management vs launch filtering
legacy lab backfill safety
managed immutable ECR image-version registration
```

### Security model

Save Version must not trust caller-supplied organization IDs.

Correct authorization flow:

```text
1. Load lab_definition by labId.
2. Read lab_definition.ownerOrgId.
3. Check caller role in that owner org.
4. Allow registration only for owner/admin/creator.
5. Insert lab_environment_version.
```

Allowed authoring/versioning roles:

```text
owner | admin | creator
```

The `creator` role is intended to be narrower than `owner`/`admin`: creators can create/edit/version labs, instructions, and deliverables, but should not receive broader organization-management privileges such as billing or unrestricted member administration.

### Selected model

The selected model separates canonical lab ownership from organization adoption.

```text
canonical lab definition
  -> owned by one org
  -> public/private visibility
  -> versioned through owner/admin/creator authorization

org_lab installation/adoption row
  -> lets another org enable/use a public lab
  -> does not transfer ownership
  -> does not make the adopting org able to edit canonical content
```

### Current adoption model

```text
public lab_definition -> org_lab row for adopting org
```

Public adoption does not transfer ownership. Adopted public labs may be launchable for an org, but they are not editable by that org unless the org owns the underlying `lab_definition`.

### Deferred future model

```text
public lab selected by org -> cloned into org-owned lab -> divorced from upstream
```

That model is intentionally deferred. PR #53 does not implement source-lab cloning, instruction/deliverable cloning, LTI navigation to cloned IDs, or automatic upstream-update streams.

---

## 7. Current PR #53 — Technical Scope

### Infrastructure

- Adds a Pulumi-managed ECR repository for lab images.
- Uses immutable image tags.
- Enables scan-on-push.
- Exports lab image repository name/URI.
- Does not add broad IAM permissions.

### Data model and migrations

Adds the selected global lab catalog + organization lab installation model:

- `lab_definition.ownerOrgId`
- `lab_definition.createdByUserId`
- `lab_definition.visibility`
- `lab_environment_version`
- `org_lab`
- `creator` org member/invitation role
- `lti_context_org`
- `lti_deep_link_state`

### Backend routes

Adds or updates:

- creator/admin/owner-gated `POST /api/labs/version`
- org-scoped lab definition routes under `/api/orgs/[slug]/labs/definition`
- org-scoped instruction routes under `/api/orgs/[slug]/labs/instruction`
- org-scoped deliverable/question routes under `/api/orgs/[slug]/labs/deliverable`
- launch boundary updates for `createsession` / `getsession`
- LTI deep-link and launch hardening

### Frontend integration

Updates the lab definition/instruction/admin/portal/lab execution surfaces so they use org-scoped routes and respect owned-vs-launchable lab boundaries.

### Explicitly not included

PR #53 intentionally does not include:

- frontend Save Version button
- AMI creation
- public SaveAMI exposure
- ECS task definition revision creation
- ECR push IAM expansion
- public catalog/adoption UI
- cohorts/groups/student assignment model
- full custom permission builder
- divorced public-lab clone/adoption implementation
- automatic upstream-update stream for cloned/forked labs
- independent LTI learner/course membership model

---

## 8. Known Follow-Up Architecture Issues

These were split out of PR #53 so the current PR remains a foundation slice instead of becoming an unbounded rewrite.

### Issue #56 — Move LTI public lab adoption into backend launch flow

Current PR #53 uses a lower-risk frontend prepare step during LTI lab launch. The cleaner future design is to move public-lab adoption/preparation into the backend LTI launch path before redirecting into the lab experience.

Target future shape:

```text
LTI launch request
-> validate LTI token/custom IDs
-> find/create local user
-> create/refresh app session
-> resolve user's default launch org
-> verify selected instruction/lab pair
-> if lab is public and not installed, adopt/prepare it server-side
-> redirect directly to /labland/{slug}/lab/{instructionId}/{labId}
```

### Issue #57 — Split lab definition list scopes for authoring and launch flows

PR #53 introduces an important distinction:

```text
owned labs
= editable/authorable by the org
= valid targets for creating instructions
```

```text
available labs
= launchable by the org
= includes adopted public labs
= not necessarily editable/authorable
```

Future cleanup should make this API intent explicit, such as:

```text
GET /api/orgs/:slug/labs/definition?scope=owned
GET /api/orgs/:slug/labs/definition?scope=available&activeOnly=true
```

or split endpoints:

```text
GET /api/orgs/:slug/labs/definition/manage
GET /api/orgs/:slug/labs/definition/launchable
```

### Issue #58 — Model LTI learner access separately from org membership

PR #53 currently enrolls bound-course LTI learners as normal `member` users in the bound Ed/Ready org because the existing labland/session path expects org membership.

Longer term, LTI learner access should probably be scoped to the LMS course/context and selected content, not broad org membership.

Possible model:

```text
lti_context_member
- lti_context_id
- user_id
- role: learner | instructor | teaching_assistant
- created_at
- updated_at
```

---

## 9. Documents / Artifacts Produced So Far

These are the most relevant artifacts to show for review.

### Current documentation / orientation work

- `docs/README.md` — project documentation entry point.
- `docs/documentation-inventory.md` — map of documentation structure and review status.
- `lab_platform/docs/README.md` — app-specific documentation entry point.
- `lab_platform/docs/CONTRIB.md` — contributor workflow and local development guidance.
- `lab_platform/docs/ENVIRONMENT.md` — runtime configuration reference.
- `lab_platform/docs/RUNBOOK.md` — operations, smoke-test, rollback, monitoring guidance.
- `lab_platform/docs/CODEMAPS/architecture.md` — app architecture overview.
- `lab_platform/docs/CODEMAPS/backend.md` — backend map.
- `lab_platform/docs/CODEMAPS/frontend.md` — frontend map.
- `lab_platform/docs/CODEMAPS/data.md` — data/schema map.
- `docs/01 - Main/016 - Lab Session Flow.md` — GitHub-readable lab session flow diagram.
- `docs/onboarding/Ed_ready_onboarding/` — 10-day onboarding material reviewed at high level.

### Current PR #53 design artifacts

- PR #53 description/body — architecture summary, security model, decisions, non-goals, validation checklist.
- `docs/03 - Architecture/Save Version Authorization Model.md` — Save Version authorization design.
- Migration files `0022` through `0025` — ownership/version/LTI binding/deep-link state model.
- Route/helper tests for security-sensitive read/write/launch modes.

---

## 10. RAG Lab Proposal Status

The educational RAG lab proposal is a separate design track from the current Ed/Ready platform PR.

Current honest status:

- The Ed/Ready platform architecture and PR #53 provide a plausible host platform for a future educational RAG/security lab.
- The RAG lab itself still needs its own reviewable blueprint.
- I should not represent the RAG lab as implemented in Ed/Ready unless/until it exists as repo docs, lab definition/instruction content, or a PR.

Recommended next RAG blueprint sections:

1. Learning objective — what the learner should understand after completing the lab.
2. Threat model — what RAG failure mode is being demonstrated.
3. Lab environment — services/containers/data needed.
4. Learner tasks — steps, prompts, exploit/defense workflow.
5. Deliverables — questions/answers/evidence collected by the platform.
6. Safety boundaries — synthetic data, no real secrets, no live target abuse.
7. Integration path — how the lab becomes an Ed/Ready lab definition/instruction/version.

---

## 11. Review Questions

These are the questions I want comments on.

### Architecture / technical review

1. Does the current architecture overview correctly separate app, database, LTI, Guacamole, Socket.IO, AWS/Pulumi, and lab lifecycle responsibilities?
2. Is the PR #53 ownership model sound for org-owned labs and public lab adoption?
3. Is the Save Version authorization flow strong enough, especially the decision to derive org authorization from `lab_definition.ownerOrgId` instead of trusting caller-supplied org IDs?
4. Is `creator` as an org-level role reasonable for the MVP, or should it become a lab-specific assignment sooner?
5. Are the deferred issues (#56, #57, #58) the right boundaries to split out of PR #53?
6. Are there security or tenancy risks I am missing in public lab adoption, LTI context binding, or launch/session flow?
7. Does the documentation package make the system easier to onboard into, or is it still too scattered?

### Career / title-positioning review

1. Based on this contribution package, what title is credible without overstating?
2. Is **Architecture Associate** too broad, or is it accurate if framed as platform/lab architecture support?
3. Would **Platform Architecture Associate**, **Security Lab Platform Associate**, or **Cloud Lab Platform Associate** be a stronger signal?
4. What title would best communicate: documentation, system mapping, authorization design, lab platform work, and current PR contribution?

---

## 12. Suggested Title Options

Ranked from safest to strongest:

1. **Technical Documentation & Platform Architecture Contributor**
   - Safest and most literal.
   - Strong for documentation/onboarding/system-map work.

2. **Platform Architecture Associate**
   - Good balance.
   - Signals architecture contribution without claiming senior architecture ownership.

3. **Security Lab Platform Architecture Associate**
   - Most specific to the work.
   - Strong if the team is comfortable with a longer title.

4. **Associate Systems Architect — Lab Platform**
   - Strongest signal.
   - Needs caution because “Architect” can sound heavier than the current responsibility level unless the team explicitly endorses it.

My current recommendation:

> **Platform Architecture Associate**

Alternative if they want the cybersecurity education angle visible:

> **Security Lab Platform Architecture Associate**

---

## 13. Short Message To Send With This Packet

> I packaged the current repo work into a short architecture review packet. It includes the current system overview, lab session flow, docs/artifacts produced so far, the active PR #53 architecture/security model, known follow-up issues, and the specific review questions I want feedback on.  
>  
> The RAG lab itself is still a separate design track, so I did not present it as implemented. I framed it as a proposed future lab that would need its own blueprint.  
>  
> Main things I want your comments on: whether the architecture/security direction is credible, whether the PR boundaries make sense, and what title/positioning best matches the work without overstating it.

---

## 14. Source Paths Checked

Repository: `hksomeJack/Ed-Ready`

Main docs reviewed:

- `docs/README.md`
- `docs/documentation-inventory.md`
- `docs/01 - Main/016 - Lab Session Flow.md`
- `lab_platform/docs/CODEMAPS/architecture.md`
- `lab_platform/docs/CODEMAPS/backend.md`
- `lab_platform/docs/CODEMAPS/data.md`

PR reviewed:

- PR #53 — `feat(lab): add org-scoped lab ownership and launch controls`
- PR file list, including `docs/03 - Architecture/Save Version Authorization Model.md`

Related follow-up issues reviewed:

- #56 — Move LTI public lab adoption into backend launch flow
- #57 — Split lab definition list scopes for authoring and launch flows
- #58 — Model LTI learner access separately from org membership
