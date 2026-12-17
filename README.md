# Awesome Authorization [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<div align="center">

[![Awesome Authorization](media/logo.svg)](https://github.com/kanywst/awesome-authorization)

</div>

> Determining what an authenticated user or service is permitted to do.

## Contents

- [Policy Engines \& Frameworks](#policy-engines--frameworks)
- [Standards \& Specifications](#standards--specifications)
- [Authorization as a Service](#authorization-as-a-service)
- [Access Control Models](#access-control-models)
- [Real-World Implementations](#real-world-implementations)
- [Security](#security)
- [Articles \& Tutorials](#articles--tutorials)
- [Videos \& Talks](#videos--talks)
- [Books](#books)

## Policy Engines & Frameworks

### General Purpose

- [OPA (Open Policy Agent)](https://www.openpolicyagent.org/) - CNCF graduated. General-purpose policy engine with its own language (Rego).
- [Cedar](https://www.cedarpolicy.com/) - Policy language and engine by AWS, now a CNCF Sandbox project. Designed to be analyzable and expressive.
- [Casbin](https://casbin.apache.org/) - Supports ACL, RBAC, ABAC, etc. Has adapters for many languages and storage backends. Apache Incubating project.
- [Cerbos](https://cerbos.dev/) - Self-hosted authorization layer. Policies are defined in YAML/JSON with built-in testing support.
- [Open Policy Administration Layer (OPAL)](https://github.com/permitio/opal) - Keeps policies and data in sync across policy engines in real time.
- [Pomerium](https://www.pomerium.com/) - Identity-aware reverse proxy that enforces context-aware authorization policies.
- [Biscuit](https://www.biscuitsec.org/) - Capability-based authorization token format with Datalog policies, offline verification, and bearer-side attenuation.

### Zanzibar-Based

Inspired by Google Zanzibar, Google's global authorization system built around relationship-based access control.

- [SpiceDB](https://github.com/authzed/spicedb) - Zanzibar-inspired database for fine-grained permissions by Authzed.
- [OpenFGA](https://github.com/openfga/openfga) - Fine-grained authorization engine, originally from Auth0. CNCF Incubating project.
- [Permify](https://github.com/Permify/permify) - Zanzibar-inspired authorization service for fine-grained access control. Acquired by FusionAuth in 2025.
- [Ory Keto](https://github.com/ory/keto) - Go implementation of Zanzibar. Part of the Ory ecosystem.
- [Topaz](https://github.com/aserto-dev/topaz) - Open-source authorizer combining the Zanzibar model with OPA.

### Kubernetes-Native

- [OPA Gatekeeper](https://github.com/open-policy-agent/gatekeeper) - Kubernetes admission controller using OPA policies.
- [Kyverno](https://kyverno.io/) - Kubernetes-native policy engine for validation, mutation, and generation.
- [Kubewarden](https://www.kubewarden.io/) - Policy engine for Kubernetes using WebAssembly.
- [Kubernetes ValidatingAdmissionPolicy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/) - Built-in Kubernetes admission policies written in CEL and evaluated in the API server, with no webhook. Stable since Kubernetes 1.30.

### Data Platforms

- [Apache Ranger](https://ranger.apache.org/) - Centralized authorization and auditing for data platforms such as HDFS, Hive, Trino, and Kafka, with row filtering and column masking.

### AuthZEN Implementations

- Cerbos - Has AuthZEN PDP API support. See [General Purpose](#general-purpose).
- [Topaz](https://www.topaz.sh/) - Has AuthZEN evaluation API support. See [Zanzibar-Based](#zanzibar-based).
- [Keycloak](https://www.keycloak.org/2026/05/authzen-as-experimental-feature) - Ships experimental AuthZEN PDP support as of Keycloak 26.7, exposing the evaluation API and `/.well-known/authzen-configuration`.
- [Raivana](https://github.com/michaelcgood/raivana) - Open-source AuthZEN 1.0 PDP for MCP tool calls (`raivana serve-authzen`) implementing the COAZ-MCP draft binding, batch evaluations and ARAP step-up, with decisions compiled from plain-English policy to Rego or Cedar.

### Language-Specific Libraries

- [Spring Security](https://spring.io/projects/spring-security) - Security framework for Java/Spring. Handles both authn and authz.
- [Apache Shiro](https://shiro.apache.org/) - Java security framework covering authn, authz, crypto, and session management.
- [Pundit](https://github.com/varvet/pundit) - Simple authorization for Ruby on Rails using plain Ruby objects.
- [CanCanCan](https://github.com/coorasse/cancancan) - Ruby on Rails authorization. Define what users can and cannot do.
- [CASL](https://casl.js.org/) - Isomorphic JavaScript/TypeScript authorization supporting ABAC.
- [Authzed Client Libraries](https://github.com/authzed) - Official SpiceDB clients for Go, Python, Java, Ruby, and Node.js.
- [django-guardian](https://github.com/django-guardian/django-guardian) - Per-object permissions for Django, stored in the database.
- [Laravel Authorization](https://laravel.com/framework/docs/authorization) - Gates and policies for authorization in Laravel.

## Standards & Specifications

### OpenID AuthZEN

- [AuthZEN Specification](https://openid.net/wg/authzen/) - OpenID standard for a REST API for authorization decisions (PDP/PEP), approved as a [Final Specification](https://openid.net/authorization-api-1-0-final-specification-approved/) on 2026-01-12.
- [AuthZEN Interop](https://github.com/openid/authzen) - Interoperability tests for AuthZEN implementations.

### Identity & Federation

- [OAuth 2.0 (RFC 6749)](https://datatracker.ietf.org/doc/html/rfc6749) - The standard framework for delegated authorization.
- [OAuth 2.1 (Draft)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1) - Consolidates OAuth 2.0 and its best practice RFCs into one spec.
- [OpenID Connect (OIDC)](https://openid.net/developers/how-connect-works/) - Identity layer on top of OAuth 2.0.
- [UMA 2.0 (User-Managed Access)](https://docs.kantarainitiative.org/uma/wg/rec-oauth-uma-grant-2.0.html) - OAuth-based protocol enabling users to control access to their resources.
- [GNAP (RFC 9635)](https://datatracker.ietf.org/doc/html/rfc9635) - Grant Negotiation and Authorization Protocol. A ground-up alternative to OAuth 2.0.
- [OAuth Transaction Tokens (Draft)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-transaction-tokens) - Short-lived signed JWTs that preserve user, workload, and authorization context across multi-service call chains. IETF OAuth WG draft.
- [OAuth Identity Chaining Across Domains (Draft)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-chaining) - Preserves identity and authorization across OAuth trust domains by combining token exchange (RFC 8693) and JWT grants (RFC 7523). IETF OAuth WG draft.
- [OAuth Identity Assertion JWT Authorization Grant (Draft)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant) - Enterprise IdP evaluates policy and issues a JWT grant (ID-JAG) that a client exchanges for a scoped access token at another app. Basis of MCP Enterprise-Managed Authorization. IETF OAuth WG draft.

### Agent & AI Authorization

- [MCP Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) - OAuth 2.1-based authorization model in the Model Context Protocol. Defines how AI clients obtain and present tokens to MCP servers.
- [AI Identity Management System (Draft)](https://datatracker.ietf.org/doc/html/draft-ietf-wimse-aims) - Best-practice framework for authenticating and authorizing AI agents by composing SPIFFE/WIMSE, OAuth, Transaction Tokens, and AuthZEN. Defines no new protocol. IETF WIMSE WG draft.

### Workload Identity

- [SPIFFE](https://spiffe.io/) - Secure Production Identity Framework for Everyone. Provides cryptographic identity to workloads (CNCF).
- [SPIRE](https://spiffe.io/docs/latest/spire-about/) - Production-ready SPIFFE runtime.

### Policy Standards

- [XACML](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) - XML-based standard for ABAC policies. Mature but verbose.

## Authorization as a Service

- [Auth0 Fine Grained Authorization](https://auth0.com/fine-grained-authorization) - Managed OpenFGA by Auth0/Okta.
- [Authzed](https://authzed.com/) - Managed SpiceDB. Zanzibar-style fine-grained permissions.
- [Permit.io](https://www.permit.io/) - Full-stack authorization with a policy management UI and OPAL.
- [Oso](https://www.osohq.com/oso-for-apps) - Managed authorization using the Polar policy language. Acquired by Tiny in 2026.
- [Cerbos Hub](https://www.cerbos.dev/product-cerbos-hub) - Managed Cerbos policy deployment and testing.
- [Amazon Verified Permissions](https://aws.amazon.com/verified-permissions/) - Managed Cedar-based authorization service by AWS.
- [WorkOS FGA](https://workos.com/docs/fga) - Fine-grained authorization built on the Warrant engine.
- [Axiomatics](https://www.axiomatics.com/) - Enterprise ABAC platform. Acquired by Leonardo in 2025.
- [PlainID](https://www.plainid.com/) - Policy-based access control for enterprises.

## Access Control Models

- [RBAC](https://csrc.nist.gov/projects/role-based-access-control) - Role-Based Access Control. Permissions are assigned to roles, roles to users.
- [ABAC](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) - Attribute-Based Access Control. Decisions based on attributes of users, resources, and context.
- [ReBAC](https://doi.org/10.1145/1943513.1943539) - Relationship-Based Access Control. Access depends on relationships between entities; see Zanzibar.
- [PBAC](https://csrc.nist.gov/glossary/term/policy_based_access_control) - Policy-Based Access Control. Policies evaluate access requests dynamically.
- [DAC](https://csrc.nist.gov/glossary/term/discretionary_access_control) - Discretionary Access Control. Resource owners decide who gets access.
- [MAC](https://csrc.nist.gov/glossary/term/mandatory_access_control) - Mandatory Access Control. System-enforced, based on security labels.
- [ACL](https://csrc.nist.gov/glossary/term/access_control_list) - Access Control Lists. Per-object lists of who can do what.

## Real-World Implementations

How companies do authorization at scale.

- [Google Zanzibar (Paper)](https://research.google/pubs/pub48190/) - Google's global, consistent authorization system.
- [Airbnb Himeji](https://medium.com/airbnb-engineering/himeji-a-scalable-centralized-system-for-authorization-at-airbnb-341664924574) - Centralized authz system, Zanzibar-based.
- [Netflix ABAC on SpiceDB](https://netflixtechblog.com/abac-on-spicedb-enabling-netflixs-complex-identity-types-c118f374fa89) - How Netflix handles complex identity types with SpiceDB.
- [Carta AuthZ](https://medium.com/building-carta/authz-cartas-highly-scalable-permissions-system-782a7f2c840f) - Scalable permissions system, also Zanzibar-based.
- [Uber ABAC](https://www.uber.com/blog/attribute-based-access-control-at-uber/) - Centralized ABAC across microservices.
- [LinkedIn Authorization at Scale](https://engineering.linkedin.com/blog/2019/03/authorization-at-linkedins-scale) - High-performance authz for microservices.
- [Reddit Advertising Authorization](https://www.reddit.com/r/RedditEng/comments/13vttm8/evolving_authorization_for_our_advertising/) - Fine-grained authz for their ad platform.
- [Figma Custom Permissions DSL](https://www.figma.com/blog/how-we-rolled-out-our-own-permissions-dsl-at-figma/) - Figma built their own DSL for permissions.
- [Intuit AuthZ](https://medium.com/intuit-engineering/authz-intuits-unified-dynamic-authorization-system-bea554d18f91) - XACML-based unified authz system.
- [AppsFlyer Microservices Authorization](https://medium.com/appsflyerengineering/authorization-solution-for-microservices-architecture-a2ac0c3c510b) - Authz patterns in microservices.
- [Ubicloud ABAC Learnings](https://www.ubicloud.com/blog/learnings-from-building-a-simple-authorization-system-abac) - Lessons from building a simple ABAC system.
- [Slack Role Management](https://slack.engineering/role-management-at-slack/) - Slack's transition from coarse roles to granular RBAC with a dedicated Go permissions service.
- [Notion Custom Agent Security](https://www.notion.com/blog/how-we-built-security-into-custom-agents) - Permission model for AI agents acting on behalf of users in shared workspaces.
- [Infisical Folder-Based RBAC](https://infisical.com/blog/folder-based-rbac) - Why Infisical layered folder grants onto its CASL-based roles instead of migrating to Zanzibar, including cache invalidation.

## Security

- [OWASP Top 10 - Broken Access Control](https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/) - Ranked #1 in the OWASP Top 10: 2025, found in 100% of tested applications.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) - Authz best practices.
- [OWASP API Security Top 10](https://api-security.owasp.org/) - Top API security risks, including broken authz.
- [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) - Framework for autonomous AI agents focusing on overprivileged non-human identities (NHI) and delegated privilege abuse.
- [Insecure Direct Object References (IDOR)](https://portswigger.net/web-security/access-control/idor) - One of the most common access control vulnerabilities.
- [CISA/NSA IDOR Advisory](https://www.theregister.com/2023/07/29/cisa_nsa_idor_australia/) - Joint advisory on IDOR prevalence.

## Articles & Tutorials

- [API Tokens: A Tedious Survey](https://fly.io/blog/api-tokens-a-tedious-survey/) - Tour of API security approaches.
- [Authorization in a Microservices World](https://www.alexanderlolis.com/authorization-in-a-microservices-world) - Patterns for authz in microservices.
- [AWS - AuthZ for SaaS Multi-Tenant Apps](https://docs.aws.amazon.com/prescriptive-guidance/latest/saas-multitenant-api-access-authorization/welcome.html) - How to set up authz in multi-tenant apps on AWS.
- [Permissions Systems: Category Notes](https://kojo.blog/permissions-sytems/) - Landscape overview of permissions systems.
- [What Do Authentication and Authorization Mean in Zero Trust?](https://thenewstack.io/what-do-authentication-and-authorization-mean-in-zero-trust/) - Authn vs authz in zero trust.
- [Feature Flags and Authorization Abstract the Same Concept](https://ntietz.com/blog/feature-flags-and-authorization/) - Interesting comparison of the two.
- [Why Google Zanzibar Shines at Building Authorization](https://workos.com/blog/google-zanzibar-authorization) - What makes Zanzibar a good fit for app authz.
- [MCP and Zero Trust: Securing AI Agents With Identity and Policy](https://www.cerbos.dev/blog/mcp-and-zero-trust-securing-ai-agents-with-identity-and-policy) - Applying authz to AI agents via MCP.
- [Multi-Tenant Permissions Done Right](https://workos.com/blog/multi-tenant-permissions-slack-notion-linear) - Patterns extracted from how Slack, Notion, and Linear handle role explosion at scale.
- [Cloudflare - Managed OAuth for Access](https://blog.cloudflare.com/managed-oauth-for-access/) - Uses RFCs 7591, 7636, and 9728 to make internal apps agent-ready with per-user attribution instead of shared service accounts, avoiding the confused deputy problem.

## Videos & Talks

- [BSides Basingstoke - IAM Very Confused (2025)](https://tomcope.com/talk/2025-06-25-bsides-basingstoke-2025/) - Beginner-friendly tour of modern IAM and authz concepts, with video and slides.
- [Hashicorp - Microservice Authentication and Authorization (2019)](https://www.youtube.com/watch?v=ZjPF8yZ83Wo) - Authn/authz patterns for microservices.
- [Deloitte - Zero Trust with ABAC (2022)](https://www.youtube.com/watch?v=-XFn85HtVDA) - ABAC in zero trust architecture.
- [Zanzibar at @Scale 2019](https://www.facebook.com/atscaleevents/videos/scale-2019-zanzibar-googles-consistent-global-authorization-system/524366141717632/) - Google presenting Zanzibar.
- [Zanzibar Academy](https://zanzibar.academy/) - Learning resources about Zanzibar by Auth0.

## Books

- [Solving Identity Management in Modern Applications](https://link.springer.com/book/10.1007/978-1-4842-8261-8) - Authn, authz, and identity management patterns (Apress).
- [OAuth 2 in Action](https://www.manning.com/books/oauth-2-in-action) - Deep dive into OAuth 2.0 (Manning).
- [Authorization in Action](https://www.manning.com/books/authorization-in-action) - Policy-based access control unifying RBAC, ABAC, and ReBAC with Cedar, from SaaS and APIs to AI agents (Manning).

## Contributing

Contributions welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.
