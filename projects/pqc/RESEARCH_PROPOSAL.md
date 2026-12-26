# Post-Quantum Network Hiding: Design, Security Analysis, and Experimental Evaluation

**Research Project Proposal | OpenNHP Academic Research Working Group (ARWG)**  
**Status:** Proposed for academic collaboration and community review  
**Version:** 0.1  
**Proposed duration:** 16 weeks following project approval  
**Academic research lead:** To be confirmed  
**Project website:** [OpenNHP Research](https://opennhp.org/research)

## Abstract

The transition to post-quantum cryptography (PQC) creates challenges for network security protocols that rely on classical public-key cryptography. Most existing migration efforts focus on securing communications after a network endpoint has been reached. The Network-Infrastructure Hiding Protocol (NHP) instead seeks to reduce unauthorized network reachability by requiring cryptographic authentication and policy authorization before a protected resource becomes accessible.

This project proposes an independent investigation of how NHP can migrate to post-quantum and post-quantum/traditional (PQ/T) hybrid cryptography while preserving the security properties of pre-admission access control. The study will examine cryptographic authentication and key establishment, control-plane security, authorization binding, metadata exposure and resource consumption before authentication. Candidate mechanisms will be evaluated against the existing classical protocol using formal security analysis and reproducible experiments in a controlled environment.

The anticipated outcomes are a documented threat model, a reviewed protocol design, open reference artifacts, comparative experimental results and a manuscript suitable for peer-reviewed publication. The project will report limitations and negative findings as well as successful results; no security or performance outcome is assumed in advance.

## 1. Background and motivation

NHP is a cryptography-based session-layer protocol intended to enforce authentication and authorization before access to protected network resources. The published NHP Internet-Draft describes an Agent, Server and Access Controller (AC), with an optional external Authorization Service Provider (ASP). The Server authenticates and evaluates access requests, and the AC maintains default-deny enforcement until an authorized path is established [1].

The NHP draft describes a Noise-based cryptographic framework using classical elliptic-curve key agreement, authenticated encryption and key derivation. These public-key mechanisms need to be reassessed in the presence of quantum-capable adversaries. Existing standardized PQC mechanisms include ML-KEM (FIPS 203) for key establishment and ML-DSA (FIPS 204) and SLH-DSA (FIPS 205) for digital signatures [3–5]. NIST SP 800-227 provides further guidance on using KEMs [6].

Related work includes PQ/T hybrid terminology [7], the hybrid key agreement mechanisms for TLS 1.3 [8], and ongoing work on PQC within the Noise framework [2]. These efforts provide useful foundations but do not, by themselves, establish that a particular NHP authorization and network-reachability state machine preserves its properties after migration.

The research gap to investigate is therefore not whether an existing PQC primitive can be integrated into software, but whether cryptographic admission and network enforcement can be jointly analyzed and evaluated under public-key migration. A systematic literature review will establish prior art and refine the novelty claim before manuscript submission.

## 2. Research objectives and questions

**Primary objective:** determine under what assumptions and operational conditions PQC-enabled NHP can maintain authenticated, policy-authorized, time-bounded access while preserving a default-deny posture before admission.

| Research question | Proposed investigation |
| --- | --- |
| RQ1 — Cryptographic security | Which combinations of key establishment and identity authentication provide the required properties against classical and quantum-capable adversaries? |
| RQ2 — Admission and authorization | Can the migrated handshake preserve binding between identity, resource, policy decision, session and enforcement state, including revocation and expiration? |
| RQ3 — Exposure and resilience | What observable metadata or pre-authentication resource costs are introduced by PQC migration, and under what conditions do they affect the intended exposure-reduction property? |
| RQ4 — Performance and deployability | What are the latency, throughput, communication, memory and computational trade-offs across classical, hybrid and post-quantum profiles? |

### Working hypotheses

- H1: A correctly constructed, independently reviewed PQ/T hybrid profile can preserve the defined admission invariant while offering the intended cryptographic properties under explicitly stated composition assumptions.
- H2: PQC-capable key establishment alone is insufficient to claim post-quantum authentication if long-term identity or authorization trust remains dependent on quantum-vulnerable mechanisms.
- H3: Increased message sizes and cryptographic computation may produce measurable pre-authentication resource and deployment trade-offs; the magnitude must be determined experimentally.

These hypotheses are falsifiable. Unsupported hypotheses or unexpected security and operational costs are reportable research findings.

## 3. Research scope and threat model

The initial study covers NHP control-plane communications, credential provisioning and lifecycle, admission decisions, enforcement of access grants and their expiration or revocation.

We distinguish the following adversarial capabilities:

- Classical network adversaries able to observe, delay, replay or modify communications and send unauthenticated traffic.
- Harvest-now-decrypt-later adversaries that record present communications for possible future cryptanalysis.
- Future quantum-capable adversaries assumed able to break quantum-vulnerable asymmetric primitives, while the chosen PQC and symmetric primitives satisfy their stated assumptions.
- Resource-exhaustion adversaries acting within a controlled evaluation environment.

Assume an initially trusted enforcement component, correct cryptographic randomness and protected keys. Explicitly model credential and ephemeral-key compromise at defined stages; distinguish claims made before and after compromise.

The initial scope excludes compromised authorized endpoints, malicious administrators, application vulnerabilities after admission and complete concealment of all network metadata. Network reachability is not equivalent to anonymity, and the publicly reachable admission service must be considered separately from the protected data plane. Tests will not claim that IP addresses or control-plane endpoints are universally undiscoverable.

## 4. Methodology

### WP1 — Baseline and related work

Freeze a revision of the NHP Internet-Draft [1] and a corresponding OpenNHP commit [9]. Review related research on PQC-enabled authenticated key exchange, Noise, hybrid construction, software-defined perimeters and pre-admission access control. Map the actual implementation's key establishment, identity authentication, message flows, state allocation and policy enforcement; identify any divergence from the draft. Record the status of the candidate PQC implementation and obtain a reviewable commit or PR. No candidate is assumed to be implemented or secure until verified.

### WP2 — Candidate protocol profiles

Compare the following profiles, subject to cryptographic feasibility and review:

| Profile | Key establishment | Identity authentication |
| --- | --- | --- |
| B0 — Classical baseline | Existing verified NHP mechanism | Existing classical identity mechanism |
| B1 — Hybrid key establishment | Reviewed traditional/PQ combination, e.g., X25519 and ML-KEM | Existing classical identity mechanism, explicitly identified as a migration-stage profile |
| B2 — PQ-capable authenticated profile | Reviewed hybrid or PQ-only key establishment | Reviewed PQ-capable authentication and credential trust, e.g., ML-DSA or suitable authenticated-KEM construction |

The final algorithm choices, security levels, handshake patterns and key-combination strategy will be selected after literature and expert review. A DH-to-KEM substitution is not assumed to preserve the Noise handshake's authentication properties. Candidate constructions must address transcript binding, downgrade prevention, mutual authentication as required, domain separation, key confirmation where needed, identity lifecycle and interoperability. Any extension must be explicitly versioned; use reviewed implementations rather than inventing new primitives.

A PQ-only profile may be evaluated as an additional variant if a sound construction is available. The project will distinguish post-quantum confidentiality from post-quantum authentication, and will not describe hybrid key establishment alone as end-to-end quantum-resistant access control.

### WP3 — Security analysis and formal verification

Specify the admission state machine independently of the cryptographic profile. The central invariant is that a protected resource's access path cannot be enabled for a requester without a valid, unexpired authorization bound to an authenticated identity, the intended resource and the accepted session context, subject to the stated trust and network assumptions.

Use an appropriate symbolic or computational analysis method, with candidate tools such as Tamarin or ProVerif where suitable. Analyze authentication agreement, key secrecy, replay and downgrade resistance, authorization binding, and revocation/expiration transitions. Explore forward secrecy and identity protection only within explicit compromise and observation models. Document the assumptions behind modeling KEMs and hybrid composition.

Provide a property matrix linking each security claim to a model, proof argument, test or unresolved question. Formal models will not be represented as a proof of implementation correctness or resistance to quantum attacks beyond the modeled assumptions. Separately review the implementation and its conformance to the protocol design.

### WP4 — Controlled experimental evaluation

Use isolated, authorized test infrastructure and an identical protected service across comparisons. Keep topology, policy, credential population, symmetric algorithms, network conditions and hardware constant where possible. Pin the software versions and configuration. Evaluate both authorized and unauthorized requests and record observable network behavior before admission, during an active grant and after expiration/revocation.

| Dimension | Metrics |
| --- | --- |
| Admission | Successful/failed authorized requests; authorization latency (median, p95, p99); time to access |
| Exposure | Reachability of protected services under defined access states; observable control-plane and data-plane metadata |
| Communication | Handshake bytes and messages; fragmentation/reassembly behavior; effects of loss and latency |
| Computation | CPU time per admission; memory and state allocation; key generation and handshake costs |
| Scalability and resilience | Admission throughput; system resource utilization under controlled authorized and unauthorized workloads; recovery behavior |

Use repeat trials, workload seeds, warm-up procedures, a prespecified analysis plan and confidence intervals or suitable uncertainty estimates. Record hardware, network conditions, errors and missing measurements; distinguish successful authentication throughput from raw packet processing. Use an exposed-service or conventional protected-service configuration as an optional architectural comparison, not as a substitute for the classical NHP control. Distinguish algorithm cost from configuration or implementation differences. Security tests require explicit authorization and must not target unrelated infrastructure.

## 5. Expected contributions and deliverables

1. A literature review and threat model for PQC-enabled pre-admission network security.
2. A documented candidate cryptographic protocol profile and rationale, reviewed independently by researchers.
3. Formal analysis artifacts and a security-property matrix, including unresolved properties or counterexamples.
4. A reproducible open-source prototype or reviewed implementation changes, benchmark scripts and approved experimental datasets.
5. A comparative evaluation of security assumptions, exposure and operational cost, including negative results and limitations.
6. A manuscript for submission to an appropriate peer-reviewed security, cryptography or networking venue; potential standards contributions where justified by findings.

Production implementation changes belong in [OpenNHP/opennhp](https://github.com/OpenNHP/opennhp); research plans and approved reproducibility artifacts belong in this research repository. Any empirical use of [NHP Dataset](https://github.com/OpenNHP/nhp-dataset) must respect its provenance, licensing and responsible-use conditions. Its existing Internet observations can provide contextual evidence of exposure, but cannot establish PQC security or substitute for controlled benchmarks.

## 6. Proposed collaboration and governance

| Role | Proposed responsibility |
| --- | --- |
| Academic Research Lead (faculty; TBD) | Refine research questions and novelty; guide methods and scholarly review; supervise student participation if applicable |
| Research Members / Collaborators | Literature review, security analysis, reproducible experiment design, data analysis and manuscript preparation |
| NHP protocol contributors | Clarify architecture, protocol assumptions and specification; contribute approved technical work |
| Engineering contributors | Provide reviewable implementation, test fixtures and reproducibility support |
| Independent reviewers | Critically assess claims, methodology, limitations and artifacts |

This is a proposed unfunded open academic collaboration unless participants arrange otherwise. No individual or institution is appointed or committed by this proposal. Participation is voluntary and contingent on applicable employer or university clearance, authorized use of resources and appropriate IP arrangements. Any sponsored research or institutional commitments require separate authorized agreements.

Follow the ARWG [Charter](../../CHARTER.md), [Research Ethics](../../RESEARCH_ETHICS.md), [Publication Policy](../../PUBLICATION_POLICY.md) and [IP Policy](../../IP_POLICY.md). Disclose relevant commercial, financial, family, employment or sponsor relationships and manage conflicts through independent review. Sponsors or prospective commercial beneficiaries may not control research conclusions. Agree on authorship and contribution tracking using scholarly criteria; do not promise authorship based on position. Resolve licensing and potential joint IP before sharing affected research artifacts. No confidential employer or university data is required in the initial scope.

## 7. Tentative schedule and review gates

| Weeks | Milestone | Review gate |
| --- | --- | --- |
| 1–3 | Baseline, literature review, threat model and proposal refinement | Confirm scope, permissions, candidate implementation and research questions |
| 4–7 | Candidate profile design and formal modeling | Cryptographic and methodological review; freeze evaluated profiles |
| 8–11 | Controlled experiments and reproducibility artifacts | Evaluate controls, data quality and identified security limitations |
| 12–14 | Analysis, independent review and manuscript draft | Confirm claims are supported and document negative results |
| 15–16 | Artifact release and submission preparation | Author approval, IP/privacy checks and venue compliance |

The schedule is indicative and begins only after the team agrees on scope, resources and applicable permissions. Research validity takes priority over timeline. A finding that a candidate fails a core security property should trigger revision or publication of the limitation, not deployment.

## 8. References and starting resources

1. Chen, B., and Posey, J. *Network-Infrastructure Hiding Protocol*, draft-opennhp-ztcpp-nhp-01, October 2026. Individual Internet-Draft (not an IETF standard). https://datatracker.ietf.org/doc/html/draft-opennhp-ztcpp-nhp-01
2. Perrin, T. *The Noise Protocol Framework*, Revision 34, 2018. https://noiseprotocol.org/noise.html ; ongoing PQC work: https://noiseprotocol.org/
3. NIST. *Module-Lattice-Based Key-Encapsulation Mechanism Standard*, FIPS 203, 2024. https://doi.org/10.6028/NIST.FIPS.203
4. NIST. *Module-Lattice-Based Digital Signature Standard*, FIPS 204, 2024. https://doi.org/10.6028/NIST.FIPS.204
5. NIST. *Stateless Hash-Based Digital Signature Standard*, FIPS 205, 2024. https://doi.org/10.6028/NIST.FIPS.205
6. NIST. *Recommendations for Key-Encapsulation Mechanisms*, SP 800-227, 2025. https://doi.org/10.6028/NIST.SP.800-227
7. IETF. *Terminology for Post-Quantum Traditional Hybrid Schemes*, RFC 9794, 2025. https://www.rfc-editor.org/info/rfc9794/
8. IETF. *Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3*, RFC 10024, 2026. https://datatracker.ietf.org/doc/rfc10024/
9. OpenNHP project. Open-source reference implementation. https://github.com/OpenNHP/opennhp
10. NIST. *Zero Trust Architecture*, SP 800-207, 2020. https://doi.org/10.6028/NIST.SP.800-207

The references are starting points, not an exhaustive literature review. Additional peer-reviewed research and relevant standards or errata will be examined before finalizing the methodology.
