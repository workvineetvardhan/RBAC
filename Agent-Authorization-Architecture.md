# [COMPANY_NAME] | Authorization for people and AI agents

**Architecture proposal · v1.0 · 17 December 2026**  
Audience: identity, platform, application, data protection and assurance teams. Examples use fictional identifiers. Requirements are design controls, not claims of deployed behavior or compliance.

## 1. Executive summary

An employee can ask an agent to perform work without giving it the employee's entire account. The platform makes three distinct decisions: **who may start a task, which agents may participate, and what exact action may occur on which data for which audience**. Starting a conversation grants no business action. Alice can ask Company Assistant to summarize HR data via HR Agent and Report Agent. Eve can start the same assistant but cannot use that route to obtain HR data.

Spring Security handles employee sign-in through corporate SSO with MFA. Identity Sync maps SCIM groups to local roles. Each agent has a registered owner, workload, key, lifecycle state, role and versioned profile. Token Service authenticates each participating workload and issues short-lived, sender-constrained credentials for one audience. It preserves the employee as subject, records acting agents in order and never transfers one agent's authority to the next. Nightly Reconciler runs under its own strictly bounded service identity.

Tool Gateway is the only route from an agent to business effects. It derives the action from a typed tool contract, loads the actual object and asks a deterministic Policy Decision Point (PDP) to intersect permissions and evaluate current context. PostgreSQL enforces a second boundary on rows. High-risk actions need an independent human's single-use approval of the exact change. Some operations, including payroll approval, are never available through agents. A model can suggest a tool call; it cannot attest identity, widen access, approve a change or receive a credential.

The first deployment uses Java 21, Spring Boot 3, Spring Security, Nimbus JOSE + JWT, PostgreSQL, Redis and AWS KMS. A local rule chain keeps policy testable and replaceable. Audit Store records decisions and separate execution outcomes, including the verified chain and policy version. If identity, permission, data classification, required approval or durable decision recording cannot be established, the platform does not execute. This intentionally favors confidentiality and integrity over uninterrupted automation.

## 2. Assumptions and open questions

| Topic | Working decision | Confirm before production |
|---|---|---|
| Topology | One enterprise tenant `acme`, 500 employees, 10 growing to 50 agents; tenant keys mandatory from day one | Separate accounts, databases and keys per regulated tenant? |
| Identity | Okta OIDC + phishing-resistant MFA, SCIM 2.0 provisioning, event notifications and reconciliation. Internal Spring Authorization Server issues platform tokens | Verify IdP assurance values, event delivery, directory freshness and deactivation SLA |
| Hosting | AWS EKS in one approved EU region, three availability zones; regional Bedrock endpoint, AWS KMS | Confirm model region, retention, DPA, subprocessors and recovery region |
| Trust | Corporate browser and chat entry via backend for frontend (BFF); separate human console for administration and approval | Which chat providers can attest current membership and external guests? |
| Data | HR records are Confidential unless labeled Restricted; payroll is Restricted. Finance payments are Confidential | Data owners sign field classifications, residency, aggregation thresholds and permitted model inputs |
| Risk | Any payment submission requires independent finance approval; example USD limit $10,000 per rolling 24 hours per applicable counter | Confirm FX, per-beneficiary controls, separation of duties and exceptional limits |
| Downstream | Business owners supply versioned objects, conditional commands and idempotency; no unconstrained database or network tools | Which systems can verify authorization at commit, and which require manual handoff? |
| Assurance | SOC 2 evidence and GDPR minimization, purpose limitation, retention and deletion controls are in scope | Legal basis, DPIA, audit retention and rights-request exceptions need DPO approval |

**Protocol boundary.** Use OAuth 2.1-style authorization code with S256 PKCE (RFC 7636), OIDC and OAuth security BCP (RFC 9700). OIDC login is not consent to act. The internal authorization server owns grants, RFC 8693 exchange, audience and actor semantics; no dependency on a provider implementing recursive exchange. RFC 7523 client assertions authenticate workloads; RFC 9449 DPoP binds access tokens to a sender. Spring Authorization Server needs custom grant providers and validators for this profile. SCIM provisions identities; it is not a login protocol.

## 3. System context — C4 level 1

```mermaid
flowchart LR
    Alice["Alice · HR Manager"]
    Bob["Bob · Support Engineer"]
    Carol["Carol · Finance Analyst"]
    Dave["Dave · IT Admin"]
    Eve["Eve · Support Intern"]
    IdP["Okta · SSO, MFA, SCIM"]
    subgraph Platform["Company agent platform"]
        Edge["Employee and approval interfaces"]
        Company["Company Assistant"]
        HR["HR Agent"]
        Support["Support Agent"]
        Finance["Finance Agent"]
        Report["Report Agent · agents only"]
        Night["Nightly Reconciler · autonomous"]
        Gate["Tool Gateway"]
    end
    Model["Amazon Bedrock · suggestions only"]
    Systems["HRIS, ticketing, ledger, payments, mail and document stores"]
    Alice & Bob & Carol & Dave & Eve --> Edge
    Edge <-->|"SSO and provisioning"| IdP
    Edge --> Company & HR & Support & Finance
    Company --> HR & Support & Finance
    HR & Finance --> Report
    Company & HR & Support & Finance & Report & Night --> Gate
    Gate -->|"Authorized business operations"| Systems
    Gate <-->|"Approved, minimized model context"| Model
```

Arrows show possible communication, not entitlements. `AgentInvocationService` checks each entry and edge; `AbstractToolGateway` mediates business tools, retrieval, model egress and delivery. Dave uses a separate human console for administration. The scheduler starts Nightly Reconciler without borrowing Dave's identity.

## 4. Containers — C4 level 2

```mermaid
flowchart TB
    IdP["Okta"] -->|"SCIM and events"| Sync["Identity Sync"]
    UI["BFF and human console"] <-->|"OIDC + PKCE"| IdP
    UI --> Inv["Invocation broker and scheduler"]
    UI --> AS["Authorization Server / Token Service"]
    Inv --> Runtime["Agent runtimes · one workload identity per agent"]
    Runtime -->|"Child request"| Inv
    Runtime -->|"Client assertion and exchange"| AS
    Runtime -->|"DPoP task"| GW["Tool Gateway and isolated adapters"]
    Inv & AS & GW --> Catalog["Agent Catalog and registry"]
    Inv & AS & GW --> PDP["Policy Decision Point · embedded library"]
    AS --> Vault["Token Vault · encrypted grants and references"]
    UI --> Approval["Approval Service"]
    GW --> Approval
    Sync & Catalog & Vault & Approval & AS & GW --> DB[("PostgreSQL · RLS and transactional outbox")]
    AS & GW & Inv --> Redis[("Redis · replay, budgets, caches")]
    AS & Vault & Runtime --> KMS["AWS KMS · distinct key policies"]
    Inv & AS & GW & Approval & Sync --> Audit["Audit Store · durable intake"]
    Audit --> WORM[("Immutable archive")]
    GW --> Model["Bedrock"]
    GW --> Tools["Business APIs and data stores"]
```

| Container | Responsibility and trusted state |
|---|---|
| BFF / human console | Spring Security OIDC client; keeps tokens server-side, rotates opaque `Secure`, `HttpOnly`, `SameSite` sessions, checks CSRF and step-up. Console uses a separate client and audience. |
| Invocation broker / scheduler | `AgentInvocationService` accepts typed intents, allocates a root budget, checks direct and child rights. `ScheduledTaskRevalidator` creates fresh runs. |
| Agent runtimes | `AbstractAgentRuntime` isolates each job's context. A trusted credential sidecar holds sender keys and talks to Token Service. Model receives only allowed content and tool schemas. |
| Authorization Server / Token Service | Spring Authorization Server with Nimbus verification, grant ledger, exchange handlers, revocation epochs and DPoP validation. Only issuer trusted by Tool Gateway. |
| Catalog / registry | `AgentCatalog` returns discoverable profiles; `AgentRegistry` is authoritative for state, owner, client keys, role links and allowed inbound edges. Discovery never authorizes. |
| Tool Gateway / PDP | Spring Boot resource server and typed adapters; in-process `PolicyEngine` returns decisions and mandatory obligations. No agent network route to business APIs. |
| Identity Sync / Approval Service | Separate writers for identity state and signed-off action bindings. Gateway commits consumption through a restricted database function, not a remote check followed by a write. |
| Token Vault / KMS | Vault stores encrypted grant material and one-use handoffs; KMS controls signing and envelope keys. Callers receive audience-specific results, never another principal's private key. |
| PostgreSQL / Redis | PostgreSQL is authoritative for grants, status, approvals, durable limits and execution. Redis accelerates immutable lookups and coordinates short-lived replay and rate windows; it cannot grant access. |
| Audit Store | Append-only decision journal, local transactional outbox, immutable archive and restricted search projection. `AuditLogger` correlates issuance, decisions, approvals and outcomes without recording token strings. |

## 5. Components — C4 level 3

### 5a. Authentication and delegation

```mermaid
flowchart LR
    BFF["Spring Security OIDC client"] --> Login["LoginService"]
    SCIM["SCIM endpoint"] --> Sync["IdentitySyncService"]
    Sync --> Map["GroupRoleMapper"]
    Map --> Roles["RoleStore"]
    Sync --> Rev["GrantRevocationService"]
    Client["Agent credential sidecar"] --> Auth["AgentAuthenticator"]
    Auth --> Keys["KeyManager"]
    Auth --> Reg["AgentRegistry"]
    Login & Auth --> TS["TokenService"]
    TS --> DM["DelegationManager"]
    DM --> Vault["TokenVault"]
    DM --> Roles
    Rev --> Vault
    TS --> Keys
    Filter["Spring Security resource filter"] --> Valid["TokenValidator"]
    Valid --> Keys
    Valid --> Rev
```

`LoginService` validates state, nonce, issuer, callback URI, code verifier and ID-token audience/signature/assurance. `AgentAuthenticator` matches assertion, registered client and authenticated workload. `TokenValidator` uses different validation profiles for client assertions, internal access tokens and DPoP proofs. No ID token, external access token or client assertion is a Tool Gateway credential.

### 5b. Authorization

```mermaid
flowchart TB
    Invoke["AgentInvocationService"] --> Catalog["AgentCatalog"]
    Invoke --> Engine["FailClosedPolicyEngine"]
    Exchange["DelegationManager"] --> Engine
    Gateway["AbstractToolGateway"] --> Loader["ResourceLoader"]
    Gateway --> Engine
    Engine --> Chain["RuleChainPolicyEngine"]
    Chain --> Rules["Ordered PolicyRule instances"]
    Rules --> Resolve["PermissionResolver"]
    Resolve --> Store["RoleStore"]
    Rules --> Guard["ResourceGuard"]
    Rules --> Router["ApprovalRouter"]
    Rules --> Usage["UsageCounter"]
    Rules --> Breaker["DenialCircuitBreaker"]
    Engine --> Log["AuditLogger"]
    Gateway --> Commit["ExecutionCoordinator"]
    Commit --> Approval["ApprovalService"]
    Commit --> Usage
    Commit --> Log
```

`PolicyRule` checks are read-only. `ApprovalRouter` selects a route; the gateway opens a request only after every non-approval check passes. `ExecutionCoordinator` owns final rechecks, reservations, consumption and idempotency. A policy `ALLOW` alone is not a receipt for a successful write.

### 5c. Runtime and gateway

```mermaid
flowchart LR
    Runtime["AbstractAgentRuntime"] --> A2A["AgentToAgentClient"]
    A2A --> Broker["AgentInvocationService"]
    Runtime --> Sidecar["Credential sidecar"]
    Sidecar --> Validator["TokenValidator"]
    Validator --> Gateway["AbstractToolGateway"]
    Gateway --> Registry["ToolRegistry"]
    Gateway --> Hasher["ActionHasher"]
    Gateway --> Loader["ResourceLoader"]
    Gateway --> PDP["PolicyEngine"]
    Gateway --> Coord["ExecutionCoordinator"]
    Coord --> Handler["ToolHandler"]
    Handler --> Systems["Business system"]
    Handler --> Labels["LabelPropagator"]
    Labels --> Egress["EgressGuard"]
    Egress --> Target["Model, private UI or verified channel"]
```

`ToolRegistry` exposes only versioned, schema-validated operations. The model never sees the sidecar protocol. `EgressGuard` checks both outbound arguments and returned content, including intermediate handoffs and streams before release. Denied delivery does not undo an earlier write; `AuditLogger` records both results.

## 6. RBAC model

`RoleStore` expands only same-tenant, same-kind, acyclic inheritance. `PermissionResolver` unions allowed permissions within one principal after explicit denies, then intersects **across** principals. A missing mapping contributes nothing. A deny at any layer wins. Roles grant capabilities, not object ownership. `ResourceGuard` applies current department, assignment, purpose, tenant, ACL and clearance.

### People, groups and direct invocation

`GroupRoleMapper` keys mappings by tenant, IdP issuer and immutable external group ID; friendly aliases below are illustrative. `Employee` grants `kb:read` and `agent:invoke:company`. Every listed person has `Employee` plus the mapped role. The department roles add `agent:invoke:hr`, `agent:invoke:support` or `agent:invoke:finance` as shown. There is no wildcard invocation.

| Human / SCIM group alias | Additional role | Clearance | Company | HR | Support | Finance | Report | Nightly |
|---|---|---|---|---|---|---|---|---|
| Alice / `g-hr-mgr` | HRManager | C | yes | yes | — | — | — | — |
| Bob / `g-support-eng` | SupportEngineer | C | yes | — | yes | — | — | — |
| Carol / `g-fin-analyst` | FinanceAnalyst | C | yes | — | — | yes | — | — |
| Dave / `g-it-admin` | ITAdmin | I | yes | — | — | — | — | — |
| Eve / `g-support-intern` | SupportIntern | I | yes | — | yes | — | — | — |

`AgentInvocationService` requires direct invocation permission for the root and department entitlement for **every** department hop, including indirect calls. Sub-agents require an inbound edge instead of direct human invocation. Only a registered workload schedule may start `nightly`. `GroupRoleMapper` ignores unknown groups, quarantines ambiguous mappings and removes lost grants on replacement. `IdentitySyncService` tracks source version, rejects stale updates and reconciles snapshots; unconfirmed membership never creates a grant. `GrantRevocationService` increments epochs on changes. Role administration is not a way to change one's own roles.

### Agents and inbound edges

| ID / display name | Type / role | Accountable owner | Clearance | `callable_by` agent IDs | Human entry |
|---|---|---|---|---|---|
| `company` / Company Assistant | ORCHESTRATOR / AssistantRole | Workplace platform lead | C | none | Employee |
| `hr` / HR Agent | DEPARTMENT / HRRole | HR systems lead | C | `company` | HR |
| `support` / Support Agent | DEPARTMENT / SupportRole | Service desk lead | C | `company` | Support |
| `finance` / Finance Agent | DEPARTMENT / FinanceRole | Finance systems lead | C | `company` | Finance |
| `report` / Report Agent | SUB_AGENT / ReportRole | Analytics lead | C | `hr`, `finance` | never |
| `nightly` / Nightly Reconciler | AUTONOMOUS / ReconcilerRole | Controller | C | none | never |

`AgentRegistry` stores accountable principal IDs, not just titles. Only ACTIVE, owned profiles with valid credentials are eligible. `DelegationManager` checks both caller outbound configuration and target `callable_by` on every edge. No implicit transitive edges. `ToolRegistry` separately limits which **current** agents can execute each tool: `company` can execute only knowledge lookup itself; HR, Support and Finance execute their domain tools; only `report` renders reports. An orchestrator may carry a delegable capability without being an executor.

### Effective role capability matrix

`Y` means a capability ceiling, not automatic access. `—` means absent. I = Internal, C = Confidential. Columns: `K` = `kb:read`, `H` = `hr:read`, `T` = `ticket:read`, `U` = `ticket:update`, `L` = `ledger:read`, `P` = `payment:submit`, `R` = `report:render`, `N` = `ledger:reconcile`. `P` always requires approval. `N` compares and writes discrepancies to an isolated staging table; it cannot move money.

| Principal role (including Employee for humans) | K | H | T | U | L | P | R | N | Human-only administration |
|---|---|---|---|---|---|---|---|---|---|
| Employee | Y | — | — | — | — | — | — | — | — |
| HRManager | Y | Y | — | — | — | — | Y | — | — |
| SupportEngineer | Y | — | Y | Y | — | — | — | — | — |
| SupportIntern | Y | — | Y | — | — | — | — | — | — |
| FinanceAnalyst | Y | — | — | — | Y | Y | Y | — | — |
| ITAdmin | Y | — | — | — | — | — | — | — | `user:manage`, `agent:admin` |
| AssistantRole | Y | Y | Y | Y | Y | — | Y | — | — |
| HRRole | — | Y | — | — | — | — | Y | — | — |
| SupportRole | — | — | Y | Y | — | — | — | — | — |
| FinanceRole | — | — | — | — | Y | Y | Y | — | — |
| ReportRole | — | — | — | — | — | — | Y | — | — |
| ReconcilerRole | — | — | — | — | Y | — | — | Y | — |

`RoleStore` rejects direct and inherited agent grants of `user:manage`, `role:assign`, `policy:edit`, `agent:admin` and `payroll:approve` at write time; `HumanOnlyRule` independently rejects them at runtime. `ToolRegistry` does not publish these actions. Separate, human-only AccessAdministrator, PolicyPublisher and PayrollApprover roles hold the latter restricted duties as appropriate; none is implied by ITAdmin. The approval console also reserves `payment:authorize` for a separate human FinanceApprover outside the example five. Approval never grants a missing permission.

**Worked boundaries.** Alice's HR Agent reads authorized fields with `hr:read` and creates a labeled, audience-bound input. Report Agent can render that input with `report:render` only after `ResourceGuard` rechecks Alice's source ACLs and the artifact's explicit processing ACL for all agents; it cannot open the HR database. Bob may update tickets in his assigned queue. Eve may read only assigned Internal tickets. Carol must invoke Finance Agent directly to submit a payment: AssistantRole lacks `payment:submit`. Dave cannot read HR by administering an agent.

## 7. Key flows

Method names refer to §10. `AuditLogger.record` wraps every entry, rejection, exchange and policy result, including early validation errors; diagrams omit repetitive calls. An arrow returning a token to an agent means **to its trusted sidecar**, never a prompt.

### 7a. Employee sign-in and invocation

```mermaid
sequenceDiagram
    actor Alice
    participant B as LoginService
    participant I as Okta
    participant T as TokenService
    participant V as AgentInvocationService
    participant P as PolicyEngine
    participant D as DelegationManager
    Alice->>B: signIn()
    B->>I: authorize(code, S256 challenge, state, nonce, MFA)
    I-->>B: redirect with single-use code
    B->>I: token(code, verifier, registered redirect URI)
    I-->>B: ID token and authentication evidence
    B->>B: validateLogin(response)
    B->>T: issueUser(login)
    T-->>B: internal user token in server session
    Alice->>B: Ask Company Assistant for HR report
    B->>V: invoke(session, company, intent)
    V->>P: evaluate(INVOKE, Alice, company)
    alt Missing agent:invoke:company or inactive identity
        P-->>V: DENY
        V-->>B: Access denied
    else Eligible
        V->>D: authorize(session, company, intent)
        D->>D: verifyConsent(grant, intent)
        D-->>V: one-use root handoff bound to company
        V-->>B: task ID
    end
```

`DelegationManager` verifies an existing administrator pre-consent envelope **and** Alice's current rights, or obtains a user grant via the internal authorization endpoint with code + PKCE, exact resource, scopes and expiry. Without either, return `CONSENT_REQUIRED`, not a task. `TokenVault` stores the resulting reference; the BFF never gives a user token to a runtime.

### 7b. Agent authentication with `private_key_jwt`

```mermaid
sequenceDiagram
    participant C as HR credential sidecar
    participant K as KeyManager
    participant T as TokenService
    participant A as AgentAuthenticator
    participant R as AgentRegistry
    participant X as Redis
    C->>K: sign(hrKey, assertionInput)
    K-->>C: ES256 signature
    C->>T: token(grant, client_assertion, DPoP proof)
    T->>A: authenticate(assertion, workload, proof)
    A->>R: requireActive(acme, hr)
    R-->>A: approved client, workload and key IDs
    A->>K: verificationKey(issuer, kid)
    A->>A: verifyAssertion(assertion, profile)
    A->>X: SET assertion and proof replay IDs NX with TTL
    alt Invalid, reused or replay state unavailable
        A-->>T: invalid_client or invalid_dpop_proof
    else Verified
        A-->>T: AgentPrincipal and sender thumbprint
        T->>T: processGrant(request)
    end
```

`AgentAuthenticator` authenticates the client for that request; it does not decide what grant is permitted. `KeyManager` restricts signing to the registered Kubernetes workload via AWS workload identity. Separate keys sign client assertions, DPoP proofs and authorization-server tokens.

### 7c. Delegation and tool-token exchange

```mermaid
sequenceDiagram
    actor Bob
    participant B as AgentInvocationService
    participant S as Support credential sidecar
    participant T as TokenService
    participant D as DelegationManager
    participant V as TokenVault
    participant P as PolicyEngine
    participant G as AbstractToolGateway
    Bob->>B: invoke(session, support, read ticket 42)
    B-->>S: bound handoff reference
    S->>T: exchange(subject_token, audience, ticket:read, assertion, proof)
    T->>T: authenticate client as in 7b
    T->>D: exchange(client, request)
    D->>V: redeem(reference, support)
    V-->>D: subject, grant, task, parent ceiling, lineage
    D->>P: evaluate(EXCHANGE, approved context)
    P-->>D: ALLOW narrow scope or DENY
    D-->>T: issuance context for Bob acting via Support
    T->>T: issueTask(context)
    T-->>S: DPoP access token, ticket:read, 180 seconds
    S->>G: execute(envelope, ticket.get, 42)
```

On denial `TokenService` issues nothing. The RFC 8693 request uses `grant_type=urn:ietf:params:oauth:grant-type:token-exchange`, `subject_token_type=urn:ietf:params:oauth:token-type:access_token`, `requested_token_type=urn:ietf:params:oauth:token-type:access_token`, one `audience` and explicit `scope`. The subject token is an **opaque AS-issued, exchange-only access token** (one use, ≤30 s), scoped to the intended redeemer, task and sender binding. It is not a business token. The broker verifies workload and proof-key registration before handoff. Actor identity comes from authenticated client plus server ledger; no caller-provided actor history. `TokenService` returns `issued_token_type`, `token_type=DPoP`, `expires_in` and granted `scope`, never a task refresh token.

### 7d. Tool authorization and execution

```mermaid
sequenceDiagram
    participant S as Support sidecar
    participant G as AbstractToolGateway
    participant V as TokenValidator
    participant R as ToolRegistry
    participant L as ResourceLoader
    participant P as FailClosedPolicyEngine
    participant C as ExecutionCoordinator
    participant H as ToolHandler
    participant A as AuditLogger
    S->>G: execute(envelope, ticket.update, 42)
    G->>V: validate(envelope, expectedAudience)
    G->>R: resolveAndNormalize(call)
    G->>L: load(context, normalizedCall)
    G->>P: evaluate(request)
    P->>P: IdentityRule, SessionRule, ChainRule, InvocationRule
    P->>P: ToolRule, HumanOnlyRule, IntersectionRule
    P->>P: ObjectRule, ClearanceRule, InformationFlowRule
    P->>P: BudgetRule, RiskRule, ApprovalRule
    P->>A: record(decision, chain, policyVersion)
    alt Missing control, unknown result or explicit denial
        G-->>S: DENY with safe reason and decision ID
    else Approval required
        G-->>S: PENDING, no handler call
    else All checks pass
        G->>C: commit(request, decision)
        C->>C: revalidate under lock and reserve limits
        C->>H: handle(authorizedCommand)
        C->>A: record(outcome)
        G->>G: authorizeOutput(result, audience)
        G-->>S: permitted fields only
    end
```

`TokenValidator`, `ToolRegistry` and `ResourceLoader` failures short-circuit to an audited denial before PDP entry. `ObjectRule` also applies to list/search predicates and create targets (parent container and proposed labels). The sequence shows a local write; §11 defines the external-command variant.

### 7e. Alice → Company Assistant → HR Agent → Report Agent

```mermaid
sequenceDiagram
    actor Alice
    participant B as AgentInvocationService
    participant C as Company Assistant
    participant H as HR Agent
    participant R as Report Agent
    participant T as TokenService
    participant G as AbstractToolGateway
    Alice->>B: invoke(session, company, HR report)
    B-->>C: root handoff for company
    C->>T: exchange(company assertion, root handoff, broker audience)
    T-->>C: broker token, act company, H and R ceiling
    C->>B: invokeChild(company proof, hr, intent)
    B->>B: checkEdge(company, hr) and Alice HR eligibility
    B-->>H: new handoff for hr only
    H->>T: exchange(hr assertion, handoff, gateway audience)
    T-->>H: hr:read task, act hr over company
    H->>G: execute(hr.read, authorized cohort)
    G-->>H: labeled report input reference
    H->>T: exchange(hr assertion, fresh sibling handoff, broker audience)
    T-->>H: broker token with report:render only
    H->>B: invokeChild(hr proof, report, input reference)
    B->>B: checkEdge(hr, report) and depth 3
    B-->>R: new handoff for report only
    R->>T: exchange(report assertion, handoff, gateway audience)
    T-->>R: report:render task, act report over hr over company
    R->>G: execute(report.render, input reference)
    G-->>Alice: privately deliver authorized report
```

`DelegationManager` tracks a task tree: HR's node inherits `{hr:read, report:render}` from the approved parent. The two HR exchanges are **siblings** drawn from that node via `nextHandoff`, each with fresh client proof. The read token cannot mint a render token. Broker tokens authorize routing only, and their scopes bound what can descend. `AgentToAgentClient` presents the caller's broker token only to the broker. It never forwards a parent token to a child. `ChainRule` rejects a fourth agent, repeated ID, unregistered edge or inconsistent ledger.

### 7f. High-risk action and bound approval

```mermaid
sequenceDiagram
    actor Carol
    participant F as Finance Agent
    participant G as AbstractToolGateway
    participant A as ActionHasher
    participant R as ApprovalRouter
    participant S as ApprovalService
    actor Reviewer as Independent FinanceApprover
    participant C as ExecutionCoordinator
    Carol->>F: Request USD 850 payment to vendor 73
    F->>G: execute(payment.submit, canonical draft)
    G->>A: hash(request)
    G->>R: route(request, HIGH)
    R-->>G: independent finance reviewer with fresh MFA
    G->>S: request(binding, route)
    G-->>F: PENDING, no payment
    Reviewer->>S: approve(id, humanSession, displayedHash)
    S->>S: verify role, step-up, independence, expiry and exact draft
    F->>G: execute(fresh envelope, same draft, approvalId)
    G->>G: recompute hash and repeat full policy
    G->>C: commit(request, decision)
    C->>S: consume(binding, transaction)
    C->>C: reserve amount and enqueue one idempotent command
    C-->>G: committed command ID
    G-->>Carol: Accepted for dispatch, not yet settled
```

`ActionHasher` computes SHA-256 over RFC 8785 canonical JSON **after** versioned schema validation, defaults, currency/minor-unit normalization and server-side recipient resolution. Bind tenant, subject, ordered actors, grant, root task, operation ID, purpose, tool and schema versions, permissions, all material arguments, object and beneficiary versions, amount, currency, output destination, policy version and authorization epochs. Exclude volatile token IDs and the approval ID. `ApprovalService` stores that digest with reviewer, authentication time, expiry (10 minutes), nonce and state. The console renders the exact normalized action from immutable storage. Any difference, expiry, lost eligibility or prior use blocks execution. A still-valid grant can fund fresh credentials for the same task; approval cannot extend a grant.

### 7g. Autonomous client credentials

```mermaid
sequenceDiagram
    participant J as ScheduledTaskRevalidator
    participant N as Nightly Reconciler
    participant T as TokenService
    participant P as PolicyEngine
    participant G as AbstractToolGateway
    J->>J: revalidate(schedule, runTime)
    J-->>N: approved run ID and ledger partition
    N->>T: clientCredentials(assertion, proof, runId, ledger:reconcile)
    T->>P: evaluate(AUTONOMOUS, nightly, runId)
    P-->>T: approved service ceiling
    T-->>N: sub agent:nightly, no act, gateway audience
    N->>G: execute(ledger.reconcile, assigned partition)
    G->>P: evaluate(TOOL, service context)
    P-->>G: ALLOW staging write only
    G-->>N: discrepancy batch ID
```

`TokenService` enables `client_credentials` only for registered autonomous profiles and approved runs. `IdentityRule` never treats a missing user as autonomous fallback. `ObjectRule` uses the service's own ACL. `InvocationRule` forbids person impersonation, inbound agent delegation and child calls for this profile. `RiskRule` prohibits autonomous high-risk writes.

### 7h. Offboarding and revocation

```mermaid
sequenceDiagram
    participant I as Okta
    participant S as IdentitySyncService
    participant R as GrantRevocationService
    participant DB as PostgreSQL
    participant V as TokenVault
    participant B as BFF and agent runtimes
    participant G as AbstractToolGateway
    I->>S: authenticated SCIM active=false for Bob
    S->>R: revoke(acme, bob, departure)
    R->>DB: disable principal, bump epoch, revoke grants and write outbox
    DB-->>R: commit authoritative denial
    R->>V: invalidate(bob)
    R-->>B: publish revocation, close sessions and cancel tasks
    R-->>G: invalidate cached snapshots
    B->>G: delayed operation with old signed task
    G->>R: assertCurrent(context)
    R-->>G: inactive or epoch mismatch
    G-->>B: DENY and audit
```

`GrantRevocationService` indexes all tasks by original subject and participating agents, invalidates pending approvals, pauses user-owned schedules and suspends agents left without accountable owners. Consumers process outbox events idempotently; `TokenValidator` and `ExecutionCoordinator` check the authoritative epoch even if a notification is late. No revocation can recall data already delivered or a payment already accepted by a downstream system.

## 8. Token design

These are decoded, illustrative JSON payloads, not credentials. `KeyManager` signs JWS with ES256 and a registered `kid`; access tokens use protected `typ=at+jwt`, assertions `typ=JWT`, proofs `typ=dpop+jwt`. `TokenValidator` pins algorithm, key usage, issuer, exact single audience and token type per endpoint. Reject duplicate claims, unsupported critical headers and unregistered key sources. `TokenService` limits a task to `min(180 s default, 300 s absolute, remaining grant, remaining parent delegation, remaining session or run)` and disallows issuance with no positive lifetime. `TokenValidator` rejects expired tokens and excessive future `iat` (30 s clock allowance, never extra lifetime).

### 8a. Client assertion — HR Agent to token endpoint

```json
{
  "iss": "agent:hr",
  "sub": "agent:hr",
  "aud": "https://auth.example.com/oauth2/token",
  "iat": 1800000000,
  "exp": 1800000060,
  "jti": "assert-hr-63b2"
}
```

`AgentAuthenticator` requires `iss = sub = registered client_id`, the configured token endpoint as `aud`, at most 60 seconds validity and a fresh unique `jti` per client. Send with `client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer` and the separate requested grant. `KeyManager` looks up a public key by registered client and `kid`; the assertion conveys no user identity.

### 8b. Internal user access token — BFF to invocation broker

```json
{
  "iss": "https://auth.example.com",
  "sub": "user:alice",
  "client_id": "employee-bff",
  "aud": "urn:company:invocation",
  "tid": "acme",
  "sid": "s-a17",
  "acr": "urn:company:phishing-resistant",
  "amr": ["mfa", "hwk"],
  "auth_time": 1799999970,
  "scope": "agent:invoke:company agent:invoke:hr",
  "epochs": {"user:alice": 17},
  "iat": 1800000000,
  "exp": 1800000300,
  "jti": "user-a17-1",
  "cnf": {"jkt": "W4lP0dCr8oUcy9g5m9doP4Gd6bzYx6VBtViWXfVdgfQ"}
}
```

`LoginService` maps the verified external `(issuer, subject)` to a local ID; email is not an ID. `TokenService` normalizes the explicitly accepted MFA assurance. The BFF's invocation scopes are **not** exchanged into broader business scopes. `DelegationManager` authorizes a separately consented business grant, then issues exchange-only references under it. The user token never reaches a tool.

### 8c. Delegated task — Bob reading ticket 42

```json
{
  "iss": "https://auth.example.com",
  "sub": "user:bob",
  "act": {"sub": "agent:support"},
  "client_id": "agent:support",
  "aud": "urn:company:tools:tickets",
  "scope": "ticket:read",
  "tid": "acme",
  "sid": "s-b09",
  "mode": "delegated",
  "grant_id": "g-b09",
  "task_id": "t-42",
  "node_id": "n-support",
  "resource": "ticket:42",
  "purpose": "case-support",
  "epochs": {"user:bob": 9, "agent:support": 5},
  "pv": "2026-12-17.4",
  "iat": 1800000010,
  "exp": 1800000190,
  "jti": "task-b09-1",
  "cnf": {"jkt": "lAhnh2E8Ja-AuK9s7irww2pxLK7a5XRrVh_r6G-Y1xQ"}
}
```

### 8d. Nested delegation — Report Agent rendering Alice's approved artifact

```json
{
  "iss": "https://auth.example.com",
  "sub": "user:alice",
  "act": {
    "sub": "agent:report",
    "act": {"sub": "agent:hr", "act": {"sub": "agent:company"}}
  },
  "client_id": "agent:report",
  "aud": "urn:company:tools:report",
  "scope": "report:render",
  "tid": "acme",
  "sid": "s-a17",
  "mode": "delegated",
  "grant_id": "g-a17",
  "task_id": "t-77",
  "node_id": "n-report",
  "resource": "artifact:77",
  "purpose": "hr-headcount",
  "epochs": {
    "user:alice": 17,
    "agent:company": 3,
    "agent:hr": 8,
    "agent:report": 2
  },
  "pv": "2026-12-17.4",
  "iat": 1800000030,
  "exp": 1800000210,
  "jti": "task-a17-3",
  "cnf": {"jkt": "vY3gPRgGmF62E25na6so4ixIFdIR8gC-MRrO1qS2aL0"}
}
```

RFC 8693 identifies the current actor in the outermost `act`; nested actors are historical, **not authorization evidence**. `DelegationManager` persists authenticated edges, approved scopes, key bindings, parent IDs, expiry and revocation state. `ChainRule` independently loads this ledger by tenant/task/node, checks exact agreement with the signed claim and reconstructs `[company, hr, report]` from the ledger for authorization. Missing history is a denial. History itself cannot confer rights.

### 8e. DPoP-bound autonomous access token and corresponding proof

```json
{
  "iss": "https://auth.example.com",
  "sub": "agent:nightly",
  "client_id": "agent:nightly",
  "aud": "urn:company:tools:ledger",
  "tid": "acme",
  "mode": "autonomous",
  "scope": "ledger:reconcile",
  "run_id": "run-207",
  "task_id": "t-207",
  "node_id": "n-nightly",
  "resource": "ledger:eu-17",
  "purpose": "nightly-reconciliation",
  "epochs": {"agent:nightly": 11},
  "pv": "2026-12-17.4",
  "cnf": {"jkt": "0ZcOCORZNYc-DWpShglgDBm2zI3A1I8FtNGzjbF8IAA"},
  "iat": 1800000040,
  "exp": 1800000220,
  "jti": "task-207-1"
}
```

```json
{
  "jti": "proof-207-10",
  "htm": "POST",
  "htu": "https://tools.example.com/ledger/reconcile",
  "iat": 1800000042,
  "ath": "<base64url SHA-256 of the ASCII access token>",
  "nonce": "<current gateway nonce>"
}
```

The sidecar sends `Authorization: DPoP <access-token>` and `DPoP: <proof-jwt>`. The proof header contains the public `jwk`, never private material. `TokenValidator` verifies the proof signature, RFC 7638 thumbprint, `ath`, method, externally configured URI without query/fragment, freshness (30 s), nonce when challenged and replay uniqueness. Trusted ingress normalizes the URL; caller-supplied forwarding headers are ignored. The token endpoint requires a separate proof without `ath`. DPoP does not bind request bodies; `ActionHasher` and object checks do that work.

| Claim | Meaning and enforcement |
|---|---|
| `iss`, `aud` | `TokenValidator` accepts only the configured issuer and one exact service audience; `AgentAuthenticator` uses the separate assertion rules above. |
| `sub`, `client_id`, `act` | `IdentityRule` binds original principal, authenticated client and current actor to the ledger. `act` is required for delegated tasks and forbidden for autonomous tasks. |
| `iat`, `exp`, `jti` | `TokenValidator` checks issue/expiry and unique token identity. `AgentAuthenticator` and `TokenValidator` consume assertion/proof replay IDs atomically, namespaced by issuer, sender and type until the acceptance window closes. Access-token IDs correlate calls, not one-use proofs. |
| `tid`, `sid` | `SessionRule` verifies tenant and live human session from trusted server state; no session is fabricated for services. |
| `acr`, `amr`, `auth_time` | `LoginService` validates assurance class, methods and authentication time. `ApprovalService` requires fresh proof of step-up, not just a token refresh. |
| `scope` | Space-delimited exact permissions. `IntersectionRule` requires every permission of the normalized operation, not a prefix match. |
| `mode`, `grant_id`, `run_id` | `IdentityRule` selects mutually exclusive profiles: a current user grant or an approved autonomous run. |
| `task_id`, `node_id` | `ChainRule` resolves the immutable root and branch. `UsageCounter` charges the shared root, not an independent budget per child. |
| `resource`, `purpose` | `ObjectRule` binds object or approved collection predicate and business purpose. A token audience is not an object ACL. |
| `epochs`, `pv` | `GrantRevocationService` checks every principal's authorization generation. `SessionRule` requires the active policy version, or a fresh exchange. |
| `cnf.jkt` | `TokenValidator` matches the proof key to the confirmation thumbprint, current workload and token. |
| `htm`, `htu`, `ath`, `nonce` | `TokenValidator` matches HTTP method, target URI, access-token digest and server challenge; a fresh proof is required on retry. |

`KeyManager` publishes versioned JWKS, prepublishes replacements and overlaps verification for maximum credential lifetime plus clock tolerance. Compromised key IDs are disabled immediately in authoritative state. Unknown keys trigger one bounded refresh, then denial. `TokenVault` encrypts server-held grants with tenant-bound encryption context; logs, traces, queues, prompts and browser storage exclude raw credentials.

## 9. Policy engine design

### Decision contract

For a delegated **tool** operation, let `u` be the original employee, `A = [a1 … an]` the ledger path, `D` the normalized operation's required permissions, `P(x)` current permissions after local denies, `S` token scope, `G` the current consent and node ceiling, and `H` human-only permissions. `RuleChainPolicyEngine` returns `ALLOW` only when all of these hold:

- `IdentityRule` and `SessionRule`: authenticated active `u`, valid grant, current session and policy; every `ai` authenticated at its hop, ACTIVE, owned and unrevoked; current sender matches `an`.
- `ChainRule` and `InvocationRule`: `1 ≤ n ≤ 3`, no duplicate IDs, `agent:invoke:a1 ∈ P(u)`, every consecutive edge is allowed, every department restriction holds.
- `ToolRule`, `HumanOnlyRule` and `IntersectionRule`: known typed tool executable by `an`; nonempty `D ⊆ P(u) ∩ P(a1) ∩ … ∩ P(an) ∩ S ∩ G` and `D ∩ H = ∅`.
- `ObjectRule`, `ClearanceRule` and `InformationFlowRule`: object, tenant, purpose, audience, origin and field access pass; classification is known and no greater than `min(clearance(u), clearance(a1), …, clearance(an))`. Every compartment must also be allowed.
- `BudgetRule`, `RiskRule` and `ApprovalRule`: limits and risk policy pass and any required approval is valid. `ExecutionCoordinator` makes mandatory obligations atomic at use.

For autonomous operations, `IdentityRule` requires an authenticated, ACTIVE service with an authorized run and **no** human subject or `act`; the single service supplies permissions, ACL and clearance, intersected with run ceiling and scope. `ChainRule` requires exactly that one registered service node. Human-only denials, object, flow, budget and risk controls remain. No null-user bypass.

### Ordered rules

`PolicyRule` returns `PASS`, `DENY` or `REQUIRE_APPROVAL` plus typed facts and obligations. A pass is not an allow. Each phase has a signed mandatory rule manifest. `INVOKE` checks identity, session, eligible root, requested intent and budget before creating a grant. `EXCHANGE` checks the authenticated client, grant, complete proposed path and requested scope against its ceiling; `AUTONOMOUS` validates the service run. Neither authorizes a business effect. `TOOL` runs all rules below; `DELIVER` rechecks the live path, read purpose, labeled result and every recipient. Missing required inputs are never interpreted as “not applicable.”

| Order / implementation | Test and failure behavior |
|---|---|
| 1 `IdentityRule` | Verify typed authentication evidence, current sender, workload binding, subject mode and live state of every participant. Deny missing or mismatched evidence. |
| 2 `SessionRule` | Check directory freshness, session or run, grant expiry, epochs, policy digest/version and `DenialCircuitBreaker` state. |
| 3 `ChainRule` | Resolve authenticated lineage, depth, unique IDs, parent ceilings and revocation. Deny detached or expired branches. |
| 4 `InvocationRule` | Check root invoke permission, department at each hop, outbound and inbound edge lists, sub-agent restriction or service schedule. |
| 5 `ToolRule` | Match normalized schema, tool version, audience, executor allowlist and deterministic argument-dependent permission set. Reject unknown attributes or uncontrolled operations. |
| 6 `HumanOnlyRule` | Absolute deny for any reserved capability on an agent path, including aliases and inherited capabilities. |
| 7 `IntersectionRule` | Require all derived permissions within the full intersection. Reject scope expansion at exchange instead of silently substituting a broader operation. |
| 8 `ObjectRule` | `ResourceGuard` checks canonical object, source ACLs, assignment, tenant, ownership, purpose, version and permitted fields; reject missing metadata. |
| 9 `ClearanceRule` | Compare maximum input/output sensitivity with minimum chain clearance and intersect permitted compartments. Reject missing or incomparable labels. |
| 10 `InformationFlowRule` | Check taint, approved model, destination, audience membership, DLP and aggregation rules. Deny prohibited sinks; require masking or review where allowed. |
| 11 `BudgetRule` | Read root fan-out/call limits, rolling monetary exposure and inference budgets. `ExecutionCoordinator` reserves atomically before effect. |
| 12 `RiskRule` | Derive risk from normalized parameters, destination, bulk volume and provenance. Prohibit forbidden actions; impose step-up or approval without relaxing prior checks. |
| 13 `ApprovalRule` | `ApprovalRouter` selects eligible humans. Missing required approval yields `PENDING` without execution; mismatched, expired or used bindings deny. |

**Layering.** For each relevant rule, `RuleChainPolicyEngine` evaluates platform → tenant → agent (all participants) → tool → data → user or service → session. Each layer narrows the prior ceiling. Denies override permits and pending results; obligations accumulate, most restrictive limits win, incompatible obligations deny. A missing mandatory layer, unknown outcome or empty rule manifest denies. `FailClosedPolicyEngine` catches evaluation failures, enforces a bounded deadline, validates complete results and requires an audit receipt. `AbstractToolGateway` treats timeout, exception, malformed response, unsupported obligation, `PENDING` and every non-`ALLOW` result as non-executable. `AuditLogger` records failed validation even before identity is known, marking the verified chain empty and unverified claims untrusted.

**OPA/Cedar migration.** `PolicyEngine` consumes versioned, immutable facts and returns `Decision` with stable reason codes, version and obligations. Preserve the Java authentication, ledger, resource, counter, approval-consumption and enforcement boundaries. Map normalized facts to OPA input plus signed bundle, or Cedar principal/action/resource/context and typed entities with explicit `forbid` policies. A Java adapter maps obligations and handles errors, missing policies and Cedar diagnostics as denial. Replay sanitized golden decisions, compare shadow decisions and obligations per version, block any unexplained allow expansion, canary one tenant, then switch by signed configuration. Rollback requires a still-approved bundle and invalidation of stale versions; never fall back to a more permissive engine on error.

## 10. Java low-level design

### Package boundaries

Java 21 modules under `com.company.agentaccess`, Spring Boot 3 and Spring Security 6. Use separate `SecurityFilterChain` beans for OIDC/BFF, human console, SCIM, authorization endpoints and DPoP-protected gateway. Match paths explicitly and deny unmatched requests. `AuthenticationProvider` adapters use Nimbus `SignedJWT`, `DefaultJWTProcessor`, pinned `JWSKeySelector` and custom claims verifiers. A KMS-backed `JWSSigner` keeps signing keys non-exportable. No default bearer-only filter may accept a task.

| Package | Types and responsibility |
|---|---|
| `domain` | Immutable identity, decision, tool and delegation value types; no Spring dependencies |
| `identity`, `catalog` | `LoginService`, SCIM, roles, registry, catalog and revocation |
| `oauth`, `crypto` | Assertion authentication, grant providers, exchange ledger, validation, vault, KMS |
| `policy`, `policy.rules` | `PolicyEngine`, decorators, ordered rules, resource and information-flow checks |
| `runtime`, `invocation` | Runtime template, broker, agent client, schedules, task budgets |
| `gateway`, `gateway.tools` | Gateway template, typed commands, execution coordinator and isolated handlers |
| `approval`, `audit`, `persistence` | Human review, bindings, decision events, PostgreSQL and Redis adapters |

### Domain records and enums

API notation below omits imports, visibility modifiers, constructors, framework adapters and transport DTO details. Signatures ending in `;` on concrete/final methods denote **documentation-only declarations**, not compilable abstract-final Java. Production factories validate non-null IDs, copy collections deeply, reject invalid combinations and expose no public constructor for trusted evidence. Secret-bearing transport objects are opaque, non-loggable handles. `Principal` is the domain type, not `java.security.Principal`.

```java
enum Kind { HUMAN, AGENT }
enum AgentType { ORCHESTRATOR, DEPARTMENT, SUB_AGENT, AUTONOMOUS }
enum Status { PENDING, ACTIVE, SUSPENDED, RETIRED }
enum Classification { PUBLIC, INTERNAL, CONFIDENTIAL, RESTRICTED }
enum Mode { DELEGATED, AUTONOMOUS }
enum Phase { INVOKE, EXCHANGE, AUTONOMOUS, TOOL, DELIVER }
enum Effect { ALLOW, DENY, PENDING }
enum RuleEffect { PASS, DENY, REQUIRE_APPROVAL }
enum Risk { LOW, HIGH, PROHIBITED }

record Permission(String code, boolean humanOnly) {}
record Role(String tenant, String id, Kind kind, Set<Permission> direct,
            Set<String> inheritedRoleIds, long version) {}
sealed interface Principal permits UserPrincipal, AgentPrincipal {
    String tenant();
    String id();
    Status status();
    Classification clearance();
    long epoch();
}
record UserPrincipal(String tenant, String id, Status status, Classification clearance,
                     long epoch, String department, String directorySubject) implements Principal {}
record AgentPrincipal(String tenant, String id, Status status, Classification clearance,
                      long epoch, String clientId, String workloadId) implements Principal {}
record AgentProfile(AgentPrincipal agent, AgentType type, String ownerId,
                    Optional<String> department, Set<String> roleIds,
                    Set<String> callableBy, Set<String> outboundAgents,
                    Set<String> tools, Set<String> keyIds, long version) {}
record DelegationChain(String taskId, String nodeId, List<AgentPrincipal> rootToCurrent,
                       Set<Permission> ceiling, Instant expiresAt) {}
record AuthContext(Principal subject, Mode mode, DelegationChain chain,
                   Optional<String> sessionId, String grantOrRunId, String purpose,
                   String audience, String resourceSelector, Set<Permission> scope,
                   Map<String,Long> epochs, String senderThumbprint,
                   String policyVersion, Instant expiresAt) {}
record Label(Classification level, Set<String> compartments, Set<String> taints) {}
record Audience(String destination, Set<String> recipients, String membershipVersion) {}
record ToolDefinition(String id, long version, String schemaId, String audience,
                      Set<Permission> minimum, Set<String> executors, Risk baseRisk) {}
record ToolCall(String toolId, long version, String operationId, String targetId,
                CanonicalArgs arguments, Optional<String> approvalId) {}
record NormalizedCall(ToolDefinition tool, ToolCall call, Set<Permission> required,
                      Risk risk, Audience audience) {}
record ResourceSnapshot(String tenant, String id, long version, String ownerId,
                        Label label, String aclVersion, Set<String> sourceIds) {}
record AuthzRequest(Phase phase, AuthContext context, NormalizedCall operation,
                    List<ResourceSnapshot> resources, Instant evaluatedAt) {}
record Decision(String id, Effect effect, String reason, String policyVersion,
                Set<Obligation> obligations, Instant validUntil) {}
record RuleResult(RuleEffect effect, String reason, Set<Obligation> obligations) {}
record ApprovalBinding(String tenant, String id, String operationId, String actionHash,
                       String requester, List<String> chain, String policyVersion,
                       String nonce, Instant expiresAt) {}
record AuditEvent(String id, Instant at, String tenant, String traceId, String stage,
                  Optional<String> subject, List<String> verifiedChain, String policyVersion,
                  String decisionId, String outcome, String reason, String actionDigest,
                  Optional<String> approvalId, Optional<String> operationId) {}
```

`Permission` instances come only from the canonical permission registry. `AuthContext` is constructed by trusted validators for an established node. Pre-issuance `EntryRequest` carries verified login or workload evidence, proposed root/path, consent or schedule, phase and ceiling; it cannot substitute for `AuthzRequest`. `PolicyInput` below is the read-only rule projection of either request. No nullable dummy tool or fabricated user is required.

### Authentication, directory and authorization server contracts

```java
interface LoginService {
    Redirect signIn();
    VerifiedLogin validateLogin(OidcResponse response);
}
interface KeyManager {
    SignatureBytes sign(KeyRef key, SigningInput input);
    PublicKey verificationKey(String issuer, String kid);
    KeyRef rotate(KeyRef previous);
}
interface AgentRegistry {
    AgentProfile requireActive(String tenant, String agentId);
    AgentProfile register(Registration request, HumanSession admin);
    void suspend(String tenant, String agentId, String reason);
}
interface AgentCatalog {
    List<AgentProfile> discover(UserPrincipal user);
    AgentProfile describe(String tenant, String agentId);
}
interface AgentAuthenticator {
    VerifiedClient authenticate(ClientAssertion assertion, Workload workload, Proof proof);
    void verifyAssertion(ClientAssertion assertion, AgentProfile profile);
}
interface DelegationManager {
    Handoff authorize(HumanSession session, String agentId, Intent intent);
    void verifyConsent(Grant grant, Intent intent);
    Handoff nextHandoff(VerifiedClient client, String nodeId, Intent intent);
    IssuanceContext exchange(VerifiedClient client, ExchangeRequest request);
}
interface TokenService {
    TokenResponse token(GrantRequest request);
    TokenResponse processGrant(AuthenticatedGrant request);
    TokenResponse issueUser(VerifiedLogin login);
    TokenResponse exchange(ExchangeRequest request);
    TokenResponse issueTask(IssuanceContext context);
    TokenResponse clientCredentials(ServiceGrant request);
}
interface TokenValidator {
    AuthContext validate(RequestEnvelope envelope, String expectedAudience);
    HumanSession validateUser(RequestEnvelope envelope);
    void validateProof(Proof proof, TokenBinding binding, HttpTarget target);
}
interface TokenVault {
    Handoff store(GrantReference reference, SenderBinding recipient, Instant expiresAt);
    GrantReference redeem(Handoff reference, VerifiedClient client);
    void invalidate(Principal principal);
}
interface IdentitySyncService {
    void apply(VerifiedScimEvent event);
    ReconciliationResult reconcile(DirectorySnapshot snapshot);
}
interface GroupRoleMapper {
    Set<Role> map(String tenant, String issuer, Set<String> immutableGroupIds);
}
interface GrantRevocationService {
    void revoke(String tenant, String principalId, String reason);
    void assertCurrent(AuthContext context);
}
interface RoleStore {
    Set<Role> expandedRoles(Principal principal);
    void replaceAssignments(Principal principal, Set<Role> roles, long expectedEpoch);
    void validateHierarchy(String tenant, Role candidate);
}
```

Only `token` is an externally exposed token endpoint; its authenticated grant providers call the other `TokenService` methods. Diagram calls to `exchange` and `clientCredentials` abbreviate that dispatch. `VerifiedClient` contains the authenticated `AgentPrincipal`, sender binding and verification time. `Handoff` is a one-use reference, not a reusable session.

### Decision, approval and enforcement contracts

```java
interface PermissionResolver {
    Set<Permission> resolve(Principal principal);
    Set<Permission> intersect(AuthContext context);
}
interface ResourceLoader {
    List<ResourceSnapshot> load(AuthContext context, NormalizedCall call);
    List<ResourceSnapshot> lockAndReload(AuthzRequest request, Transaction tx);
}
interface ResourceGuard {
    RuleResult check(AuthContext context, ResourceSnapshot resource, NormalizedCall call);
    AuthorizedPredicate filter(AuthContext context, String collection);
}
interface PolicyEngine {
    Decision evaluate(EntryRequest entry);
    Decision evaluate(AuthzRequest request);
}
interface PolicyRule {
    String id();
    int order();
    RuleResult check(PolicyInput input, RuleFacts prior);
}
interface ApprovalRouter {
    ApprovalRoute route(AuthzRequest request, Risk risk);
}
interface ApprovalService {
    ApprovalTicket request(ApprovalBinding binding, ApprovalRoute route);
    ApprovalReceipt approve(String id, HumanSession reviewer, String displayedHash);
    boolean matches(ApprovalBinding binding, Instant now);
    void consume(ApprovalBinding binding, Transaction tx);
}
interface ActionHasher {
    String hash(AuthzRequest request);
}
interface ToolRegistry {
    ToolDefinition require(String id, long version);
    NormalizedCall resolveAndNormalize(ToolCall call);
    ToolHandler handler(ToolDefinition definition);
}
interface ToolHandler {
    LabeledResult handle(AuthorizedCommand command);
}
interface ExecutionCoordinator {
    LabeledResult commit(AuthzRequest request, Decision decision);
    void revalidate(AuthzRequest request, Transaction tx);
}
interface LabelPropagator {
    Label derive(List<Label> sources, Transformation transformation);
}
interface EgressGuard {
    ProtectedResult authorizeOutput(AuthContext context, LabeledResult result, Audience audience);
}
interface AuditLogger {
    AuditReceipt record(AuditEvent event);
    AuditReceipt record(AuditEvent event, Transaction tx);
}
interface DenialCircuitBreaker {
    void check(BudgetKey key);
    void onDenial(BudgetKey key, String reason, Instant now);
}
interface UsageCounter {
    UsageSnapshot inspect(BudgetKey key, Duration window);
    Reservation reserve(BudgetKey key, UsageDelta delta, String operationId, Transaction tx);
}
```

`FailClosedPolicyEngine` decorates `RuleChainPolicyEngine`; both implement `PolicyEngine`. Spring injects the former as the only public bean and verifies the exact manifest and rule order at startup. `AuthorizedCommand` is constructed only by `ExecutionCoordinator` with a transaction or downstream command ID, object preconditions and approved field projection. A `ToolHandler` never accepts model JSON directly.

### Template methods, runtime and broker

```java
abstract class AbstractToolGateway {
    // 1. Open audit scope; validate sender, route audience and current epochs.
    // 2. Resolve and normalize tool; load authoritative objects and audience.
    // 3. Evaluate policy; persist decision. Stop on DENY or unknown result.
    // 4. For PENDING, request bound approval and return without side effects.
    // 5. For ALLOW, commit via ExecutionCoordinator with recheck and reservations.
    // 6. Derive labels; authorizeOutput before delivery; audit outcome or error.
    public final GatewayResult execute(RequestEnvelope envelope, ToolCall call);
    protected abstract GatewayResult present(ProtectedResult permitted);
}
abstract class AbstractAgentRuntime {
    // 1. Verify assigned task, isolate memory and obtain a bound credential via sidecar.
    // 2. Request a minimized model proposal through approved egress.
    // 3. Parse a typed intent; check stop conditions and remaining root budget.
    // 4. Invoke AgentToAgentClient or AbstractToolGateway through the sidecar.
    // 5. Recheck output audience, record completion and discard job-local state.
    public final RunResult run(AssignedTask task);
    protected abstract Intent parseProposal(ModelProposal proposal);
}
interface AgentToAgentClient {
    ChildTask invokeChild(SenderSession caller, String targetAgentId, Intent intent);
}
interface AgentInvocationService {
    AssignedTask invoke(HumanSession session, String agentId, Intent intent);
    ChildTask invokeChild(RequestEnvelope brokerProof, String targetAgentId, Intent intent);
    void checkEdge(AgentProfile caller, AgentProfile target);
}
interface ScheduledTaskRevalidator {
    AuthorizedRun revalidate(ScheduledTask schedule, Instant runTime);
}
```

`present` only formats an already protected result; it has no tool, network or token access. `parseProposal` returns untrusted intent. The gateway is a separate deployment, so a runtime implementation cannot override enforcement.

### Relationships

```mermaid
classDiagram
    class Principal {
        <<interface>>
        +id() String
        +tenant() String
    }
    Principal <|.. UserPrincipal
    Principal <|.. AgentPrincipal
    AgentProfile --> AgentPrincipal
    AuthContext --> Principal
    AuthContext *-- DelegationChain
    DelegationChain o-- AgentPrincipal
    IdentitySyncService --> GroupRoleMapper
    IdentitySyncService --> GrantRevocationService
    AgentInvocationService --> AgentCatalog
    AgentInvocationService --> DelegationManager
    AbstractAgentRuntime --> AgentToAgentClient
    AgentToAgentClient --> AgentInvocationService
    AbstractAgentRuntime --> AbstractToolGateway
    TokenService --> AgentAuthenticator
    AgentAuthenticator --> KeyManager
    AgentAuthenticator --> AgentRegistry
    TokenService --> DelegationManager
    DelegationManager --> TokenVault
    DelegationManager --> PolicyEngine
    AbstractToolGateway --> TokenValidator
    AbstractToolGateway --> ToolRegistry
    AbstractToolGateway --> ResourceLoader
    AbstractToolGateway --> PolicyEngine
    AbstractToolGateway --> ExecutionCoordinator
    AbstractToolGateway --> EgressGuard
    PolicyEngine <|.. FailClosedPolicyEngine
    PolicyEngine <|.. RuleChainPolicyEngine
    FailClosedPolicyEngine --> RuleChainPolicyEngine
    FailClosedPolicyEngine --> AuditLogger
    RuleChainPolicyEngine o-- PolicyRule
    PolicyRule --> PermissionResolver
    PermissionResolver --> RoleStore
    PolicyRule --> ResourceGuard
    PolicyRule --> ApprovalRouter
    ExecutionCoordinator --> ApprovalService
    ExecutionCoordinator --> UsageCounter
    ExecutionCoordinator --> ToolHandler
    EgressGuard --> LabelPropagator
```

| Pattern | Design reason |
|---|---|
| Template Method | Final `execute` and `run` preserve call order; extension hooks receive only filtered results or untrusted proposals. |
| Chain of Responsibility | `PolicyRule` implementations isolate checks and identify the exact failing rule. Only the aggregate may permit. |
| Decorator | `FailClosedPolicyEngine` standardizes deadlines, manifest validation, errors and audit across backends. |
| Strategy and adapter | `PolicyEngine`, `ApprovalRouter`, `KeyManager` and `ToolHandler` isolate policy language, routing, KMS and system integration. |
| Repository and immutable snapshot | `RoleStore`, `ResourceLoader` and `AgentRegistry` separate authoritative facts from proposals and expose versions for commit-time checks. |
| Transactional outbox and idempotent consumer | `ExecutionCoordinator` couples intent, counters and audit to commit while external adapters safely retry by operation ID. |

## 11. Data model and row-level security

PostgreSQL is the authoritative store. The ER diagram shows principal relationships and key columns. All tenant tables use composite primary/unique keys beginning with `tenant_id`; **every** foreign key includes it, including relationships abbreviated in the diagram. IDs in examples are readable aliases for opaque production IDs.

```mermaid
erDiagram
    principals ||--o| agents : specializes
    principals ||--o{ agents : owns
    agents ||--o{ agent_profiles : versions
    principals ||--o{ principal_roles : receives
    roles ||--o{ principal_roles : assigned
    roles ||--o{ role_permissions : grants
    permissions ||--o{ role_permissions : included
    roles ||--o{ role_inherits : child
    roles ||--o{ role_inherits : parent
    roles ||--o{ group_role_mappings : mapped
    principals ||--o{ user_grants : consents
    agents ||--o{ user_grants : starts
    user_grants o|--o{ task_nodes : bounds
    agents ||--o{ task_nodes : acts
    task_nodes o|--o{ task_nodes : delegates
    task_nodes ||--o{ approvals : requires
    principals o|--o{ approvals : reviews
    principals ||--o{ scheduled_tasks : owns
    agents ||--o{ scheduled_tasks : runs
    scheduled_tasks o|--o{ task_nodes : triggers
    task_nodes o|--o{ audit_log : correlates
    principals {
        uuid tenant_id PK
        uuid id PK
        text kind
        text issuer
        text external_subject
        text department
        text clearance
        text status
        bigint epoch
    }
    agents {
        uuid tenant_id PK
        uuid principal_id PK,FK
        uuid owner_id FK
        text client_id
        text workload_id
        bigint active_version
    }
    agent_profiles {
        uuid tenant_id PK
        uuid agent_id PK,FK
        bigint version PK
        text agent_type
        text department
        jsonb edges_tools_keys
        text digest
    }
    roles {
        uuid tenant_id PK
        uuid id PK
        text kind
        text name
        bigint version
    }
    permissions {
        uuid tenant_id PK
        text code PK
        boolean human_only
    }
    role_permissions {
        uuid tenant_id PK
        uuid role_id PK,FK
        text permission_code PK,FK
    }
    role_inherits {
        uuid tenant_id PK
        uuid child_id PK,FK
        uuid parent_id PK,FK
    }
    principal_roles {
        uuid tenant_id PK
        uuid principal_id PK,FK
        uuid role_id PK,FK
        text source PK
        timestamptz expires_at
    }
    group_role_mappings {
        uuid tenant_id PK
        text issuer PK
        text external_group_id PK
        uuid role_id PK,FK
        bigint version
    }
    user_grants {
        uuid tenant_id PK
        uuid id PK
        uuid user_id FK
        uuid root_agent_id FK
        jsonb scope_and_purpose
        text consent_source
        bigint epoch
        timestamptz expires_at
        timestamptz revoked_at
    }
    task_nodes {
        uuid tenant_id PK
        uuid id PK
        uuid task_id
        uuid parent_id FK
        uuid agent_id FK
        uuid grant_id FK
        uuid schedule_id FK
        jsonb evidence_and_ceiling
        timestamptz expires_at
    }
    approvals {
        uuid tenant_id PK
        uuid id PK
        uuid node_id FK
        uuid reviewer_id FK
        uuid operation_id
        text action_hash
        text state
        timestamptz expires_at
        timestamptz consumed_at
    }
    scheduled_tasks {
        uuid tenant_id PK
        uuid id PK
        uuid owner_id FK
        uuid agent_id FK
        text mode
        jsonb grant_and_partition
        timestamptz next_run
        text status
    }
    audit_log {
        uuid tenant_id PK
        uuid event_id PK
        uuid node_id FK
        text subject_ref
        jsonb verified_chain
        text policy_version
        text decision_and_reason
        text action_digest
        timestamptz occurred_at
    }
```

`RoleStore` enforces principal/role kinds, canonical human-only flags and cycle prevention via serialized graph updates and deferred constraint checks on all affected roles. `AgentRegistry` validates edge IDs against same-tenant principals, stores immutable profile versions and promotes one version atomically. `DelegationManager` constrains node parents to the same root, validates mode-specific grant/schedule combinations and persists immutable authentication evidence, not tokens. Index active grants by user/root, task membership by agent and task, pending approvals by operation, schedules by next run and audit events by time and task. Supporting tables hold `task_participants`, `service_runs`, `resource_acl`, `usage_ledger`, `operation_receipts`, `policy_versions`, `outbox` and directory watermarks.

### RLS enforcement

1. `TokenValidator` establishes tenant, subject and verified node. A Spring transaction interceptor binds these using parameterized transaction-local settings (`set_config` with `is_local=true`) before the first repository query. `ResourceLoader` never takes a tenant or subject from model arguments. Missing context produces no matching rows. No session-level settings survive connection pooling.
2. Database migrations enable **and force** RLS for tenant tables. Non-owner application roles lack `BYPASSRLS`, superuser and DDL privileges. Separate credentials and policies cover sync, registry, gateway, approvals and audit. Use a restrictive tenant policy plus explicit operation-specific permissive policies; `USING` checks existing rows and `WITH CHECK` constrains inserts and post-update rows.
3. Business-table policies check active principal, tenant, assignment/ownership or ACL, classification and service partition against trusted tables. RLS does not mask columns: `ResourceGuard` projects allowlisted fields through restricted views. `RoleStore` isolates human-only administration from agent roles; `AuditLogger` can append but not edit history.
4. Transaction settings are **not independent authentication**. Only the trusted gateway repository may set them. No arbitrary SQL interface or agent database connection exists. For isolated tenants use separate database roles/databases; privileged routines pin `search_path`, validate caller and context, and revoke public execution. Test missing context, cross-tenant joins, pool reuse and post-update ownership changes with actual application roles.

### Atomic effects and external boundaries

`ExecutionCoordinator` assigns a server-generated operation ID, unique per tenant and bound to one digest. In a short transaction it locks the operation receipt, relevant identity/grant/policy generations, resources, approval and budget rows in stable order. Re-read current facts and repeat policy at the committed versions; require an unexpired decision and matching hash. `ApprovalService.consume` conditionally transitions exactly one matching, unexpired `APPROVED` row to `CONSUMED` with current reviewer eligibility. `UsageCounter.reserve`, local mutation or outbox intent, audit receipt and operation receipt commit together. Zero affected rows, conflicts or stale facts abort. Retry serialization failures only with full reevaluation. Duplicate IDs with the same digest return the existing status after a fresh access check; changed digests deny.

For external APIs the local transaction commits **intent**, not the remote effect. The outbox dispatcher rechecks current rights, approval-consumption receipt, deadline, destination and object version before dispatch. `ToolHandler` sends a scoped service credential, operation ID and conditional version to a downstream enforcing adapter. Require downstream atomic precondition checks and deduplication. If strict revocation-at-commit is required, require downstream participation in a common authorization fence or transaction; a remote preflight alone is insufficient. Unsupported sensitive operations go to human handoff. On ambiguous timeout, reconcile by operation ID, retain the reservation and never blindly resubmit. Audit `ACCEPTED`, `DISPATCHED`, `COMPLETED`, `FAILED` or `UNKNOWN` separately.

## 12. Data and policy segmentation

| Boundary | Enforcement and example |
|---|---|
| Tenant and department | `TokenValidator` binds tenant once. `ResourceGuard` checks department and purpose independently of role. PostgreSQL RLS, search partitions, Redis prefixes, object-storage policies and KMS encryption context all include tenant ID. A tenant policy can narrow, never relax, platform restrictions. |
| Classification and compartments | `ClearanceRule` orders Public < Internal < Confidential < Restricted. `LabelPropagator` takes the highest input classification, union of required compartments and taints, and intersection of allowed destinations. Unknown label, source or empty permitted audience blocks release. Only a separately approved data-owner process may declassify. |
| Retrieval-augmented generation | `ResourceGuard.filter` produces tenant, ACL, label, department and purpose predicates **before** vector similarity search. A search backend without reliable pre-filtering must use isolated indexes or be disabled. `ResourceLoader` rechecks source versions, ACLs and chunk labels before prompt assembly and again on delivery. No unauthorized snippets, counts or citations enter context. |
| Personal data and model input | `EgressGuard` applies field allowlists, removes secrets and replaces identifiers with purpose-scoped opaque tokens. A separate PII vault controls re-identification under the original ACL; the model has no redemption interface. Restricted content is excluded from the model by default. `ToolRegistry` sends only permitted schemas and minimized values. |
| Taint and provenance | `LabelPropagator` marks inbound mail, webhooks, retrieved text, attachments and model output as untrusted data. Origin and source IDs survive summaries, tool arguments and handoffs. `InformationFlowRule` bars tainted data from controlling identity, authorization, connector selection or destinations; sensitive actions require independently verified structured intent. |
| Memory and cache | `AbstractAgentRuntime` namespaces state by tenant, subject or service, agent, purpose, session and task. Child nodes receive explicit projections only. `ResourceGuard` revalidates labels, ACLs and versions on recall. `GrantRevocationService` invalidates indexes and purges ephemeral state on revocation. No shared cross-user prompt or result cache. |
| Audience and egress | `EgressGuard` verifies recipient identities and current membership at send time, including guests, bots and archives. Each recipient needs read access to every disclosed source. If membership is dynamic or unverifiable, send a non-sensitive notification and a private, reauthorized link. Outbound mail, files and URLs use registered connectors, destination allowlists, DLP and volume limits. |
| Derived reports and inference | `LabelPropagator` labels summaries, embeddings, exports and aggregates. `BudgetRule` enforces a proposed minimum cohort of 10, complementary-cell suppression and rolling query budgets keyed by subject and dataset across agents. `InformationFlowRule` denies overlapping queries where disclosure cannot be bounded. A threshold alone never declassifies data. |

`EgressGuard` buffers sensitive results until all checks pass. For Alice's report, HR Agent produces an ephemeral projection tagged Confidential/HR, scoped to task `t-77`, Report Agent and Alice. The report inherits source restrictions. A Support channel containing Eve cannot receive it, even if Alice initiated the task there.

## 13. Edge cases and ownership

| Problem | Required behavior | Responsible component or rule |
|---|---|---|
| Confused deputy | Eve's Assistant request cannot borrow HR authority. Require current human entitlement and every agent's capability; restrict direct executors. | `InvocationRule`, `IntersectionRule`, `ToolRule` |
| Loops and fan-out amplification | Reject repeated agents and depth over three. Initial caps: four children per node, eight descendants and twenty tool attempts per root, four concurrently active. Reserve before scheduling; retries share the root. | `ChainRule`, `AgentInvocationService`, `UsageCounter` |
| Shared Slack/Teams channel | Bind initiating user through verified account mapping. Check all recipients at release; unknown membership means private retrieval only. | `LoginService`, `InformationFlowRule`, `EgressGuard` |
| External email or webhook | Authenticate connector origin, not a claimed employee. Quarantine as tainted input. Only a separately registered low-privilege service may triage; otherwise wait for a signed-in employee to adopt the task. | Ingress adapter, `IdentityRule`, `LabelPropagator` |
| Schedules outliving creator rights | For user-owned jobs, validate durable consent, current role, owner and required authentication freshness at each run. Pause for reauthentication when needed. Never silently convert to service mode. Check service owner and partition for autonomous jobs. | `ScheduledTaskRevalidator`, `DelegationManager` |
| Role change or departure | Disable or bump epochs, revoke affected grants, cancel queued work, invalidate caches and recheck every participant on use. | `IdentitySyncService`, `GrantRevocationService`, `SessionRule` |
| IDOR or model-supplied identity | Reject identity, role, tenant and approval claims from model arguments. Resolve target under verified context, use uniform inaccessible-object responses and apply RLS. | `ToolRegistry`, `ResourceLoader`, `ObjectRule` |
| Check/write race | Lock or condition on resource and entitlement versions. Repeat authorization and consume obligations at commit; require equivalent downstream controls or refuse automation. | `ExecutionCoordinator`, `ToolHandler` |
| Missing labels, derived data, inference | Deny unlabeled input. Propagate source restrictions, apply cohort and overlap checks and charge query budgets across sessions. | `ClearanceRule`, `LabelPropagator`, `BudgetRule` |
| Generic `run_sql`, `http_request` and parameter risk | Do not register arbitrary execution. Use named parameterized queries and fixed connector operations; derive permissions and risk from normalized fields, amount, volume and destination. | `ToolRegistry`, `ToolRule`, `RiskRule` |
| Limit splitting | Serialize rolling 24-hour USD exposure across subject, beneficiary and tenant counters, including pending reservations and settled operations once each. Deny unsupported currencies without an approved conversion rule. | `BudgetRule`, `UsageCounter`, `ExecutionCoordinator` |
| Approval replay or changed parameters | Recompute the exact action digest, check current reviewer authority and expiry, and consume once with the operation receipt in the same transaction. | `ActionHasher`, `ApprovalRule`, `ApprovalService` |
| Prompt injection within permitted scope | Distinguish verified user intent from data, preserve taint, restrict outputs and destinations, require independent approval for consequential actions. Do not treat model confidence as authority. | `InformationFlowRule`, `EgressGuard`, `ApprovalRouter` |
| Denial loops and goal-seeking | Stop the root after five denials in 60 seconds; suppress automatic retries of hard denials. Require a fresh human intent or operator-reviewed autonomous restart. | `DenialCircuitBreaker`, `AbstractAgentRuntime` |
| PDP, IdP or dependency outage | Deny on evaluation errors, unknown freshness, unavailable replay controls or missing current state. Signed local bundles work only while valid and current. Stop new login and step-up during IdP outage. | `FailClosedPolicyEngine`, `SessionRule`, `TokenValidator` |
| Orphaned agents and privilege creep | Suspend an agent when its owner loses eligibility. Expire elevated roles, compare grants with usage and require recertification before reactivation. | `AgentRegistry`, `RoleStore`, access governance |
| Break-glass access | Separate emergency human console, hardware MFA, time-limited dual authorization, incident ID and post-use review. Never exchange or delegate emergency entitlements. | `LoginService`, `DelegationManager`, `HumanOnlyRule`, `AuditLogger` |

## 14. STRIDE threat model

Assets: identity evidence, delegated authority, approval intent, sensitive business data, action integrity, audit evidence and service capacity. Trust boundaries: employee/chat to BFF, IdP to sync, runtime to broker, model to deterministic code, gateway to data plane, and operators to control plane. Treat agent proposals, retrieved content and external messages as untrusted even inside the cluster.

| STRIDE category | Representative harm | Control owner and mitigation | Evidence or remaining exposure |
|---|---|---|---|
| Spoofing | Misattributed user, workload or reviewer | `LoginService` verifies OIDC/MFA; `AgentAuthenticator` validates registered workload and assertion; `TokenValidator` checks sender proof; `ApprovalService` requires fresh reviewer login. | Correlate issuer, opaque subject, key ID and workload attestation. A compromised authorized workload still requires containment. |
| Tampering | Action, resource, route or policy changes after review | `ActionHasher` binds exact intent; `ExecutionCoordinator` checks object and entitlement versions; `FailClosedPolicyEngine` verifies approved bundle digest and version. | Preserve approved digest, policy release and conditional commit result. Third-party preconditions require contract verification. |
| Repudiation | Disputed action or missing delegation history | `AuditLogger` journals every decision, verified path and outcome; Audit Store exports append-only evidence to a separately administered immutable archive. | Reconcile event IDs, signed batch manifests and sequence gaps. Logs establish system actions, not subjective human intent. |
| Information disclosure | Cross-department retrieval, model exposure or shared output | `ResourceGuard`, RLS, `LabelPropagator` and `EgressGuard` constrain selection, model input and delivery. | Record field-policy and audience decisions without content. Aggregates and model outputs retain residual inference risk. |
| Denial of service | Excessive task trees, retries or expensive model requests | `UsageCounter` reserves shared budgets; `DenialCircuitBreaker` stops repeated failures; ingress and runtime enforce quotas, deadlines and bounded queues. | Alert on saturation, cost and rejection rate. Fail-closed dependencies can interrupt legitimate work. |
| Elevation of privilege | Indirect department access, inherited administration or service impersonation | `RoleStore` validates role graphs; `InvocationRule`, `HumanOnlyRule`, `IntersectionRule` and `IdentityRule` enforce non-amplification and separate service mode. | Review permission diffs and decision fixtures before release. Privileged configuration changes require independent sign-off. |

## 15. Deployment architecture

```mermaid
flowchart TB
    Human["Employees and reviewers"] --> Ingress["Private ingress · WAF and authenticated BFF"]
    Okta["Okta"] --> SyncEdge["Provisioning ingress"]
    subgraph Region["AWS EU home region · three availability zones"]
        subgraph Control["EKS · identity and control namespaces"]
            AS["Authorization Server and Token Vault"]
            Sync["Identity Sync and Agent Registry"]
            Broker["Invocation broker and scheduler"]
            Review["Approval Service"]
        end
        subgraph Compute["EKS · isolated runtime namespaces"]
            Workers["Agent deployments and credential sidecars"]
        end
        subgraph Data["EKS · enforcement namespace"]
            Gateway["Tool Gateway plus local PDP"]
            Adapters["Scoped adapters and outbox consumers"]
        end
        subgraph State["Private state subnets"]
            PG[("Multi-AZ PostgreSQL")]
            Cache[("Redis with TLS and ACLs")]
            Keys["KMS private endpoint"]
        end
        Audit["Audit intake and immutable archive"]
    end
    Ingress --> AS & Broker & Review
    SyncEdge --> Sync
    Broker --> Workers
    Workers --> AS & Broker & Gateway
    Gateway --> Adapters
    AS & Sync & Broker & Review & Gateway & Adapters --> PG
    Gateway & AS & Broker --> Cache
    Workers & AS --> Keys
    Gateway & AS & Broker & Review & Sync --> Audit
    Adapters --> Business["Approved business systems"]
    Gateway --> Bedrock["Regional Bedrock private endpoint"]
```

- **Network:** EKS NetworkPolicy plus VPC security groups default-deny across zones. Mesh mTLS authenticates services; `AgentAuthenticator` binds verified workload identity to client registration. Runtime egress permits only broker, Token Service, gateway, required DNS and its private signing endpoint. No direct internet, Bedrock, business database or payment route. Adapters have per-system destinations and IAM permissions. Gateways accept only known ingress/service identities.
- **Workload isolation:** one Kubernetes service account, EKS Pod Identity or IRSA role, KMS signing key and deployment per agent. Separate namespaces/node pools for higher sensitivity. Admission controls require signed images, non-root containers, read-only filesystems, restricted capabilities, resource limits and no host mounts. `AgentRegistry` pins approved workload identities to profiles.
- **Secrets:** `KeyManager` uses KMS asymmetric signing and separate envelope-encryption keys. Sidecars generate ephemeral sender keys isolated per task or workload; loss requires fresh exchange. Token Vault stores encrypted references. Prefer short-lived IAM database authentication and workload-federated downstream credentials. No shared agent credentials, credentials in image layers or private keys in prompts.
- **Scale:** run at least three topology-spread replicas for gateway, broker and issuer, with disruption budgets and bounded connection pools. Scale gateway on p99 and concurrency, workers on queue depth, issuer on exchange load and KMS capacity. Cap concurrent jobs per tenant and agent. Use a fenced scheduler lease and unique `(schedule, scheduled_time)` run IDs.
- **Recovery:** start single-writer, multi-AZ. A future EU standby serves no authorization traffic until the old writer is fenced, current epochs, approvals, counters and policy are reconciled, and keys are ready. `TokenService` changes the regional generation and requires fresh credentials after failover; `TokenValidator` rejects the old generation. `ExecutionCoordinator` reconciles in-flight commands before retries. Do not run independent active-active approval or replay stores.

## 16. Non-functional requirements

These are proposed acceptance targets, **not benchmarks**. Baseline load test: 500 provisioned users, 50 agent profiles, 100 concurrent tasks, 100 authorization requests/s sustained and a 300/s burst for one minute, including three-hop, denied and cold-cache paths. Measure end-to-end histograms as well as stage timings.

| Metric | Target and measurement boundary |
|---|---|
| Local policy evaluation | `PolicyEngine` p99 ≤ 5 ms with facts loaded; no remote calls inside rule evaluation. |
| Gateway authorization | Regional p99 ≤ 60 ms from receipt to durable decision, excluding business execution, model inference and human waiting. Budget: validation/replay 10 ms, live identities/ledger 10, resource/ACL 15, PDP 5, audit 10, transport/queue margin 10. Track commit and delivery separately. |
| Exchange | `TokenService` p99 ≤ 200 ms including KMS signing and ledger persistence; no synchronous Okta lookup on every exchange while trusted freshness is established. |
| Availability | 99.95% monthly gateway authorization availability including dependency failures. Valid policy denies are successful decisions; infrastructure denials count as failures. No fail-open SLO exception. |
| Revocation | After local revocation commit, no new decision may rely on old generations. Aim p99 ≤ 30 s from IdP event to local commit and ≤ 5 s for invalidation delivery; record upstream lag separately. |
| Durability and recovery | No acknowledged local business effect without durable audit intent. Multi-AZ committed-state RPO 0 target, regional disaster RTO ≤ 4 hours and backup RPO ≤ 5 minutes. Any uncertainty about permissions or prior payments blocks those operations until reconciled. |

**Caching and failure modes**

| State | Owner, freshness and outage behavior |
|---|---|
| Authorization facts | `RoleStore` and `AgentRegistry` cache immutable expansions up to 60 s keyed by tenant, principal, epoch and policy digest. `TokenValidator` checks current epochs/status on the authoritative writer for every protected call; `ExecutionCoordinator` repeats under lock. Do not cache final allows. |
| Directory and sessions | `IdentitySyncService` consumes authenticated deltas and performs periodic full reconciliation. Require a verified change-feed watermark or authoritative refresh within 60 s for delegated use; silence alone is not freshness. `SessionRule` denies on known IdP unavailability or expired freshness. Autonomous runs require current independent service and owner eligibility evidence. |
| Policy and keys | `FailClosedPolicyEngine` validates a signed, version-pinned local bundle at startup and refresh (proposed 15-minute validity, refresh every minute). Reject invalid, expired or superseded bundles. `KeyManager` caches approved public keys by issuer and `kid` with current revocation checks. KMS failure stops new signing. |
| Replay, budgets and counters | Redis atomic insert-if-absent for proofs and assertions, TTL through the full acceptance window, no eviction for replay keys. When continuity is uncertain, stop acceptance until prior proofs/assertions expire or require a new fenced proof generation. `UsageCounter` uses PostgreSQL for monetary and durable root reservations; Redis is not the financial ledger. |
| Decision audit | `AuditLogger` requires a durable receipt before allowing work. Log denials independently of aborted transactions. If the primary sink fails use a protected local durable journal and reconcile by event ID. If neither works, reject requests, mark unready and alert; never promise complete evidence through total storage loss. |

**Observability.** Spring Boot Actuator, Micrometer and OpenTelemetry propagate trace, root task, operation and decision IDs across broker, exchange, gateway and dispatcher. Metrics: `authz_duration_seconds`, `authz_decisions_total` by phase/effect/rule, `exchange_duration_seconds`, `directory_lag_seconds`, `policy_bundle_age_seconds`, `approval_pending_seconds`, `replay_rejections_total`, `root_budget_exhausted_total`, `outbox_oldest_seconds` and `audit_gap_total`. Keep personal identifiers and raw arguments out of metrics and traces. `AuditLogger` retains pseudonymous subject, ordered actor IDs, verified path status, policy version/digest, resource reference, decision reason and outcome under separate read controls. Pre-authentication failures use the active ingress policy version and an unverified-subject marker.

Page on any audit gap, invalid bundle, lost replay continuity, suspected cross-tenant result or directory freshness breach. Alert on p99 over budget for 10 minutes, rising infrastructure denials, sustained repeated denials, KMS throttling, unusual fan-out, dormant agent activity and delayed outbox dispatch. Run quarterly restore, failover, revocation-latency and approval-deduplication exercises.

## 17. Governance and operating model

| Control | Accountable owner | Change path and review evidence |
|---|---|---|
| Employment, groups, MFA | HR and identity team | HR lifecycle event, manager-approved membership, SCIM reconciliation report; urgent disable through `GrantRevocationService` |
| Role catalog and group mappings | IAM architect plus domain data owner | Reviewed versioned mapping, before/after effective-permission diff and segregation-of-duties checks in `RoleStore` |
| Agent profile and call graph | Named business owner plus platform team | Purpose, approved tools, inbound/outbound edges, labels, workload, expiry and proposed budget in `AgentRegistry` |
| Policy and classification | Security engineering and data protection lead | Peer-reviewed policy release, signed bundle, decision fixtures and rollback record; data owners attest labels and purposes |
| Tool and downstream semantics | Business system owner | Versioned schema, argument risk mapping, destination allowlist, conditional-write and recovery contract reviewed by platform |
| Approvals | Independent domain approver pool | `ApprovalRouter` enforces eligibility; `ApprovalService` retains digest, reviewer, step-up evidence, time and consumption. No self-approval or agent reviewer. |
| Audit, privacy and incidents | Security operations, independent assurance and DPO | Restricted audit access, integrity reconciliation, retention schedule, incident exercises and rights-request procedure |

**Onboard:** owner requests purpose and minimum scope. `AgentRegistry` creates a PENDING identity with expiry, no usable permissions and an owner. Platform provisions an isolated workload and key. IAM reviews the role graph; data owners approve tools, labels, edge and audience contracts. Run §18 fixtures and obtain independent promotion approval. Activate one signed profile version with a small budget and record first-use evidence.

**Review:** monthly privileged and autonomous access review; quarterly certification of every agent, user mapping, grant, schedule, tool and edge. Flag 30-day unused capabilities for removal. `AgentRegistry` suspends ownerless, expired or uncertified profiles; reactivation requires a new approval. `RoleStore` increments affected epochs on graph changes. Dave may administer lifecycle but cannot self-authorize a new role, publish his own policy or bypass domain review.

**Offboard:** suspend before removal. `GrantRevocationService` revokes node grants, freezes schedules and cancels pending commands and approvals. `KeyManager` disables signing, platform removes workload access, memory owners delete temporary state, and assurance preserves required evidence. Reconcile downstream operations before retirement. Break-glass sessions expire after 30 minutes and are reviewed within one business day.

**Privacy and evidence:** DPO approves a processing inventory and DPIA, lawful purpose, regional routing, processor terms, retention and exceptions. Proposed defaults: erase job memory at completion, expire recoverable task artifacts within 24 hours, retain restricted searchable audit data for 90 days and minimized immutable evidence for 12 months subject to approved policy and legal holds. Keep identifying lookup tables separate so authorized deletion can unlink records where lawful. `AuditLogger` excludes prompts, raw tokens, PII payloads and payment details. Assurance samples provisioning, recertification, policy release, approval, incident and recovery evidence; these controls alone do not establish SOC 2 or GDPR compliance.

## 18. Phased implementation roadmap

| Phase | Deliverable and permitted scope | Release gate |
|---|---|---|
| MVP — read-only employees | Okta SSO/MFA, SCIM, group mapping, registry, agent keys, grant consent, DPoP exchange, gateway, complete local rule manifest, PostgreSQL RLS, Redis replay, signed policies, private delivery, immutable audit export. Company Assistant knowledge lookup and direct Support Agent ticket reads only. | Bob and Eve see only assigned permitted data; Eve cannot update. Departures and label failures deny. Unknown tools, child calls, autonomous grants, high-risk actions and shared delivery are disabled by policy. |
| v2 — bounded delegation and effects | HR, Finance and Report profiles; authenticated A2A ledger, shared root budgets, labeled RAG and report artifacts, approval console, transactional counters, ticket updates and conditional payment adapter. Enable scheduled user tasks and Nightly Reconciler only after revalidation gates. | Alice's three-hop report succeeds privately, fourth hop and loops deny, Carol's exact approved payment commits once, stale/replayed approvals deny, and service partition tests pass. |
| v3 — larger operating envelope | Grow to 50 agents, stronger tenant isolation where needed, verified channel delivery, advanced inference budgets, policy shadowing with OPA or Cedar, regional recovery and automated access reviews. | Prove decision and obligation parity, no unexplained access expansion, verified membership at release, load targets, recovery fencing and governance evidence. Preserve the Java gateway as enforcement point. |

### Acceptance fixtures for CI and operational drills

| Fixture | Expected observable result |
|---|---|
| Alice uses Company → HR → Report for authorized HR cohort | `report:render` only at the final node, three actors in audit, Confidential/HR output privately delivered. Report cannot issue `hr:read`. |
| Eve invokes Company for HR data or reads an unassigned ticket | `InvocationRule` or `ObjectRule` denies before disclosure. Changing a prompt cannot change the principal. |
| Bob's role is removed after exchange but before commit | `SessionRule` or `ExecutionCoordinator` rejects the old epoch even with stale Redis entries; no write receipt. |
| Carol approves through a separate reviewer; two concurrent submissions share one operation ID | One consumption, one financial reservation and one downstream command. A different beneficiary needs a fresh approval. |
| Two different operations would cumulatively exceed $10,000 | Serialized `UsageCounter` reservations admit at most the permitted exposure across agents and sessions. |
| Dave requests `role:assign` through Company or delegates an emergency session | `HumanOnlyRule` or `DelegationManager` denies regardless of console privileges. |
| Nightly run targets an unassigned ledger or supplies a human subject | `ObjectRule` or `IdentityRule` denies. No implicit user or autonomous fallback. |
| Policy error, unavailable replay state, unlabeled input, unknown tool or missing audit sink | No handler invocation. Deny with the appropriate control reason; loss of all audit storage also trips readiness and paging. |
| HR report sent to a channel including Eve; membership changes between checks | `EgressGuard` withholds content and offers authenticated private retrieval only. |
| Regional recovery with unresolved prior payment | `ExecutionCoordinator` leaves status `UNKNOWN`, blocks resubmission and requires reconciliation. |

## 19. Architecture decision records

Status: proposed for approval. Each record identifies the enforcement owner, alternative and operational cost.

### ADR-01 — Separate employees, delegated actors and autonomous subjects

- **Context:** an agent can work for many people, while a scheduled reconciliation has no human caller.
- **Decision:** `AgentRegistry` maintains independent identities, roles, owners and lifecycle. `IdentityRule` requires one explicit mode with distinct evidence.
- **Alternatives:** shared service account; treating every automation as its creator; accepting missing user context as a service.
- **Consequences:** revocation and attribution are precise. Each agent needs provisioning, key management and ownership review.

### ADR-02 — Exchange at each hop with sender-bound, narrow tokens

- **Context:** a chain needs attribution and a smaller authority envelope at each stage.
- **Decision:** `TokenService` authenticates clients with `private_key_jwt`, issues short-lived DPoP-bound tokens via RFC 8693 and uses `DelegationManager` for authoritative lineage. `TokenValidator` enforces one audience and no passthrough.
- **Alternatives:** forwarding user access tokens, shared credentials, long-lived self-contained agent JWTs.
- **Consequences:** more signing, exchanges and ledger reads. Each workload is independently revocable and no historical `act` entry is relied on as proof.

### ADR-03 — Intersect capabilities and separate routing from execution

- **Context:** a broadly useful assistant must not become a universal business operator.
- **Decision:** `InvocationRule` verifies each edge and department; `IntersectionRule` intersects all principals and scope. `ToolRule` separately limits the current executor. `HumanOnlyRule` is absolute.
- **Alternatives:** use only the last actor's roles; union user and agent rights; assume prior invocation authorizes descendants.
- **Consequences:** explicit delegable ceilings require maintenance. Carol must use Finance directly for payments, and Report can process only authorized inputs.

### ADR-04 — Deterministic gateway and replaceable local policy

- **Context:** model output is probabilistic, whereas access decisions must be repeatable and attributable.
- **Decision:** `AbstractToolGateway` mediates every effect and egress. `FailClosedPolicyEngine` wraps ordered Java rules with signed versions and obligations.
- **Alternatives:** prompt instructions as access controls; per-runtime checks; remote-only PDP from day one.
- **Consequences:** small evaluation path and reproducible decisions, at the cost of strict gateway availability and bundle distribution. OPA/Cedar can replace decision logic after parity tests.

### ADR-05 — PostgreSQL is authoritative; Redis is bounded coordination

- **Context:** stale permissions and non-atomic budget checks are unacceptable for payments and offboarding.
- **Decision:** `GrantRevocationService`, `ExecutionCoordinator` and `UsageCounter` use authoritative PostgreSQL generations, RLS, transactions and durable receipts. Redis handles short replay windows and acceleration with fail-closed recovery.
- **Alternatives:** JWT expiry alone, Redis-only financial counters, application-only tenant filters.
- **Consequences:** extra database load and contention on hot counters. The system can distinguish current entitlements from cached expansions and reconcile durable commitments.

### ADR-06 — Approve an exact action, not a conversation

- **Context:** the actual amount, beneficiary, target version or authority can change after review.
- **Decision:** `ActionHasher` binds canonical intent. `ApprovalRouter` requires independent review; `ApprovalService` consumes the binding once within `ExecutionCoordinator`'s transaction.
- **Alternatives:** session-wide approval, model confirmation, reusable approval codes.
- **Consequences:** changes require another review. Asynchronous approval can outlive a token but never the underlying authority.

### ADR-07 — Authorize delivery independently of retrieval

- **Context:** a legitimate reader can ask for a report in a shared or changing audience.
- **Decision:** `LabelPropagator` preserves source constraints. `EgressGuard` evaluates the actual sink and all recipients immediately before release.
- **Alternatives:** authorize only the initiating person; trust a channel name; assume summaries are public.
- **Consequences:** more metadata and occasional private-only delivery. Authorization to read a record never implies permission to redistribute it.

### ADR-08 — Make the remote commit boundary explicit

- **Context:** a local database transaction cannot atomically settle an external payment.
- **Decision:** `ExecutionCoordinator` commits a uniquely identified intent with audit and reservations. `ToolHandler` uses downstream conditional execution and idempotency, with reconciliation for uncertain outcomes.
- **Alternatives:** synchronous check then unconditional write; blind retries; assume distributed exactly-once execution.
- **Consequences:** users see accepted versus completed status. Unsupported sensitive providers require a human path; recovery and deduplication become explicit integration requirements.
