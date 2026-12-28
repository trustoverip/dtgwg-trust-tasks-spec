## Appendices

### Appendix A: Example Trust Task Specification

*This appendix is informative.*

This appendix shows the elements an individual [[ref: Trust Task specification]] declares in order to satisfy [Specification Requirements](#specification-requirements). The declarations below are those of the registered `acl/change-role` 0.1 specification, brought up to this framework version: the registry entry predates several of the declarations shown and is being updated to match ([Appendix B](#appendix-b-changelog)). That registry entry, not this appendix, is normative for the task itself.

#### Front Matter

| Declaration | Value |
|---|---|
| Slug | `acl/change-role` |
| Version | `0.1` |
| [[ref: Type URI]] | `https://trusttasks.org/spec/acl/change-role/0.1` |
| Target framework version | `0.8.0` |
| Maturity level | `draft` |
| `issuer` party | The changing authority. **REQUIRED**. No [[ref: VID]] scheme restriction is declared. `identifierScope: pairwise`. |
| `recipient` party | The ACL maintainer. **REQUIRED**. No *VID* scheme restriction is declared. `identifierScope: pairwise`. |
| Outcome | The *issuer* records to the *recipient* the transition of a subject's role within an access-control list, subject to an optimistic concurrency check against the subject's prior role. |
| Proof requirement | **REQUIRED**. Rationale: role changes are the highest-impact ACL operation — a promotion extends privilege, a demotion withdraws it — so a non-repudiable, transport-independent record is necessary for audit, dispute resolution, and downstream parties that retained the prior grant (see [When to Include a Proof](#when-to-include-a-proof)). No cryptosuite is required beyond the baseline of [Cryptosuites](#cryptosuites). |
| `issuedAt` requirement | **REQUIRED**. Rationale: a role change overwrites the entry rather than incrementing it, so a stale copy applied out of order silently reinstates a role an operator has already moved the subject off; the issue time is what lets the maintainer order two changes to the same entry and refuse the older one. The task is *consequential*, so this is also required by [Specification Requirements](#specification-requirements) item 17. The specification does not narrow the *consumer*'s acceptance window. |
| Side effects | `mutating` — reassigns a subject's role in the ACL; recoverable by changing it back. |
| Exposure | `discloses: none`, `actsAsSubject: false`, `ingests: personal`. Rationale: the request names the subject by *VID* and may carry a free-text `reason` about them. |
| Retention | `durable`. Rationale: the maintainer keeps the change, and the signed request that made it, as the audit record of who changed the subject's role; that audit is what the proof requirement exists for. |
| Delivery | `synchronous` — the changing authority waits for the maintainer's response. |
| Retry class | `harmless` — the change sets the subject's role, so a repeat leaves the role as the first left it; the optimistic check against `fromRole` refuses a repeat after the role has moved on. No `idempotencyKey` is required. |
| Subject path | `/subject` |
| JSON-LD `@context` | Not published at this version. |

Two further declarations are made in the specification's prose rather than in front matter:

* **Authorization evidence** ([Specification Requirements](#specification-requirements) item 15). The task presupposes that the *issuer* holds authority to change roles in the maintainer's access-control list — typically an administrative role in that same list. Whether it does is decided by the maintainer's own policy ([Consumer Requirements](#consumer-requirements) item 10); a verified `proof` establishes who asked, not that they may.
* **Free-text members** ([Specification Requirements](#specification-requirements) item 19). `reason` is the one free-text member, bounded by `maxLength` 1024. It is read by the maintainer's operators and appears in its audit log, so it is retained with the change. It is authored by the *issuer*, whose `proof` covers it, and is rendered as the *issuer*'s statement, never as the maintainer's.

#### Payload JSON Schema

Served at the *Type URI* under content negotiation for `application/schema+json`. The `$defs.Response` sub-schema is the payload of the `#response` variant defined in [Request and Response Variants](#request-and-response-variants); `$ref` values are relative to the schema's own position in the registry.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://trusttasks.org/spec/acl/change-role/0.1",
  "title": "ACL Change Role — payload",
  "type": "object",
  "additionalProperties": false,
  "required": ["subject", "fromRole", "toRole"],
  "properties": {
    "subject": {
      "type": "string",
      "description": "VID of the party whose role is changing."
    },
    "fromRole": {
      "type": "string",
      "minLength": 1,
      "description": "The subject's prior role. Used by the maintainer for the optimistic concurrency check."
    },
    "toRole": {
      "type": "string",
      "minLength": 1,
      "description": "The role to transition the subject to."
    },
    "reason": {
      "type": "string",
      "maxLength": 1024,
      "description": "Optional human-readable rationale."
    },
    "ext": {
      "$ref": "../../../_framework/0.8/framework.schema.json#/$defs/Ext",
      "description": "Ecosystem-defined extension members per the framework's ext rules."
    }
  },
  "$defs": {
    "Response": {
      "$anchor": "response",
      "title": "ACL Change Role — response payload",
      "description": "The success response to an acl/change-role request. Carried in a Trust Task document whose type is https://trusttasks.org/spec/acl/change-role/0.1#response.",
      "type": "object",
      "additionalProperties": false,
      "required": ["entry"],
      "properties": {
        "entry": {
          "description": "The AclEntry the maintainer now holds for the subject. entry.role MUST equal the request's payload.toRole.",
          "$ref": "../../_shared/0.1/acl-entry.schema.json#/$defs/AclEntry"
        },
        "ext": {
          "$ref": "../../../_framework/0.8/framework.schema.json#/$defs/Ext",
          "description": "Ecosystem-defined extension members per the framework's ext rules."
        }
      }
    }
  }
}
```

#### Task-Specific Error Codes

| Code | Meaning | Default `retryable` | `details` shape |
|---|---|---|---|
| `acl/change-role:roleNotRecognized` | The `fromRole` or `toRole` string is not part of the ACL maintainer's role vocabulary. | `false` | `{ "offendingRole": <string>, "knownRoles": <array of string> }` |
| `acl/change-role:stateMismatch` | The subject's current role does not match `payload.fromRole`; the change was based on stale state. | `true` | `{ "currentRole": <string> }` |

Both codes are namespaced under the emitting specification's own slug, per rule 1 of [Extension by Individual Trust Task Specifications](#extension-by-individual-trust-task-specifications). The `details` JSON Schema fragment for `acl/change-role:roleNotRecognized` is:

```json
{
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "offendingRole": { "type": "string" },
    "knownRoles": {
      "type": "array",
      "items": { "type": "string" }
    }
  }
}
```

#### An Example Conforming Document

```json
{
  "id": "1b3c5e2a-1b81-4d3e-9b51-7a3c89e3d1f2",
  "type": "https://trusttasks.org/spec/acl/change-role/0.1",
  "issuer": "did:web:org.example",
  "recipient": "did:web:maintainer.example",
  "issuedAt": "2026-06-10T14:00:00Z",
  "payload": {
    "subject": "did:web:bob.example",
    "fromRole": "member",
    "toRole": "moderator",
    "reason": "Promoted after six months of community contributions."
  },
  "proof": {
    "type": "DataIntegrityProof",
    "cryptosuite": "eddsa-jcs-2022",
    "verificationMethod": "did:web:org.example#key-1",
    "created": "2026-06-10T14:00:00Z",
    "proofPurpose": "authentication",
    "proofValue": "z5xy..."
  }
}
```

This document carries a `proof` member because the specification declares `proof` as **REQUIRED** in [Front Matter](#front-matter). A [[ref: consumer]]:

1. Matches the document's `type` against the *Type URIs* it supports, dereferencing it where needed, to learn the *target framework version* (`0.8.0`), and fetches the framework schema at `https://trusttasks.org/spec/trust-task/0.8.0`. The outer document structure is validated against it.
2. Fetches the payload schema at the same `type` URI under content negotiation for `application/schema+json`. The `payload` is validated against it.
3. Verifies the `proof` per [Proof](#proof) against the *VID* in `issuer`.
4. Confirms `recipient` matches the consumer's own *VID*, and that `issuedAt` does not lie in the consumer's own future beyond its skew tolerance. This document declares no `expiresAt`; where one is present it is checked here too.
5. Applies the checks the specification adds on top of the framework's — for `acl/change-role`, that the subject's current role equals `payload.fromRole`, failing which the *consumer* answers `acl/change-role:stateMismatch`. The framework knows nothing of this check; it is the part [Specification Requirements](#specification-requirements) obliges each specification to state for itself.
6. Decides under its own policy whether the *issuer* may change roles in this list ([Consumer Requirements](#consumer-requirements) item 10), and records the document's `id` so that a second arrival does not change the role again (item 11).

If any step fails, the *consumer* returns an [[ref: error response]] per [Error Responses](#error-responses).

### Appendix B: Changelog

*This appendix is informative.*

#### Framework version 0.8.0

This revision is **additive**. Every document conforming to 0.7.0 still conforms. A document gains one optional top-level member, `idempotencyKey`, and the standard error codes gain `idempotencyKeyReused` and `idempotencyOutcomeUnknown`. A *Trust Task specification* gains two optional front-matter declarations, `delivery` and `retryClass`, each with a stated default. The new obligations bind only where a specification targets 0.8.0: there a *consumer* must honor `idempotencyKey` for a task whose retry class is `duplicating`, which an undeclared task is, and every *consumer* must recognize the two new codes. The changes were driven by the operations requirements of the Verifiable Trust Infrastructure specification (its retry, idempotency, replay and delivery-mode requirements), which a task definition had no standard way to carry.

* **The idempotency key ([The `idempotencyKey` Member](#the-idempotencykey-member), [Consumer Requirements](#consumer-requirements) item 14).** Item 11 keys duplicate execution by `id`, so it recognizes one document delivered twice and not one operation delivered in two documents. A *producer* whose request went stale on the way therefore had no safe way to deliver it again: a re-stamped document under the old `id` is refused with `idConflict`, and a new document under a fresh `id` is performed a second time. Idempotency was left task-specific, with no standard member. The new `idempotencyKey` names the operation across every document that requests it. It is scoped to the *issuer*, the operation (the *Type URI* without its version or fragment), and the *recipient*; a specification may scope it otherwise, for example to an originator in its payload, and must say so. Two documents under one key make the same request when they agree in every member but `id`, `issuedAt`, `expiresAt` and `proof`. A *consumer* performs the operation at most once per key, answers the same request with the recorded outcome, refuses a different request with `idempotencyKeyReused`, refuses with `idempotencyOutcomeUnknown` where it cannot tell whether an earlier attempt took effect, and keeps the record through restarts until the last document under the key could no longer be accepted.

* **A duplicate of a keyed operation is answered with its original outcome ([Consumer Requirements](#consumer-requirements), *Disposition of a duplicate*).** Returning the previous result to a duplicate was a **SHOULD**. Where the duplicate carries a key the *consumer* must honor, it is now a **MUST**: the *consumer* holds the outcome under item 14 anyway, and an honest redelivery refused or left unanswered tells its *producer* an operation failed when it did not. Unkeyed duplicates keep the **SHOULD**, and a different document under an accepted `id` is still refused with `idConflict`.

* **Two new standard error codes ([Standard Error Codes](#standard-error-codes)).** `idempotencyKeyReused` (same key, different request) and `idempotencyOutcomeUnknown` (an earlier attempt's outcome was not recorded) refuse the key, not the request. Each is distinct from `idConflict`, which remains the refusal for the same `id` with different content, because the *producer*'s next step differs for each.

* **Delivery mode ([Specification Requirements](#specification-requirements) item 24).** A specification may declare `delivery: synchronous` or `delivery: asynchronous`; absent means `synchronous`. For an `asynchronous` task a *consumer* honors `expiresAt` rather than refusing the document under its maximum age, and may bound it by an expiry horizon that it applies in place of a later expiry rather than refusing the document. For a `synchronous` task it may end acceptance at its maximum age. *Bounding the record* now refers to these bounds.

* **Retry class ([Specification Requirements](#specification-requirements) item 25).** A specification may declare `retryClass` as `none`, `harmless` or `duplicating`; absent means `duplicating`. The class grades what a repeat costs, separately from the side-effect class, and decides whether a *consumer* must honor keys. It does not disapply item 11; the prose declaration that repeated execution is safe is still the only thing that does, and is barred for a `duplicating` task.

* **Retrying in a new document ([Retry Semantics](#retry-semantics), [Document Lifecycle](#document-lifecycle)).** A *producer* that delivers an operation again in a new document carries the original's key and every compared member unchanged, and must not do so for an unkeyed `duplicating` task. A new document under a bound key is treated as a re-arrival of the document that bound it.

* **A key newer than the cached document ([Proof Purpose and Verification Relationship](#proof-purpose-and-verification-relationship)).** A *consumer* whose cached controller document does not list a verification method **SHOULD** resolve the document again, once and with a limit per identifier, before it rejects the proof. Without that, an *issuer* that adds a signing key is refused by each *consumer* until its cached copy expires, and under the published-algorithm rule it cannot leave the new key out.

* **The term *idempotency key*** is added to the terminology, and Appendix A now targets 0.8.0 and declares its delivery mode and retry class.

* **Companion changes in the registry.** What remains is to publish a 0.8 framework envelope schema, adding `idempotencyKey` with the bound of `id`; to publish a new `trust-task-error` version whose closed list of standard codes gains `idempotencyKeyReused` and `idempotencyOutcomeUnknown`; to validate the `delivery` and `retryClass` front-matter keys, and the rule that `retryClass: none` requires `sideEffects.level: none`, in the registry build; and to bring the `acl/change-role/0.1` entry into line with [Appendix A](#appendix-a-example-trust-task-specification).

#### Framework version 0.7.0

This revision is **additive**. Every document conforming to 0.6.0 still conforms. A *Trust Task specification* may opt into one new optional member inside `payload`, `extCritical`, and the standard error codes gain `unsupportedExtension`. It widens what a private specification may use as its *Type URI*, names a baseline cryptosuite that every *consumer* verifies, and lets a *producer* mark an `ext` namespace critical. Three changes can require work from an existing *consumer*: one that parses *Type URIs* by assuming `https` must be updated before it can accept documents of a private specification that uses another scheme, one that cannot verify `eddsa-jcs-2022` must add it, and every *consumer* must recognize the new standard code ([Standard Error Codes](#standard-error-codes)).

* **A private *Type URI* may be any absolute URI ([Type URI](#type-uri), [Private and Unpublished Trust Task Specifications](#private-and-unpublished-trust-task-specifications)).** The scheme had to be `https`, which tied every specification's name to DNS and a certificate authority even where no *consumer* ever dereferences it. Specifications in the public registry keep the `https://trusttasks.org/spec/<slug>/<MAJOR.MINOR>` form unchanged. A private specification may now also be named by a DID URL, a URN, or any other absolute URI whose scheme is not `http`. Every form except URNs uses the existing path shape, ending `/spec/<slug>/<MAJOR.MINOR>`; a URN ends `:spec:<slug-segments>:<MAJOR.MINOR>`, with the slug's `/` written as `:`. The slug and version grammars, the reserved slugs and the reserved fragments apply to every form, and `http` is excluded from every form.

* **A *Type URI* is a name ([Type URI](#type-uri)).** The framework now states what it already assumed: a *consumer* matches `type` by exact string equality and need not dereference it. Content negotiation applies only to `https` *Type URIs*. A specification whose *Type URI* is not dereferenced distributes its document and schema out of band, and a *consumer* authenticates their source as it would any schema not embedded at build time. The producer requirement and the payload-schema requirement that assumed content negotiation now allow for this.

* **Corrected private-URI example.** The first private example in [Private and Unpublished Trust Task Specifications](#private-and-unpublished-trust-task-specifications) omitted the `/spec/` segment that the slug-extraction rule in [Type URI](#type-uri) depends on.

* **A baseline cryptosuite ([Cryptosuites](#cryptosuites)).** The framework left the suite open and named no floor, so two conforming implementations were not guaranteed to verify each other's proofs. Every conforming *consumer* **MUST** now verify `eddsa-jcs-2022`. This is a floor on verification, not a constraint on signing: a *producer* chooses the suite from its key, signs with the baseline when it does not know what the *consumer* verifies, and may sign with another suite where the specification, a trust framework, or the *recipient*'s published keys indicate the *consumer* verifies it. *Consumers* **SHOULD** also verify `ecdsa-jcs-2019` with P-256, for hardware-backed signers. A `proof` in a suite the *consumer* does not implement is rejected with `proofInvalid`, never treated as absent. A *Trust Task specification* may require a particular suite.

* **Quantum-resistant suites pinned to the W3C draft.** `mldsa44-jcs-2024` (ML-DSA-44) and `slhdsa128-jcs-2024` (SLH-DSA-SHA2-128s) are not part of the baseline, but their identifiers and Multikey encodings are pinned to the W3C Quantum-Resistant Cryptosuites draft so that early adopters interoperate. A later change in the draft is adopted as a new entry, not a reinterpretation.

* **A producer may mark an `ext` namespace critical ([Marking a Namespace Critical](#marking-a-namespace-critical)).** Rule 5 of [The `ext` Extension Member](#the-ext-extension-member) makes every namespace safe to ignore, so a *producer* could not tell an ignored namespace from an understood one, and a *consumer* that dropped a namespace the document's meaning depends on reached a verdict the *producer* never asked for. A *Trust Task specification* that allows `ext` at an object level **MAY** now also allow a sibling `extCritical` array naming namespaces that are critical. A *consumer* that does not recognize a critical namespace **MUST** reject the document with the new standard error code `unsupportedExtension` ([Standard Error Codes](#standard-error-codes)). A *producer* **MUST NOT** mark a namespace that is merely useful, and **SHOULD** establish support before marking. Opting in is per specification and per object level, so no existing document changes meaning.

* **Examples sign with the baseline suite.** Example 1 in [Top-Level Members](#top-level-members), the error-response example and the example in [Appendix A](#appendix-a-example-trust-task-specification) carried `eddsa-rdfc-2022`, which a *consumer* is not required to verify. They now sign with `eddsa-jcs-2022`, the baseline named in [Cryptosuites](#cryptosuites).

* **The Abstract states the bilateral model.** The Abstract spoke of work "between two or more parties" while [Terminology](#terminology) defines each document as bilateral. The Abstract now says that exchanges between more than two parties are made of bilateral documents the framework links.

* **A group as a party ([The `issuer` and `recipient` Members](#the-issuer-and-recipient-members)).** A new non-normative note: a group that holds an authority jointly, such as under a threshold key, is a *party* when it has its own *VID*, and whether a given member may act for it is an authorization question, not a matter for the envelope.

* **A private transport binding is named like a private *Type URI* ([Binding Namespace](#binding-namespace)).** A private binding URI had to use "an authority the publisher controls", with no shape stated. It now takes the same forms as a private *Type URI*: a path ending `/binding/<slug>/<MAJOR.MINOR>` under an HTTPS authority or a DID, or a URN ending `:binding:<slug-segments>:<MAJOR.MINOR>`. It still **MUST NOT** use `https://trusttasks.org/`, `http` is excluded, and the publisher-controlled namespace is a **SHOULD**, as it is for a private *Type URI*. Only an `https` binding URI is dereferenced.

* **Security considerations for suites and criticality ([Cryptosuite Downgrade](#cryptosuite-downgrade), [Stripping a Criticality Marking](#stripping-a-criticality-marking)).** Two new subsections set out what the baseline cryptosuite and `extCritical` do and do not protect against: a substituted or removed proof, an *issuer* key of a weaker type, and a marking removed from or added to an unsigned document.

* **Producer obligations for `extCritical` ([Producer Requirements](#producer-requirements)).** The producer rules of [Marking a Namespace Critical](#marking-a-namespace-critical) are restated where the other producer obligations are listed.

* **Slugs are scoped to their authority ([Type URI](#type-uri), [Pattern Grammar](#pattern-grammar)).** A private specification may share a slug with a registry specification. Because a private specification can never be named under `https://trusttasks.org/`, the two *Type URIs* never collide: a *Type URI* identifies a specification by its whole string, and a discoverer chooses among discovery results by that string, not by slug.

* **A specification may mention ceremonies ([The `ceremony` Member](#the-ceremony-member)).** The rule that a specification **MUST NOT** declare anything about ceremonies is relaxed: it **MAY** refer to them in prose, and still **MUST NOT** make conformance depend on being a ceremony step or constrain the `ceremony` member.

* **`unsupportedType` for an unpublished reserved type ([Reserved Response-Type Slugs](#reserved-response-type-slugs)).** A *consumer* that answers a document of a reserved type whose specification is not yet published now returns `unsupportedType`; it returned `unsupportedVersion`, which implies the type was recognized.

* **`validated` may lead to `expired` ([Document Lifecycle](#document-lifecycle)).** A document can expire between validation and acceptance, and the table now permits the transition. Its validation checks also include the timestamp window of [Consumer Requirements](#consumer-requirements) item 13.

* **Appendix A brought up to date.** The example now targets 0.7.0 and makes the declarations current [Specification Requirements](#specification-requirements) expect: `identifierScope`, `exposure.ingests`, `retention`, authorization evidence and the free-text `reason` member. The consumer walkthrough adds the authorization and duplicate-execution steps.

* **Editorial fixes.** Text that still assumed every *Type URI* is dereferenced — the payload-schema, JSON-LD context and schema-validation rules — now allows for out-of-band distribution. Stale statements about the discovery specification's `proof` requirement, and phrases dated "this version" that meant 0.5.0 or 0.4.0, are corrected. Member lists now name `parentThreadId`, `ceremony` and `extCritical` where they were missing. The restated slug-reservation rule matches [Type URI](#type-uri), and cross-references in [Marking a Namespace Critical](#marking-a-namespace-critical) name the `ext` rules they mean. RFC 6901 is added to the references. Example 4 now precedes Example 4a, and Example 5 no longer reuses Example 4's thread. Spelling is US throughout, grammar fixes are made, and BCP 14 keywords are bolded where they had been left plain.

* **Companion changes in the registry.** What remains is to publish a 0.7 framework envelope schema, which adds the `ExtCritical` `$def` that [Marking a Namespace Critical](#marking-a-namespace-critical) refers specifications to; to publish `trust-task-error/0.6`, whose closed list of standard codes gains `unsupportedExtension`; and to bring the `acl/change-role/0.1` entry into line with [Appendix A](#appendix-a-example-trust-task-specification).

#### Framework version 0.6.0

This revision is **additive**. The document wire format gains no member and loses none, and every document conforming to 0.5.0 still conforms. It adds one new obligation on *consumers*, and one on *Trust Task specifications*. Each applies only where an exchange is cited from outside the framework as evidence that it completed.

* **Evidence that a cited exchange completed ([Evidence That a Cited Exchange Completed](#evidence-that-a-cited-exchange-completed)).** [Binding a Citation to the Document It Names](#binding-a-citation-to-the-document-it-names) fixed *which* exchange a citation names, and said nothing about whether that exchange **completed**. A credential citing a cancelled, failed or still-open exchange binds as well as one citing a completed exchange. The completion rule lived instead in individual *Trust Task specifications* (`witness/session/submit/0.1`, `vetting/session/0.1`) and in the companion credential specification, and none of those versions generalized. [[ref: Outcome evidence]] is now defined once. It is the initiating document together with a terminal success document, which a *consumer* relying on a citation as evidence of completion **MUST** pair by four checks:
    1. the citation binds the initiating document;
    2. the terminal document belongs to that exchange, by `threadId` routed through the initiating document **and** by the binding its governing specification declares;
    3. its `type` is the *declared* outcome-evidence response;
    4. its `proof` verifies under the initiating document's `recipient`.

    Each check closes a case a weaker rule decides wrongly: a minted `threadId`, a cancelled task's control `#response`, a response signed by the holder, and a `threadId` reused across exchanges. All four were exercised against real Trust Task documents before release.

* **Declaring outcome evidence ([Specification Requirements](#specification-requirements) item 20).** A *Trust Task specification* whose exchanges may be cited as evidence of completion declares which success response is its outcome evidence. For that response it defines a payload schema, requires `proof` and `issuedAt`, and **SHOULD** declare `durable` retention. It declares the payload members that bind the response to the initiating document: the initiating document's `id` and task digest, or, only where the initiator must also issue the citing artifact, a fresh value such as a challenge. It requires the initiating document to carry `recipient`. The declaration is made by the specification governing the **initiating** document, because an exchange may close with the response to a task conducted on its thread under another specification. A specification that declares nothing is not thereby non-conforming, but its exchanges cannot be cited as evidence of completion.

* **Outcome evidence carries the exchange's correlators ([Privacy Considerations](#privacy-considerations) item 6).** Presenting outcome evidence discloses whole Trust Task documents, including their `id`, `threadId` and both parties' identifiers, whatever the citing artifact's own proof mechanism. Whether a composed presentation is unlinkable is therefore assessed across the composition. The Verifiable Trust Infrastructure specification is added as an informative reference for that.

* **Companion changes in the registry.** The registry already carries the declarations for its two cited exchanges, `witness/session/0.1` and `vetting/session/0.1`, through an `outcomeEvidence` front-matter key that the registry build checks against item 20. What remains is to publish a 0.6 framework envelope schema, identical in shape to 0.5's, so that a specification can declare 0.6.0 as its target framework version.

#### Framework version 0.5.0

This revision is **additive**, with one deprecation. The document wire format gains no member and loses none; every document conforming to 0.4.0 still conforms. Three new front-matter declarations are **SHOULD**, each with a fail-safe reading of an absent value, so no already-published *Trust Task specification* becomes non-conforming for want of them.

* **Identifier correlation and linkability ([Identifier Correlation and Linkability](#identifier-correlation-and-linkability)).** The framework had, until this version, said nothing about what its own identifiers disclose about the parties. A census of the registry settles that this is not a hypothetical: 346 of 349 published specifications declare both `issuer` and `recipient` **REQUIRED**, and 210 declare `proof` **REQUIRED**, so the median *Trust Task document* is a signed, retainable record naming both parties in clear. [Privacy Considerations](#privacy-considerations) item 2 already observed that such a document is durable evidence of its *content*; nothing addressed what it is evidence of about the *parties*.

    Four rules, now normative. `issuer` and `recipient` **SHOULD** be relationship-scoped (pairwise) *VIDs* unless the specification states why a public identifier is intrinsic to what the task asserts. The three correlation handles — `id`, `threadId`, `ceremony.enactment` — **MUST** be freshly minted, unguessable, and **MUST NOT** be derived from subject data, an account number, a session identifier, or a counter; a UUIDv5 over a subject identifier is the subject identifier under an encoding, and a sequential counter additionally discloses volume. `issuedAt` **MAY** be coarsened where the specification does not need sub-minute freshness, because a full-precision timestamp is a fingerprint. And a `ceremony.enactment` links every counterparty in a flow by default — a [[ref: ceremony definition]] whose participation must not be linkable declares `enactmentPrivacy: blinded` rather than relying on a receipt not being handed out.

* **One document lifecycle ([Document Lifecycle](#document-lifecycle)).** The lifecycle a *consumer* follows was implied in five places — the acceptance bound of [Consumer Requirements](#consumer-requirements) item 4, the duplicate record of item 11, the re-evaluation of item 12, [Task Control](#task-control), and [Error Responses](#error-responses) — and no section named the whole set, so implementations inferred five overlapping lifecycles from one document. A normative state table now names them once (`received`, `validated`, `accepted`, `executing`, `suspended`, `responded`, `errored`, `cancelled`, `expired`), together with the reserved reply that carries each transition.

    **Silence had acquired four meanings** — success for a fire-and-forget task, nothing for `trust-task-ok`, "duplicate absorbed" under item 11, and nothing again for control notifications — and the document's own text already warned that the silence of item 11 "must not be reused to signify work half-done". The table settles on the only safe reading: the absence of a reply distinguishes no two states, and a *producer* **MUST NOT** infer any state from it. A [[ref: transport binding]] **MUST** map the table onto its own protocol, so that a `202` is not silently equated with acceptance, an acknowledged delivery with execution, or a dropped connection with cancellation.

* **Freshness ([Consumer Requirements](#consumer-requirements) item 13, [Specification Requirements](#specification-requirements) item 17).** The duplicate-execution record of item 11 is implementable only inside a bounded window, and nothing obliged a document to carry a timestamp that could place it in one — so a document with no `expiresAt` and no usable `issuedAt` never leaves the set a *consumer* must recognize, and its record has to be kept forever. A *consumer* **MUST** now reject a document whose `issuedAt` is in its own future beyond its skew tolerance, and one whose `expiresAt` is at or before its `issuedAt`. Both are `malformedRequest` rather than `expired`, because `expired` names a document that was once acceptable and neither of these ever was. A *Trust Task specification* defining a [[ref: consequential Trust Task]] **MUST** require `issuedAt`, which puts the obligation on the party that can satisfy it for nothing.

* **Retention, ingested data, and identifier scope ([Specification Requirements](#specification-requirements) items 5, 14, and 18).** Three new front-matter declarations, each **descriptive, not prescriptive** on the exact terms of items 13 and 14: none may be read as obliging a *consumer* to do anything, none may carry a consent requirement, and each has a fail-safe reading of an absent or unresolvable value.

    `retention` (`class` of `transient`, `exchange`, or `durable`, plus a `rationale`) gives the framework a retention vocabulary it has never had. The gap was not neutral: every rule in this document and in the published corpus that uses the word *retain* mandates **more** retention — a proof so a document can be relied on later, a digest so a duplicate can be absorbed, an `inResponseTo` so an error can be evidence — and none bounds it, so the safe reading of every task has been to keep everything. Absent or unresolvable reads as `durable`.

    `exposure.ingests` (`none`, `metadata`, `personal`, `secret`) closes a blind spot in the exposure class: `discloses` is response-only, so a task whose request carries a full verifiable presentation, a document image, or free-text a person typed declares `discloses: none` entirely correctly and says nothing about the most sensitive data in the exchange. Absent or unresolvable reads as no less sensitive than `personal`.

    `parties[].identifierScope` (`pairwise`, `public`, `any`) makes the first rule of [Identifier Correlation and Linkability](#identifier-correlation-and-linkability) machine-readable, so a reviewer or a registry can see which specifications expect a public identifier without reading each one for the justification. Absent or unresolvable reads as no less correlatable than `public`.

    These three need front-matter meta-schema support in the registry repository before they can be declared; see the note at the end of this entry.

* **Free-text members are bounded ([Specification Requirements](#specification-requirements) item 19).** A free-text member is the one place in a *Trust Task document* where the schema constrains the shape and nothing constrains the content — so it is where personal data arrives in a task declaring it ingests none, where a secret arrives pasted by someone asked for a reason, and where instructions addressed to a downstream reader arrive in a field the specification took for a comment. It is also unbounded wire cost: [Parser Hardening](#parser-hardening) puts the limit at the transport layer, which is the right defence and the wrong place to pick the number, since one figure there covers every task the *consumer* implements.

    Any free-text member **MUST** declare a `maxLength`, **SHOULD** be **OPTIONAL**, and the specification **MUST** state who reads the value, whether it is retained, and whether it is trusted. A closed enumeration plus one bounded, optional note is preferred to free text carrying the meaning the enumeration should have carried. `task-consent/request/0.1`'s `note` is the pattern: 500 characters, optional, attributed to its author on every surface, declared explicitly untrusted, and forbidden from displacing the effects it appears beside.

* **A fire-and-forget task can be acknowledged, and `trust-task-ok` is deprecated ([Acknowledging a Fire-and-Forget Task](#acknowledging-a-fire-and-forget-task), [Reserved Response-Type Slugs](#reserved-response-type-slugs)).** Forbidding a fire-and-forget specification from emitting a `#response` is the sole reason `trust-task-ok` exists — and that slug is defined so that it cannot carry meaning: a *consumer* **MUST NOT** require any member of it, a *producer* **MUST NOT** rely on receiving one. A registry entry, a schema, and a generated type in every supported language, on a `type` bearing no relation to the one the *producer* sent, to convey "something arrived".

    A fire-and-forget specification's *consumer* **MAY** now return `<type>#response` with `payload` exactly `{}`, and a *producer* still **MUST NOT** rely on it. `trust-task-ok` is **deprecated** in its favor: a *consumer* **SHOULD NOT** emit one from this version, a *producer* **MUST** continue to accept one for as long as the specification is served, and the slug stays **RESERVED** permanently. Retirement of the registry entry is a separate change in the registry repository and is not effected by this revision.

    [Request and Response Variants](#request-and-response-variants) also gains a table of the **three response dispositions** — success `#response`, failure `trust-task-error`, continuation `trust-task-next-step` — beside the fragment rule. "Is this document a response?" was answerable in three separate places, so an implementation that found one of them hard-coded a list of the slugs it knew, which the next reserved slug silently invalidates.

* **Discovery hardening ([Authenticity of a Discovery Response](#authenticity-of-a-discovery-response), [Discovery Request](#discovery-request)).** The discovery specification justifies its **OPTIONAL** `proof` requirement on the ground that the parties "have already authenticated through the transport". That is false over the HTTPS binding, whose own security profile states plainly that it provides no producer-to-consumer end-to-end guarantee — and [Permitting `proof` to Be Omitted](#permitting-proof-to-be-omitted) already refuses to let a guarantee be read off a transport's name.

    The applicable `proof` requirement rises to **RECOMMENDED**, and a *discoverer* **MUST NOT** act on a *discovery response* whose origin it can authenticate neither in-band nor from the transport — the rule `trust-task-next-step` already imposes on a continuation, for the identical reason: an unauthenticated redirection is indistinguishable from an injected one. A responder's advertised requirements, such as a `requiredExt` namespace, are **untrusted input** and **MUST NOT** cause a *producer* to attach data it would not otherwise have sent; the contrary reading turns a discovery response into a data-collection instrument that costs an attacker one unauthenticated reply. A request's `patterns` list **SHOULD** be bounded, since the matching work is paid by the party that did not choose it.

* **The error model states what may not be said, and bounds what may ([What a `message` May Not Say](#what-a-message-may-not-say), [Bounding `details`](#bounding-details), [Effects Reported with `cancelled`](#effects-reported-with-cancelled)).** The message-sanitization rule was normative for `identityMismatch` alone and a **SHOULD** in an informative section for everything else — yet every rejection is emitted on the same path, to the same possibly-unauthenticated party, generally before any authorization decision has been reached. It is now normative for **every** code: a `message` **MUST NOT** reveal consumer-internal state, the contested value of a mismatched party, or resolver, verifier, or key-status internals. Otherwise each error response is an identity- and reachability-probing oracle that the *consumer* pays for and operates on the sender's behalf.

    `details` was the one error-payload member with no size bound, traveling in the direction no *producer*-side bound reaches. A specification defining a `details` shape **MUST** now declare a bound; where none is declared, 4096 bytes of JCS or 16 immediate members apply. An oversized `details` is ignored — never grounds to discard the `code`, which is what the receiving party actually needs.

    The `cancelled` code gains a framework-defined `details` shape: an `effects` array, deliberately the same array-of-effects that `trust-task-control` already defines for the response to a *producer*-requested stop. The two report the identical fact — what had already landed when the stop took hold — and differed only in that one was machine-readable and the other prose, according to which party decided. `effects: []` means nothing landed; an absent `effects` means the *consumer* did not report, and **MUST NOT** be read as "nothing landed".

* **Two digests, named ([Binding a Citation to the Document It Names](#binding-a-citation-to-the-document-it-names)).** `taskDigest` excludes the top-level `proof` and asks *what the document says*; `stepDigest` includes it and asks *which serialization arrived*. Both have been carried in members called `digestMultibase`, so an implementation with a single function of that name has in practice picked one answer and applies it to both questions — and whichever it picked is wrong for one of them. A short table now states the difference beside the citation rule that turns on it. Clarification only: neither is a document member, no computation changes, and every existing citation and step chain remains conforming.

* **Companion changes required in the registry.** Two items in this revision are not complete until the registry repository moves. The three new front-matter declarations — `retention`, `exposure.ingests`, and `parties[].identifierScope` — need support in `specs/spec.meta.schema.json` before a specification can declare them; until then they are declarable in prose only. And the deprecation of `trust-task-ok` is a statement of this framework's position: retiring the registry entry itself follows [Maturity Levels](#maturity-levels) and belongs to the registry's own change process.

#### Framework version 0.4.0

* **The `ceremony` member ([The `ceremony` Member](#the-ceremony-member)).** A [[ref: Trust Task document]] **MAY** now record that it is one step of a [[ref: Trust Ceremony]] — a flow composed of several [[ref: Trust Tasks]]. The framework has always modeled multi-party work as multiple bilateral tasks ([Terminology](#terminology)); what it lacked was a way for the collection to be named, identified, and evidenced, so every implementation held that knowledge in application code and no two could interoperate above the level of a single task. The member carries the [[ref: enactment]] (globally unique and non-reusable, unlike `threadId`, because evidence about a flow needs a stable anchor), the step's name, an optional content-pinned reference to a published [[ref: ceremony definition]], and an optional set of predecessor digests.

    Three properties are deliberate. It is **carried on the document rather than in `payload`**, so no *Trust Task specification* changes and any existing task may be composed into a flow its author never anticipated. It is **covered by `proof`**, so a step cannot be lifted into a different enactment or reinterpreted under a different definition. And it **confers no authority** ([Membership Is a Claim, Not a Permission](#membership-is-a-claim-not-a-permission), [Consumer Requirements](#consumer-requirements) item 9) — membership is an assertion by the *issuer*, not a verified fact, which is what makes it safe for a *consumer* to ignore the member entirely.

    Additive: the document wire format gains an optional member, and every document conforming to 0.3 still conforms.

* **The `/ceremony/` subtree and the `trust-ceremony` reservation ([Ceremony Namespace](#ceremony-namespace), [Type URI](#type-uri)).** *Ceremony definitions* are identified in a third subtree under the framework's authority, structurally disjoint from `/spec/` and `/binding/` on the same terms — no URI under it is a *Type URI*, and a document whose `type` is rooted there is malformed. The slug reservation of [Type URI](#type-uri) widens from `^trust-task($|-|/)` to `^trust-(task|ceremony)($|-|/)`; the new half is unused at this version and exists so the namespace cannot be claimed by another party before the layer that needs it is specified.

    The **content** of a ceremony definition is out of scope for this revision. This version defines where definitions live, how a step references one, and that the reference is by content as well as by name — a URI alone would leave a flow's rules mutable by whoever controls the URI, retroactively and for every enactment already performed.

* **Authorization is distinct from identity and proof ([Consumer Requirements](#consumer-requirements) item 10, [Specification Requirements](#specification-requirements) item 15).** A *consumer* **MUST NOT** treat successful validation of a *VID*, `issuer`, `recipient`, transport-derived identity, or `proof` as establishing that anyone is authorized to request or perform the task, and **MUST** evaluate authorization separately before executing. The framework already said this twice in narrow forms — ceremony membership grants nothing ([Membership Is a Claim, Not a Permission](#membership-is-a-claim-not-a-permission), [Consumer Requirements](#consumer-requirements) item 9), and the side-effect and exposure classes describe without authorizing ([Specification Requirements](#specification-requirements) items 13 and 14) — but never for an ordinary task, leaving an implementer free to read *valid proof + recognized issuer + correct recipient* as an authorized instruction. That inference is the same confused-deputy vector [Membership Is a Claim, Not a Permission](#membership-is-a-claim-not-a-permission) forecloses, and it is most dangerous where the [[ref: producer]] is an agent that can prove its identity but holds no authority to act.

    The rule is deliberately **model-neutral**: it requires that an authorization decision be made, not how. A verified assertion may still *be* the authorization where a specification defines that role and the *consumer*'s policy accepts it — the `task-consent` design — but that is now an explicit declaration under item 15 rather than an available default.

    Additive: the wire format is unchanged and every document conforming to 0.3 still conforms. A *consumer* that already separated authorization from validation needs no change.

* **`trust-task-ok` published ([Reserved Response-Type Slugs](#reserved-response-type-slugs)).** The success acknowledgement reserved since 0.1 now has a registry entry, and the four revisions it spent unspecified are the reason it is narrower than its original description implied. A *consumer* **MAY** return one to confirm that it received and performed a task whose specification defines no success response of its own; it **MUST NOT** be sent in place of a response a specification does define, because two success dispositions for one task leave a *producer* unable to tell which is authoritative.

    **Its weakness is the design.** A *producer* **MUST NOT** rely on receiving one, and **the absence of one carries no information** — a *consumer* may not implement it, may implement it and stay silent, or the document may be lost. That rule is what keeps the specification safe to add at all: a *producer* that read absence as failure and reissued a [[ref: consequential Trust Task]] would cause exactly the duplicate effect [Consumer Requirements](#consumer-requirements) item 11 exists to prevent, and it also leaves item 11's own use of silence — an absorbed duplicate of a fire-and-forget task — unambiguous.

    Accordingly an acknowledgement that genuinely matters is **not** this document. A task whose acknowledgement will be relied on, audited, or disputed declares its own success response, or a dedicated receipt task with its own proof requirement — the choice `chat/message/0.1` already made deliberately, so that its acknowledgement is a signed link in a chain rather than a transport-level ack.

    Additive: the wire format is unchanged, and a *consumer* that ignores acknowledgements loses nothing it was entitled to.

* **Task control ([Task Control](#task-control), [Type URI](#type-uri), [Standard Error Codes](#standard-error-codes)).** A *producer* can now withdraw or pause work a *consumer* has already accepted. The framework could express what should happen next — `parentThreadId`, ceremonies, `trust-task-next-step` — but nothing let a request be taken back, which for long-running and agentic execution is a **corrigibility** gap: an agent could be told to start and had no defined way to be told to stop. Transport-level cancellation is not a substitute, because a document that has been accepted, queued, or forwarded survives the connection that delivered it.

    The mechanism is deliberately small, because three rules added earlier in this revision already do most of the work. **[Consumer Requirements](#consumer-requirements) item 12 is where a control operation takes effect** — a received, authorized operation is one of the conditions it re-evaluates before each irreversible effect, and [When a Control Operation Takes Effect](#when-a-control-operation-takes-effect) says so explicitly rather than leaving it to be inferred. Item 12 already requires that the subsequent effect not be performed and that partial execution be reported distinguishably, so no separate race protocol was needed. Item 11's per-`id` record serves as the tombstone for a control document that arrives before the task it names, bounded by the same acceptance window. Item 10 settles who may ask.

    **Authorization is a floor, not a ceiling.** The target's `issuer` is authorized by default; whether a *consumer* honors any other party is its own decision under item 10. An absolute rule would have foreclosed the mandate holder and supervising principal — the delegated execution this framework exists to support — at framework level, where every other authorization decision is the *consumer*'s.

    **Cancellation prevents future effects and never undoes past ones** ([Control Does Not Roll Back](#control-does-not-roll-back)). Many effects are irreversible by construction, and the state needed to reverse one is frequently the material the task existed to destroy: retaining a superseded private key so a rotation could be rolled back would defeat the rotation. What the framework requires instead is information — the response reports what occurred, so the *producer* can invoke a compensating task itself.

    **Suspension halts further effects while preserving execution state** ([Suspension and Resumption](#suspension-and-resumption)); it does not rewind the task, which would be the rollback [Control Does Not Roll Back](#control-does-not-roll-back) declines to require. A *consumer* **MUST NOT** resume after `expiresAt`, because resumption is the acceptance question of item 4 asked a second time — while execution already under way stays protected by item 12's exclusion of expiry.

    **Silence carries no information** ([Notifications, and the Meaning of Silence](#notifications-and-the-meaning-of-silence)). Notifications are fire-and-forget and a *consumer* need not implement control at all, so a *producer* that reads silence as "safely abandoned" and reissues can cause the second consequential effect item 11 exists to prevent.

    Additive: the wire format is unchanged for every existing task, and a *consumer* that does not implement control rejects the new type as it would any other it does not recognize.

* **`cancelled` ([Standard Error Codes](#standard-error-codes)).** A new standard error code for a *consumer* that stops a task on its own initiative — operator action, policy, capacity, a compliance hold. Named for what happened rather than who caused it, since an operator is one reason among several. It is distinct from a *producer*-requested cancellation, which is answered by a response to the control document: without the distinction, no party and no auditor reading the retained documents could tell a withdrawal from a refusal, and the two imply opposite things about whether to try again. Carried by `trust-task-error/0.5`.

* **Validity during execution ([Consumer Requirements](#consumer-requirements) item 12, [Specification Requirements](#specification-requirements) item 16, [Top-Level Members](#top-level-members)).** Validating a document established that it was eligible for processing *at the instant it was validated*. For execution that is delayed, long-running, resumed, or agentic, that instant and the instant a consequential effect actually lands can be far apart — and the authority in between can evaporate. A *consumer* **MUST** now re-evaluate, immediately before each irreversible or externally visible effect, every condition its policy and the *Trust Task specification* require: delegation, mandate, capability, membership, standing, credential or key status, subject relationship. `task-consent/decision/0.1` already required this locally, re-checking policy and approver enrolment so a device revoked during the approval window cannot carry a task through; item 12 makes the general case normative.

    **The rule is about authority, not the clock.** `expiresAt` is deliberately excluded, and [Top-Level Members](#top-level-members) now says plainly that it bounds *acceptance* and does not abort work under way. Re-checking it mid-execution would turn a statement about a request's staleness into an execution timeout the *producer* never set and could not compute, since it does not know how long the *consumer*'s work takes. A task with a genuine completion deadline declares it in its own `payload`, where the specification can define what lapsing means — as `task-consent/request/0.1` already does — and item 12 then re-evaluates it like any other condition. No new framework member was needed.

    **Stopping is not automatically safe.** Once an irreversible effect has occurred, declining the next one does not undo it, and abandoning a partly applied change can leave the [[ref: recipient party]] in a state neither party asked for. Item 12 sits *before* each effect for that reason, [Specification Requirements](#specification-requirements) item 16 asks multi-stage specifications to say when partial application is unsafe, and a *consumer* that does stop **SHOULD** report partial execution distinguishably from never having begun — a *producer* that cannot tell the two apart cannot decide whether to reissue.

* **A transport binding must justify any allowance to omit `proof` ([What a Transport Binding Specifies](#what-a-transport-binding-specifies), [Permitting `proof` to Be Omitted](#permitting-proof-to-be-omitted)).** [When to Include a Proof](#when-to-include-a-proof) has always let a document omit `proof` where the transport provides end-to-end integrity and authentication between *producer* and *consumer*, but [What a Transport Binding Specifies](#what-a-transport-binding-specifies) only **SHOULD**ed the security profile that would establish whether it does. A binding could therefore rest a proof allowance on "the transport is authenticated" without saying which party is authenticated, how that principal becomes a VID, what an intermediary can do to the bytes, or where the guarantee stops — leaving [[ref: consumers]] to infer a security boundary from a transport's name.

    The profile is now **MUST** for any binding from which a framework security or identity requirement is derived, and a binding permitting omission must address eight specific properties, saying explicitly where one does not apply. Two rules carry most of the weight: hop authentication is **not** producer authentication where an intermediary can re-originate undetected, and an allowance **MUST** be stated per mode where a transport has both an end-to-end mode and a relayed one.

    **Silence is not permission.** A binding that does not address omission is not to be read as permitting it. A binding whose transport genuinely cannot offer the guarantee **SHOULD** say so plainly — that statement is as useful as an allowance, and it is what stops a familiar transport name from being taken for a guarantee it does not give.

* **Duplicate-execution protection ([Consumer Requirements](#consumer-requirements) item 11, [Standard Error Codes](#standard-error-codes), [Retry Semantics](#retry-semantics)).** A *consumer* **MUST NOT** let the same *Trust Task document* cause a consequential effect twice. The pieces were all present — unique `id`s ([The `id` Member](#the-id-member)), audience binding ([Audience Binding](#audience-binding)), bit-for-bit retry ([Retry Semantics](#retry-semantics)), and an idempotency cache recommended in [Cross-Recipient Replay](#cross-recipient-replay) — but the last of those was a **SHOULD** in a non-normative section, so two conforming consumers could both validate a repeated document correctly and one of them execute the transfer, the deletion, or the key rotation a second time. The framework had strong document-identifier uniqueness and no execution uniqueness to match it.

    The rule keys on the document `id` and is deliberately blind to intent: at the document layer a hostile replay and a legitimate transport retry are the same bytes arriving twice, and what matters is that the second arrival does not repeat the effect. Three questions the requirement has to answer, and does: a *consumer* retains a **digest**, not just an `id`, because an `id` alone cannot tell the retry it must absorb from the conflict it must reject; retention is bounded by the **same window** over which the *consumer* will still execute the document, so the rule never demands unbounded memory; and where a specification defines no success response, the duplicate is simply not executed and the silence is correct rather than an error.

    [Retry Semantics](#retry-semantics) gains the other half of the story — retry is safe *because* item 11 absorbs the duplicate — and records that a *producer* that re-signs or re-stamps has not retried but has issued a different document under a reused `id`.

* **`idConflict` ([Standard Error Codes](#standard-error-codes)).** A new standard error code for a document whose `id` matches one already accepted but whose content differs. Distinguishing this from a retry is the point: a retry is absorbed silently, a conflict is refused. Consumers at earlier framework versions will not recognize the code; `trust-task-error/0.4` carries it.

* **The term *consequential Trust Task* ([Terminology](#terminology)).** The predicate `sideEffects.level ∈ {mutating, destructive} ∨ exposure.discloses = secret ∨ exposure.actsAsSubject = true` is now named once rather than re-spelled at each use, with the fail-safe reading of an absent or unresolvable declaration folded into the definition. No new obligation attaches to the term itself.

* **Binding a citation to the document it names ([Binding a Citation to the Document It Names](#binding-a-citation-to-the-document-it-names)).** [Naming an Exchange from Outside the Framework](#naming-an-exchange-from-outside-the-framework) has required an external citation to name an exchange by the initiating document's `id` since 0.3, and an `id` turns out to be only half of an anchor. [The `id` Member](#the-id-member)'s uniqueness obligation binds *conforming producers*; it stops nobody from writing a different document — different parties, different `payload` — and giving it the same `id`. A verifier pairing a credential with a document by `id` equality alone accepts that counterfeit and then reports an event the documents do not attest. The gap was found from the DTG Core Credentials side, on a Verifiable Witness Credential whose `taskContext` is exactly such a citation.

    A citation relied upon outside the exchange now **SHOULD** carry a **task digest** over the document it names, and the computation is fixed where one is carried: JCS over the document with its **top-level `proof` removed**, hashed, multihash-tagged, multibase-encoded. Excluding `proof` is what makes the value well-defined — [Proof](#proof) already excludes `proof` from the content a proof covers, so the digest and the signature commit to the same content, and a document has one task digest whether or not it was ever signed. A digest that included `proof` would be undefined for every document [When to Include a Proof](#when-to-include-a-proof) permits to carry none, and would change value at the moment of signing.

    Two rules exist because the obvious implementations get them wrong. Comparison is over the **decoded multihash bytes**, never the encoded string: `DigestMultibase` admits both base58btc and base64url, so two conforming encodings of one digest are different strings and a string compare rejects a valid pairing. And an unimplemented hash algorithm makes a citation **unverified** — never recomputed under a substitute algorithm, and never silently downgraded to `id` comparison.

    The section states plainly what the mechanism does not do. The digest attests content, not authenticity; it is load-bearing because the *citing artifact* signs it, and a `proof`-stripped copy of a genuine document reproduces the same value by design. It is also **not** the document identity of [Consumer Requirements](#consumer-requirements) item 11, which asks which serialization arrived and counts a re-signed `proof` as a different document — that distinction is `idConflict` and remains untouched. Additive and non-breaking: no document member is added, and no existing citation becomes non-conforming.

* **`trust-task-next-step` published ([Reserved Response-Type Slugs](#reserved-response-type-slugs)).** The continuation response reserved since 0.1 now has a registry entry defining its payload. A *next step* is a **third** disposition alongside the success response and the *error response*: the two of those close the originating task, and a next step leaves it **open**. A *consumer* **MUST NOT** report a blocked task as an error, nor a refusal as a next step.

* **This framework specification is now versioned under Semantic Versioning ([Versioning of This Framework Specification](#versioning-of-this-framework-specification)).** Framework releases are numbered `MAJOR.MINOR.PATCH` and published at the full three-part version: this document's *Type URI* becomes `https://trusttasks.org/spec/trust-task/0.4.0`, and the `targetFrameworkVersion` a specification declares is that same three-part value. The point of the `PATCH` component is that errata to a published framework version get a number and a URI of their own. Previously they had nowhere to go: correcting `0.4` in place is exactly what [Stability](#stability) forbids for every other artifact in the registry, and minting `0.5` for a typo overstates what changed.

    **It applies to this document alone.** Individual *Trust Task specifications* keep the two-part `MAJOR.MINOR` of [Version Scheme](#version-scheme) — including the framework-defined ones, so `trust-task-error/0.4` is unchanged — and no *Type URI* outside the reserved `trust-task` slug moves.

    **Nothing already published stops resolving.** `0.1` through `0.4` denote `0.1.0` through `0.4.0`; `0.4` and `0.4.0` are the same release, and the entries below stand as published. A two-part `targetFrameworkVersion` resolves as `M.N.0`, and the registry continues to serve the two-part framework URIs as aliases. Specifications published or re-issued from this version onward declare the three-part form. The document wire format is unchanged.

#### Framework version 0.3

* **Error responses can identify what failed ([Error Payload](#error-payload)).** The error payload gains an optional `inResponseTo` member carrying the reported-on document's `type` and `id`. Previously an *error response* was correlated only by `threadId`, which means something to a party that saw the originating request and nothing to anyone else — so an error retained as evidence named neither the task it terminated nor the instance, and for the standard codes of [Standard Error Codes](#standard-error-codes) carried no signal of origin at all. **SHOULD** in general, **MUST** where the error will be relied upon beyond the original *producer*. Published as `trust-task-error/0.3`; optional in this version so a 0.2 consumer's output remains valid, with a future major version expected to require it and 0.1/0.2 retired once consumers have moved.
* **Per-variant proof requirements ([Specification Requirements](#specification-requirements) item 8).** A *Trust Task specification* may now declare the `proof` requirement for its *request* and *response* variants separately, rather than one value covering both. The two are relied upon differently — a response retained as evidence outside the original exchange can need a proof where the request that triggered it does not, and a request that destroys state needs attribution where its acknowledgement protects nothing — and a single value forces the stricter onto both. The single form remains valid and unchanged; where the per-variant form omits the *response*, the *request*'s value applies, so an omission cannot weaken a variant. The error variant stays undeclarable: an error response's `type` names `trust-task-error`, a different specification, so a declaration here could not reach it. Additive — every existing declaration keeps its meaning.
* **The `parentThreadId` member ([The `parentThreadId` Member](#the-parentthreadid-member)).** A *Trust Task document* **MAY** now carry the `threadId` of the exchange that contains it, so a party holding a document from a nested exchange can find the exchange it was conducted within — something a flat `threadId` cannot express, and which specifications were otherwise forced to invent per-family payload conventions for. It takes `threadId`'s posture: optional, no normative validation semantics, consumers **MUST NOT** reject on it alone. It records one level of containment deliberately, rather than half-defining an ancestry chain. Where a transport carries its own parent-thread concept the two **MUST** agree when both are present, with the in-band member authoritative. Additive: the document wire format gains an optional member, and every document conforming to 0.2 still conforms.
* **Naming an exchange from outside the framework ([Naming an Exchange from Outside the Framework](#naming-an-exchange-from-outside-the-framework)).** Added the rule that anything referring to an exchange as evidence of an event — a credential citing the exchange that established what it attests, an audit record, a governance decision — **MUST** name the *innermost* exchange whose documents attest that event, by the `id` of the document that initiated it. A `threadId` names one exchange and expresses no containment, so where exchanges nest, more than one thread is open when an event occurs and only one attests it; naming an enclosing exchange collects evidence of the wrong event. Clarification only — no member is added and no existing behavior changes.
* **Family namespaces for extended error codes ([Extension by Individual Trust Task Specifications](#extension-by-individual-trust-task-specifications)).** The namespace of an extended `code` may now be either the emitting specification's own slug (as before) or a *family namespace* — a proper path prefix of that slug — for a condition whose meaning is defined once across a family in a shared convention, such as `did-management:unknownDomain` on every `did-management/*` specification. Previously the namespace **MUST** have equaled the slug exactly, which gave a family-wide failure mode no way to be named once; specifications expressed it anyway, so the rule was already being broken to say something true. The relaxation is deliberately narrow: because a family namespace is always a prefix of the emitting slug, a *consumer* can still verify a received code's namespacing against the document's `type` alone, and a *sibling's* slug remains forbidden. Additive — every previously conforming code remains conforming. The prefix relationship is now enforced by the registry build, which never checked the original rule either.
* **Draft editorial changes stay in place ([Compatibility Rules](#compatibility-rules)).** An editorial or normalization change to a `draft` artifact — casing normalization per [Naming Conventions](#naming-conventions), a framework or shared-schema-component `$ref` re-pin with no wire effect, prose rewording — is now made in place and **MUST NOT** mint a new version. A wire-identical version minted before this rule **MAY** declare the new optional `wireCompatibleWith` front-matter field naming its predecessor, so consumers can dual-accept by mechanical normalization.
* **Side-effect and exposure classes ([Specification Requirements](#specification-requirements) items 13–14).** Every conforming specification now **MUST** declare two orthogonal, descriptive classifications of what executing the task does: a *side-effect class* (`none` / `mutating` / `destructive` — the integrity effect on recipient state) and an *exposure class* (`discloses` of `none` / `metadata` / `secret`, plus an `actsAsSubject` flag — the confidentiality and agency effect). Both are descriptive only — a specification **MUST NOT** derive a consent requirement from them — and exist so a delegated-execution consumer can decide whether to seek human approval without per-task code. This is a breaking change to the specification-authoring contract, carried by the internal `spec-meta/2.0` front-matter meta-schema; the **document wire format is unchanged from 0.2**, so `targetFrameworkVersion` and document validation are unaffected and specifications keep their existing framework-version targets.

#### Framework version 0.2

* **Naming conventions ([Naming Conventions](#naming-conventions)).** Added a normative section defining casing: framework-defined members and values use **lowerCamelCase**; payload member names and specification-defined enumerated values **SHOULD** use lowerCamelCase; externally-owned values (WebAuthn, JOSE, `SameSite`, W3C *Data Integrity*, …) are carried verbatim.
* **Standard error codes re-cased ([Standard Error Codes](#standard-error-codes)).** The standard error `code` identifiers are now lowerCamelCase: `malformedRequest`, `unsupportedType`, `unsupportedVersion`, `proofRequired`, `proofInvalid`, `permissionDenied`, `wrongRecipient`, `identityMismatch`, `taskFailed`, `internalError` (the single-word codes `expired`, `unavailable` are unchanged). This is a breaking change carried by `trust-task-error/0.2`; the snake_case `0.1` codes remain valid for documents whose `type` resolves to a `0.1` specification.
* **Shared schema components ([Shared Schema Components](#shared-schema-components)).** Added a section giving shared schema fragments first-class, independently-versioned status, with a mandatory version-pinning rule and the schema/specification version-coupling rule.
* **Migration guidance ([Migrating Between Versions](#migrating-between-versions)).** Added the non-normative receiver-before-sender (expand/contract) migration sequence and the coupling of schema and specification versions.
* **Draft version caveat ([Compatibility Rules](#compatibility-rules)).** Clarified that a breaking change to a `draft` artifact **MAY** be released as a `MINOR` increment.
* Affected `0.1` specifications were re-published as `0.2` with lowerCamelCase enumerated values; `0.1` remains served unchanged for backwards compatibility and will be `retired` once consumers have migrated.

#### Framework version 0.1

* Initial working draft of the Trust Tasks framework.

### Appendix C: Acknowledgements

The editors thank the members of the Trust Over IP Foundation Decentralized Trust Graph Working Group for their ongoing review and contributions to this specification. The editors also thank the participants of the DTG Credentials Task Force, whose review of Trust Task citation from the credential side produced the task-digest requirement of [Binding a Citation to the Document It Names](#binding-a-citation-to-the-document-it-names).

Copyright © 2026 Trust Over IP (ToIP) Contributors  
This work is licensed under a Creative Commons Attribution 4.0 International License.
